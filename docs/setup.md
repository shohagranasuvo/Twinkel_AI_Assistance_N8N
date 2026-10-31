# Setup Guide

## 1. Run n8n

```bash
cp .env.example .env      # edit values
docker compose up -d
```

Open http://localhost:5678 and create your owner account.

## 2. Import the workflow

**Workflows → ⋯ → Import from File** → `workflows/twinkle-ai-assistant.json`

Or via CLI:

```bash
docker cp workflows/twinkle-ai-assistant.json n8n:/tmp/wf.json
docker exec n8n n8n import:workflow --input=/tmp/wf.json
```

## 3. Create credentials

| Credential | Where to get it |
|---|---|
| Google Gemini (PaLM) API | https://aistudio.google.com/app/apikey |
| OpenAI (optional) | https://platform.openai.com/api-keys |
| Ollama (optional) | Your Ollama server URL, e.g. `http://host.docker.internal:11434` |
| Airtable Personal Access Token | https://airtable.com/create/tokens (scopes: `data.records:read/write`, `schema.bases:read`) |
| Gmail / Google Calendar / Google Tasks OAuth2 | Google Cloud Console → OAuth client → [n8n docs](https://docs.n8n.io/integrations/builtin/credentials/google/) |
| Discord Webhook | Discord channel → Integrations → Webhooks |

Open each red-marked node and select your credential.

## 4. Replace placeholders

| Placeholder | Node(s) |
|---|---|
| `your-email@example.com` | Gmail, Google Calendar nodes |
| `YOUR_AIRTABLE_BASE_ID` / `YOUR_AIRTABLE_TABLE_ID` | All Airtable nodes (or just pick from the list) |
| `YOUR_GOOGLE_TASKLIST_ID` | All Google Tasks nodes (pick from the list) |
| `{{OWNER_NAME}}`, `{{OWNER_SHORT_BIO}}`, `{{OWNER_PASSPHRASE}}` | AI Agent Twinkel → System Message |

Create the Airtable table using [airtable-schema.md](airtable-schema.md).

## 5. Activate

Toggle **Active**, open the **When chat message received** node and copy the public chat URL.
