# Architecture

This page covers the internal architecture of Home Mind for contributors and anyone interested in how the system works under the hood.

## System Overview

```
┌─────────────────────────────────────────────────────────┐
│  User                                                   │
│    Voice (Wyoming) or Text (Assist Panel)               │
│                          |                              │
│  Home Assistant                                         │
│    HA Custom Component (Python)                         │
│      - ConversationEntity                               │
│      - 120s timeout per request                         │
│      - ULID-based conversation IDs                      │
│                          |                              │
│                     HTTP POST                           │
│                    /api/chat                             │
│                          |                              │
├──────────────────────────┼──────────────────────────────┤
│  Home Mind Server (Express/TypeScript, port 3100)       │
│                          |                              │
│    ┌─────────────────────┼─────────────────────┐        │
│    |                     |                     |        │
│    v                     v                     v        │
│  Shodh Memory       LLM API               HA REST API  │
│  (port 3030)        (Anthropic/            (HA_URL)     │
│  - Semantic search   OpenAI/Ollama)        - get_state  │
│  - Hebbian learning  - Chat (streaming)    - get_entities│
│  - Natural decay     - Fact extraction     - call_service│
│                                            - get_history │
└─────────────────────────────────────────────────────────┘
```

**Single path, no fallbacks.** Every interaction flows through the Home Mind server. Shodh Memory is the only memory backend (required, no SQLite fallback). The LLM provider is selected at startup via the `LLM_PROVIDER` environment variable.

## Request Flow

Every user message triggers two LLM calls: one for the conversational response (streaming), and one for fact extraction (async, non-blocking).

### Step-by-Step

```
User sends message
        |
        v
1. Load facts from Shodh (semantic search, query = current message)
        |
        v
2. Refresh DeviceScanner + TopologyScanner if stale (parallel)
        |
        v
3. Build system prompt
   - Static part: identity (or custom prompt) + tool/memory instructions
   - Dynamic part: current date/time + retrieved facts + home layout + device cheat sheet
   - Anthropic: static part marked with cache_control: ephemeral
   - OpenAI/Ollama: plain text string
        |
        v
4. Load conversation history (keyed by conversationId)
        |
        v
5. Send to LLM with tools (streaming)
   - Tool loop: if the LLM calls tools, execute them in parallel, send results back
   - Repeat until the LLM produces a final text response
        |
        v
6. Fire-and-forget: extract facts from the conversation
   - Runs asynchronously, does not block the response
   - Extracts new facts, identifies old facts to replace
        |
        v
7. Return response to caller
   - /api/chat: full JSON response
   - /api/chat/stream: SSE events (chunk, done, error)
```

### Two LLM Calls Per Request

| Call | Purpose | Interface | Anthropic | OpenAI/Ollama |
|------|---------|-----------|-----------|---------------|
| Chat | Conversation + tool calls | `IChatEngine` | `LLMClient` | `OpenAIChatEngine` |
| Extraction | Extract facts from exchange | `IFactExtractor` | `FactExtractor` | `OpenAIFactExtractor` |

Both calls use the same model (`LLM_MODEL`). The provider is selected at startup by `llm/factory.ts`:

```typescript
// llm/factory.ts (simplified)
switch (config.llmProvider) {
  case "anthropic":
    return new LLMClient(config, memory, conversations, extractor, ha, scanner, topology);
  case "openai":
    return new OpenAIChatEngine(config, memory, conversations, extractor, ha, scanner, topology);
  case "ollama":
    // Reuses OpenAIChatEngine with Ollama's OpenAI-compatible endpoint
    return new OpenAIChatEngine({ ...config, openaiApiKey: "ollama", openaiBaseUrl: ollamaUrl }, ...);
}
```

Ollama reuses the OpenAI implementation because Ollama exposes an OpenAI-compatible API at `/v1`.

## Home Layout Index

`TopologyScanner` (`ha/topology-scanner.ts`) runs at startup and every 30 minutes. It uses the HA template API (`POST /api/template`) with a single Jinja2 query that calls `floors()`, `floor_name()`, `floor_areas()`, `area_name()`, `area_entities()`, and `areas()` (available since HA 2024.4).

