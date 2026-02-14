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
2. Build system prompt
   - Static part: identity (or custom prompt) + tool/memory instructions
   - Dynamic part: current date/time + retrieved facts
   - Anthropic: static part marked with cache_control: ephemeral
   - OpenAI/Ollama: plain text string
        |
        v
3. Load conversation history (in-memory Map, keyed by conversationId)
        |
        v
4. Send to LLM with tools (streaming)
   - Tool loop: if the LLM calls tools, execute them in parallel, send results back
   - Repeat until the LLM produces a final text response
        |
        v
5. Fire-and-forget: extract facts from the conversation
   - Runs asynchronously, does not block the response
   - Extracts new facts, identifies old facts to replace
        |
        v
6. Return response to caller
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
    return new LLMClient(config, memory, extractor, ha);
  case "openai":
    return new OpenAIChatEngine(config, memory, extractor, ha);
  case "ollama":
    // Reuses OpenAIChatEngine with Ollama's OpenAI-compatible endpoint
    return new OpenAIChatEngine({ ...config, openaiApiKey: "ollama", openaiBaseUrl: ollamaUrl }, ...);
}
```

Ollama reuses the OpenAI implementation because Ollama exposes an OpenAI-compatible API at `/v1`.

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


### Conversation History (In-Memory)

Short-term conversation context is stored in a `Map<string, ConversationMessage[]>` inside `ShodhMemoryStore`:

- Keyed by `conversationId`
- Maximum 20 messages per conversation
- **Lost on server restart** (intentional -- long-term memory is in Shodh)
- Cleaned up after 24 hours of inactivity

This enables multi-turn conversations where the AI remembers what was said earlier in the same session.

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
│  - Response style rules                  │
├──────────────────────────────────────────┤
│  Dynamic Context                         │  ← Changes every request
│                                          │
│  - Current date/time                     │
│  - Retrieved facts for this user         │
│    (semantically relevant to the query)  │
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
| `GET` | `/api/health` | Health check |
| `GET` | `/api/memory/:userId` | List user's stored facts |
| `POST` | `/api/memory/:userId/facts` | Add a fact manually |
| `DELETE` | `/api/memory/:userId` | Clear all facts for a user |
| `DELETE` | `/api/memory/:userId/facts/:factId` | Delete a specific fact |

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
4. Create LLM provider (chat engine + fact extractor) via factory
5. Create Home Assistant client
6. Start Express server on configured port

### Graceful Shutdown

On `SIGTERM` or `SIGINT`:
1. Close the memory store (clears in-memory conversation history)
2. Exit cleanly

## Key Source Files

| File | Purpose |
|------|---------|
| `src/config.ts` | Zod schema, env var loading |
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
| `src/llm/interface.ts` | `IChatEngine` and `IFactExtractor` interfaces |
