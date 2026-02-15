# Installation

This guide walks through setting up Home Mind from scratch. By the end, you will have a running Home Mind server with Shodh Memory, connected to Home Assistant as a conversation agent.

## Prerequisites

Before starting, ensure you have:

1. **Docker and Docker Compose** -- [Install Docker](https://docs.docker.com/engine/install/) or run:
   ```bash
   curl -fsSL https://get.docker.com | sh
   ```

2. **Home Assistant** with a [long-lived access token](https://developers.home-assistant.io/docs/auth_api/#long-lived-access-token). To create one: go to your HA profile page (click your name in the sidebar) and scroll to "Long-Lived Access Tokens".

3. **An LLM API key** (one of the following):
   - [Anthropic](https://console.anthropic.com/) -- default provider, recommended
   - [OpenAI](https://platform.openai.com/) -- alternative cloud provider
   - [Ollama](https://ollama.com/) -- local inference, no API key needed

## Step 1: Clone and Configure

```bash
git clone https://github.com/hoornet/home-mind.git
cd home-mind
cp .env.example .env
```

Edit `.env` with your credentials. At minimum, you need:

```bash
# Required: Your LLM API key (default provider is Anthropic)
ANTHROPIC_API_KEY=sk-ant-api03-...

# Required: Home Assistant connection
HA_URL=https://your-ha-instance:8123
HA_TOKEN=your-long-lived-access-token
```

For alternative providers, see [Configuration -- LLM Provider Selection](Configuration#llm-provider-selection).

You do **not** need to set `SHODH_API_KEY` -- the deploy script generates it automatically.

## Step 2: Download the Shodh Binary

Shodh Memory is the cognitive memory backend. You need to download its pre-compiled binary before building the Docker image.

```bash
cd docker/shodh
curl -sL https://github.com/varun29ankuS/shodh-memory/releases/latest/download/shodh-memory-linux-x64.tar.gz | tar -xz
cd ../..
```

After extraction, you should have two files in `docker/shodh/`:
- `shodh-memory-server` (the binary)
- `libonnxruntime.so` (ONNX runtime library)

> **Note:** The Shodh Docker image uses Ubuntu 24.04 (not Alpine) because the binary requires GLIBC 2.38+.

## Step 3: Deploy with Docker Compose

```bash
./scripts/deploy.sh
```

The deploy script will:
1. Check that `.env` exists
2. Auto-generate `SHODH_API_KEY` if not set
3. Build both Docker images (Shodh and server)
4. Start the containers
5. Verify the API health check

If successful, you will see:

```
Home Mind API is healthy
Deployment complete!
API available at: http://localhost:3100
```

### What Gets Started

| Service | Container | Port | Description |
|---------|-----------|------|-------------|
| Shodh Memory | `home-mind-shodh` | 3030 | Cognitive memory backend |
| Home Mind Server | `home-mind-server` | 3100 | API server (Express/TypeScript) |

The server depends on Shodh and will not start until Shodh passes its health check.

### Verify the Server

```bash
# Check health endpoint
curl http://localhost:3100/api/health

# Send a test message
curl -X POST http://localhost:3100/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"message": "Hello, what can you do?"}'
```

## Step 4: Install the HA Custom Component

The Home Assistant integration connects HA's conversation system to your Home Mind server.

### Option A: HACS (Recommended)

[HACS](https://hacs.xyz/) is the Home Assistant Community Store. If you have it installed:

1. Open HACS in your HA sidebar
2. Click the three dots menu (top right) and select **Custom repositories**
3. Add `https://github.com/hoornet/home-mind-hacs` and select **Integration** as the category
4. Click **Add**
5. Search for "Home Mind" in HACS and install it
6. Restart Home Assistant

### Option B: Manual Installation

Copy the integration files directly into your HA config directory:

```bash
cp -r src/ha-integration/custom_components/home_mind /path/to/ha-config/custom_components/
```

Then restart Home Assistant.

## Step 5: Configure in Home Assistant

1. Go to **Settings** > **Devices & Services**
2. Click **Add Integration** (bottom right)
3. Search for "Home Mind"
4. Enter the API URL for your Home Mind server (e.g., `http://192.168.1.100:3100`)
   - Use `http://`, not `https://` (Home Mind does not serve TLS itself)
   - Use the IP address or hostname accessible from your HA instance
5. Optionally set a User ID (defaults to `default`)
6. Click **Submit** -- the integration will verify connectivity by calling the health endpoint

### Set as Conversation Agent

To use Home Mind for voice commands and the Assist text box:

1. Go to **Settings** > **Voice Assistants**
2. Select your voice assistant (or create a new one)
3. Set **Conversation agent** to "Home Mind"
4. If using voice, disable "Prefer handling commands locally" in the assistant settings

### Set a Custom Prompt (Optional)

After adding the integration:

1. Go to **Settings** > **Devices & Services** > **Home Mind**
2. Click **Configure**
3. Enter your custom prompt (e.g., "You are Ada, a warm and witty assistant.")
4. Click **Submit**

See [Configuration -- Custom Prompt](Configuration#custom-prompt) for details and tips.

## Verifying Everything Works

### 1. Check server health

```bash
curl http://your-server-ip:3100/api/health
```

Expected response:
```json
{"status": "ok"}
```

### 2. Send a test message

```bash
curl -X POST http://your-server-ip:3100/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"message": "What devices do I have?"}'
```

The AI should respond with a list of your Home Assistant entities.

### 3. Test from Home Assistant

Open the Assist panel in HA (the chat icon in the sidebar or the voice button) and try:

- "What is the temperature in the living room?"
- "Turn on the kitchen lights"
- "Remember that I prefer 22 degrees"

### 4. Test memory persistence

1. In one conversation, say: "Remember that the normal NOx level is 100 ppm."
2. Start a new conversation (clear the chat or use a new session).
3. Ask: "What do you remember about my home?"
4. The AI should recall the NOx baseline without any reminders.

## Updating

To check for updates and apply them:

```bash
cd home-mind
./scripts/update.sh
```

The update script will:

1. **Fetch** the latest changes from GitHub
2. **Show you what changed** -- commit messages and affected files
3. **Ask for confirmation** before applying anything

```
Home Mind Update
================

Checking for updates...

Updates available (3 commit(s)):
----------------------------------------------
cf83c34 feat: Add update.sh script for user self-service updates
761adab fix: Improve fact extraction quality
2cb0fd6 docs: Add Custom Prompts wiki page
----------------------------------------------

Files changed:
 scripts/update.sh              | 74 ++++++++++++++++++
 src/.../extraction-prompt.ts   |  9 ++-
 src/.../tool-handler.ts        | 16 ++++
 3 files changed, 98 insertions(+), 1 deletion(-)

Apply update and redeploy? [y/N]
```

If you confirm, it pulls the changes and runs `deploy.sh` automatically -- rebuilding and restarting both containers.

If you choose not to update, nothing is changed.

### Updating the HA Integration

The server and the HA integration are updated separately:

- **Server**: Use `update.sh` as described above
- **HA integration (HACS)**: Open HACS in Home Assistant, check for updates to "Home Mind", and install. Then restart HA.
- **HA integration (manual)**: Re-copy the integration files and restart HA:
  ```bash
  cp -r src/ha-integration/custom_components/home_mind /path/to/ha-config/custom_components/
  ```

## Next Steps

- [Configuration](Configuration) -- Tune environment variables, switch LLM providers, set up custom prompts
- [Troubleshooting](Troubleshooting) -- If something is not working, check here first