The template returns a JSON structure with all floors, their areas, and each area's entities. Unassigned areas (not on any floor) are derived by exclusion -- areas not returned by any `floor_areas()` call.

The result is formatted as a markdown section and injected into every system prompt:

```
## Home Layout (auto-detected from Home Assistant)

**Ground Floor**
- Living Room: climate.living_room_radiator, light.living_room_main, ...
**First Floor**
- Bedroom: climate.bedroom_radiator, light.bedroom_main, ...
```

This gives the LLM spatial awareness without tool calls -- it knows which floor and room every device belongs to before reasoning begins. If the template API fails (older HA, network error), the scanner logs a warning and injects nothing.

## Device Capability Index

`DeviceScanner` (`ha/device-scanner.ts`) runs at startup and every 30 minutes. It fetches all `light.*` entities, reads their `supported_color_modes` attributes, and builds `DeviceCapabilityProfile` objects with pre-computed `whiteMethod` and `colorMethod`.

**White method precedence**: `rgbw`/`rgbww` → `rgbw_color: [0,0,0,255]`; `color_temp` → `color_temp_kelvin`; `rgb`/`xy`/`hs` → `rgb_color: [255,255,255]`; else → none.

The result is formatted as a markdown cheat sheet and injected into every system prompt, so the LLM reads exact color control params directly without needing to discover them via tool calls.

`DEVICE_OVERRIDES` env var (JSON) allows per-entity overrides for devices with incorrect HA-reported modes. Overrides are applied after auto-detection.

## Memory Architecture

Home Mind uses three layers of memory, each with different persistence and purpose.

### Long-Term Facts (Shodh Memory)

Shodh Memory is an external service that provides:

- **Semantic search** -- Facts are retrieved by meaning, not exact match. Asking "how's the air?" retrieves the NOx baseline even though the words are different.
- **Hebbian learning** -- Facts that are retrieved often get stronger. This is done by calling `reinforce()` on every batch of retrieved facts.
- **Natural decay** -- Facts that are never accessed gradually fade, preventing unbounded growth.

Facts are stored with these properties:

| Property | Description |
|----------|-------------|
| `content` | The fact text (e.g., "User prefers 22 degrees") |
| `memory_type` | Shodh type mapped from fact category (see below) |
| `importance` | Confidence score (0-1) |
| `tags` | Includes the fact category and `home-mind` |
| `user_id` | User isolation |

**Fact categories and Shodh type mapping:**

| Home Mind Category | Shodh Type | Examples |
|--------------------|------------|----------|
| `baseline` | `Observation` | "Normal NOx is 100 ppm", "Bedroom temp 20-21C" |
| `preference` | `Preference` | "Prefers 22 degrees", "Likes lights dim" |
| `identity` | `Context` | "Name is Jure", "Works from home" |
| `device` | `Context` | "WLED kitchen = main light" |
| `pattern` | `Observation` | "Usually wakes at 7am" |
| `correction` | `Learning` | "100 ppm NOx is normal, not high" |

**Shodh API Usage:**

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `remember` | `POST /api/remember` | Store a single fact |
| `rememberBatch` | `POST /api/remember/batch` | Store multiple facts in one call |
| `recall` | `POST /api/recall` | Semantic search for facts |
| `recallByTags` | `POST /api/recall/tags` | Retrieve facts by tag (used by `getFacts()`) |
| `getProactiveContext` | `POST /api/proactive_context` | Graph-based spreading activation (co-accessed memories activate each other) |
| `reinforce` | `POST /api/reinforce` | Hebbian learning -- strengthen retrieved facts |
| `forget` | `POST /api/forget` | Delete a specific memory |

### Conversation History

Short-term conversation context stored via `IConversationStore`:

- **In-memory** (default): `Map<string, ConversationMessage[]>`, lost on restart
- **SQLite** (set `CONVERSATION_STORAGE=sqlite`): Persistent via `better-sqlite3`

Both backends:
- Keyed by `conversationId`
- Maximum 20 messages per conversation
- Support listing conversations per user and deletion

### Memory Cleanup Job

