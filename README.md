# ✨ Twinkle – Personal AI Assistant built with n8n

A self-hosted **AI chat assistant** built in [n8n](https://n8n.io) (running in Docker).
Twinkle can chat with you, remember people long-term, send messages, and manage your calendar and to-do list.

![Workflow](assets/workflow.png)

[![A chat in English and Bangla, then a list of jobs the assistant can do.](media/brag.gif)](media/brag.mp4)

[Watch the video with sound](media/brag.mp4)

## See a chat and its task list

| Bangla chat | Google Tasks |
| --- | --- |
| [![Twinkle chatting in Bangla](assets/chat-demo.jpg)](assets/chat-demo.jpg) | [![Tasks created in Google Tasks](assets/google-tasks.jpg)](assets/google-tasks.jpg) |

[Inspect the n8n workflow](workflows/twinkle-ai-assistant.json) · [Read the setup guide](docs/setup.md)

## 🚀 Features

| Capability | Tool / Node |
|---|---|
| 💬 Public chat UI with custom dark theme | n8n Chat Trigger (streaming) |
| 🧠 AI brain + fallback model | AI Agent – Google Gemini (primary + fallback); OpenAI / Ollama optional |
| 🗂️ Short-term memory | Simple Memory (window buffer) |
| 📚 Long-term memory (search / create / update / delete) | Airtable |
| 📨 Send messages | Discord webhook, Gmail |
| 📅 Read & create events | Google Calendar |
| ✅ List / create / update / delete tasks | Google Tasks |
| 🔐 Owner verification & role-based permissions | System prompt rules |

## 🏗️ Architecture

```mermaid
flowchart LR
    U[User] --> C[Chat Trigger]
    C --> A[AI Agent Twinkle]
    M[(Simple Memory)] -.-> A
    G[Gemini model + fallback] -.-> A
    A -.-> AT[(Airtable memory)]
    A -.-> D[Discord]
    A -.-> GM[Gmail]
    A -.-> GC[Google Calendar]
    A -.-> GT[Google Tasks]
```

## 📁 Repository structure

```
n8n-twinkle-ai-assistant/
├── workflows/
│   └── twinkle-ai-assistant.json   # n8n workflow (credentials removed)
├── prompts/
│   └── system-prompt.md            # Agent system prompt (template)
├── docs/
│   ├── setup.md                    # Step-by-step setup guide
│   └── airtable-schema.md          # Airtable table structure
├── assets/
│   ├── workflow.png                # Workflow screenshot
│   ├── chat-demo.jpg               # Chat UI demo
│   └── google-tasks.jpg            # Tasks created by the agent
├── docker-compose.yml              # Run n8n locally
├── .env.example                    # Environment variables template
├── .gitignore
├── LICENSE
└── README.md
```

## ⚡ Quick start

```bash
git clone https://github.com/shohagranasuvo/n8n-twinkle-ai-assistant.git
cd n8n-twinkle-ai-assistant
cp .env.example .env
docker compose up -d
```

1. Open **http://localhost:5678**
2. **Workflows → Import from File** → select `workflows/twinkle-ai-assistant.json`
3. Add your credentials (Gemini, Airtable, Gmail, Google Calendar, Google Tasks, Discord)
4. Replace the placeholders (`YOUR_AIRTABLE_BASE_ID`, `your-email@example.com`, `{{OWNER_NAME}}`, …)
5. Activate the workflow and open the public chat URL 🎉

Full guide: [docs/setup.md](docs/setup.md)

## 🔒 Security note

The exported workflow contains **no API keys, tokens, or personal data**.
n8n exports only credential *references*; you must create your own credentials after import.

## 🛠️ Tech stack

n8n · Docker · Google Gemini · OpenAI · Ollama · Airtable · Gmail · Google Calendar · Google Tasks · Discord

## 👤 Author

**Shohag Rana (Shuvo)** – CSE student · GitHub: [@shohagranasuvo](https://github.com/shohagranasuvo)
Feel free to ⭐ the repo, fork it, and build your own assistant!