`MemoryCleanupJob` runs every 6 hours (configurable via `MEMORY_CLEANUP_INTERVAL_HOURS`):
- Deletes garbage facts that slipped past extraction filters (transient states, device spec dumps, command echoes)
- Pattern-based filtering defined in `fact-patterns.ts`
- Cleans up stale conversation messages

### Entity Cache (HomeAssistantClient)

- 10-second TTL cache for HA entity states
- Prevents redundant API calls when the LLM makes multiple tool calls in one turn
- Automatically invalidated after `call_service` (since the service call may change state)

## Tool System

Home Mind exposes five tools to the LLM for interacting with Home Assistant:

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_state` | `entity_id` | Get current state of a specific entity |
| `get_entities` | `domain?` | List entities, optionally filtered by domain |
| `search_entities` | `query` | Search entities by name or ID substring |
| `call_service` | `domain`, `service`, `entity_id?`, `data?` | Control devices |
| `get_history` | `entity_id`, `start_time?`, `end_time?` | Historical state data |

### Provider-Neutral Design

Tool definitions are stored as a provider-neutral `ToolDefinition[]` in `llm/tool-definitions.ts`:

```typescript
interface ToolDefinition {
  name: string;
  description: string;
  parameters: {
    type: "object";
    properties: Record<string, unknown>;
    required: string[];
  };
}
```

These are converted to provider-specific formats at call time:

- `toAnthropicTools()` -- Converts to Anthropic's `Tool[]` format (uses `input_schema`)
- `toOpenAITools()` -- Converts to OpenAI's `ChatCompletionTool[]` format (uses `function.parameters`)

Tool execution logic is shared across all providers in `llm/tool-handler.ts`. When the LLM requests a tool call, the handler looks up the tool name, executes it against the `HomeAssistantClient`, and returns the result.

### Tool Loop

The chat engines implement a tool loop:

1. Send message to LLM with available tools
2. If the LLM responds with tool calls, execute them **in parallel**
3. Send tool results back to the LLM
4. Repeat until the LLM produces a text response (no more tool calls)

A single user message like "turn on the kitchen lights and tell me the temperature" may trigger multiple tool calls in one round.

## Prompt Structure

The system prompt is assembled from multiple pieces for each request:

```
┌──────────────────────────────────────────┐
│  Identity (custom prompt or default)     │  ← Custom prompt replaces this
│                                          │
│  "You are a helpful smart home           │
│   assistant with persistent memory..."   │
├──────────────────────────────────────────┤
│  Instructions                            │  ← Always appended
│                                          │
│  - When to use tools vs answer directly  │
│  - How to handle "remember..." requests  │
│  - Tool usage guidelines                 │
│  - Light control tips                    │
│  - Response style rules                  │
├──────────────────────────────────────────┤
│  Dynamic Context                         │  ← Changes every request
│                                          │
│  - Current date/time                     │
│  - Retrieved facts for this user         │
│  - Home layout (floor/room/entity map)   │
│  - Device capability cheat sheet         │
└──────────────────────────────────────────┘
```

Two variants exist:
- **Regular** -- Full instructions with detailed examples
- **Voice** -- Shorter instructions optimized for brief spoken responses

For Anthropic, the static portion (identity + instructions) is marked with `cache_control: { type: "ephemeral" }` so it can be cached across requests, reducing token costs. For OpenAI and Ollama, the prompt is a plain text string.

## Fact Extraction and Replacement

After each chat response, the system runs a fire-and-forget fact extraction:

1. The full conversation exchange (user message + AI response) is sent to the same LLM model
2. The extractor asks the LLM to identify factual information worth remembering
3. The extraction prompt includes explicit DO NOT rules with concrete bad examples (transient device states, assistant actions, troubleshooting observations) and a "if in doubt, return []" rule
4. Each extracted fact includes:
   - `content` -- the fact text
   - `category` -- one of the six categories
   - `confidence` -- how confident the extraction is (0-1)
   - `replaces` -- ID of an existing fact this new fact supersedes (smart replacement)
5. A code-level filter rejects garbage that slips past the prompt:
   - Facts shorter than 10 characters
   - Facts containing transient-state patterns ("currently", "right now", "was just", etc.)
   - Facts with confidence below 0.5
   - Skipped facts are logged at debug level with `[filter]` prefix
6. Remaining facts are stored in Shodh via a single batch call (`/api/remember/batch`); replaced facts are deleted

**Smart replacement** is critical for handling corrections. If the user previously said "normal temperature is 20C" and later says "actually, 21C is normal", the extractor identifies that the new fact replaces the old one, preventing contradictory facts from accumulating.

The extractor strips markdown code fences from the LLM response before parsing JSON, since LLMs sometimes wrap JSON in ` ```json ``` ` blocks.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/chat` | Send a message, get full response |
| `POST` | `/api/chat/stream` | Send a message, get SSE stream |
| `POST` | `/api/stt` | Transcribe audio (multipart). Returns `{ text }`. 501 if disabled. |
| `POST` | `/api/tts` | Synthesize speech (JSON `{ text }`). Returns `audio/mpeg`. 501 if disabled. |
| `GET` | `/api/health` | Health check |
| `GET` | `/api/memory/:userId` | List user's stored facts |
| `POST` | `/api/memory/:userId/facts` | Add a fact manually |
| `DELETE` | `/api/memory/:userId` | Clear all facts for a user |
| `DELETE` | `/api/memory/:userId/facts/:factId` | Delete a specific fact |
| `GET` | `/api/conversations/:userId` | List conversations for a user |
| `GET` | `/api/conversations/:userId/:conversationId` | Get conversation messages |
| `DELETE` | `/api/conversations/:userId/:conversationId` | Delete a conversation |
| `GET` | `/api/admin/conversations` | All users + conversation summaries (auth required) |

### Chat Request Body

```json
{
  "message": "What is the temperature?",
  "userId": "default",
  "conversationId": "01HQXYZ...",
  "isVoice": false,
  "customPrompt": "You are Ada, a friendly assistant."
}
```

All fields except `message` are optional.

### SSE Streaming

`/api/chat/stream` uses Server-Sent Events:

- `event: chunk` -- Text fragment (sent as the LLM streams)
- `event: done` -- Final complete response as JSON
- `event: error` -- Error details

`res.flushHeaders()` is called immediately so the client receives data as soon as the first chunk is ready.

## Startup and Shutdown

### Startup Sequence

1. Load and validate config from environment variables (Zod schema)
2. Create Shodh Memory client
3. Check Shodh health -- **exit with code 1 if unhealthy**
4. Create conversation store (in-memory or SQLite)
5. Create LLM provider (chat engine + fact extractor) via factory
6. Create Home Assistant client
7. Scan device capabilities and home layout (in parallel)
8. Initialize STT and TTS services (if configured)
9. Start Express server on configured port
10. Start periodic memory cleanup job

### Graceful Shutdown

On `SIGTERM` or `SIGINT`:
1. Stop cleanup job
2. Close conversation store
3. Close memory store
4. Exit cleanly

## Key Source Files

| File | Purpose |
|------|---------|
| `src/config.ts` | Zod schema, env var loading |
| `src/index.ts` | Startup sequence, Express app |
| `src/llm/factory.ts` | Provider selection (Anthropic/OpenAI/Ollama) |
| `src/llm/client.ts` | Anthropic chat engine |
| `src/llm/openai-client.ts` | OpenAI/Ollama chat engine |
| `src/llm/tool-definitions.ts` | Provider-neutral tool definitions |
| `src/llm/tool-handler.ts` | Shared tool execution logic |
| `src/llm/prompts.ts` | System prompt assembly |
| `src/memory/shodh-client.ts` | Shodh REST client + memory store |
| `src/memory/extractor.ts` | Anthropic fact extractor |
| `src/memory/openai-extractor.ts` | OpenAI/Ollama fact extractor |
| `src/ha/client.ts` | Home Assistant REST client |
| `src/ha/device-scanner.ts` | Device capability index (light profiles) |
| `src/ha/topology-scanner.ts` | Home layout index (floor/room/entity map) |
| `src/stt/stt-service.ts` | OpenAI Whisper STT service |
| `src/tts/tts-service.ts` | OpenAI TTS service |
| `src/jobs/memory-cleanup.ts` | Periodic garbage fact cleanup |
| `src/llm/interface.ts` | `IChatEngine` and `IFactExtractor` interfaces |
