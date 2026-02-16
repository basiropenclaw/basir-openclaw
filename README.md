# 👁️ BASIR — Backend & AI Smart Intelligent Runtime

> *"Yang melihat dan memahami."*

BASIR is a personal AI coding assistant powered by [OpenClaw](https://github.com/openclaw/openclaw), designed to be a full-stack developer's companion for an entire year.

## 🤖 What is BASIR?

BASIR (**B**ackend & **A**I **S**mart **I**ntelligent **R**untime) is an AI assistant that lives on a server and connects via Telegram, web chat, or any supported channel. Built on top of OpenClaw, BASIR can:

- 💻 **Code** — Write, debug, refactor, and review code
- 🐙 **GitHub** — Manage repos, PRs, issues, and CI/CD
- 🔒 **Security** — Audit and harden servers
- 📝 **Summarize** — Extract key info from articles, docs, and videos
- 🌤️ **Weather** — Check forecasts before heading out
- 🖥️ **Terminal** — Run commands and manage tmux sessions
- 🎨 **Canvas** — Visual UI preview
- ⏰ **Automation** — Cron jobs, reminders, background tasks

## 🏗️ Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Telegram   │────▶│   OpenClaw   │────▶│  AI Models   │
│   Web Chat   │◀────│   Gateway    │◀────│  (Multi LLM) │
└──────────────┘     └──────┬───────┘     └──────────────┘
                            │
                     ┌──────▼───────┐
                     │    BASIR     │
                     │  Workspace   │
                     │  + Skills    │
                     │  + Memory    │
                     └──────────────┘
```

## 🧠 Models

| Model | Role |
|-------|------|
| Claude Opus 4.6 | Primary — general & coding |
| GPT-5.2 Codex | Fallback — optimized for coding |
| GPT-5.1 Codex | Fallback — coding |
| DeepSeek V3 / R1 | Fallback — reasoning |
| Gemini 3 Flash | Fallback — fast responses |
| LLaMA 3.3 70B | Fallback — free tier |

## 🛠️ Active Skills

| Skill | Description |
|-------|-------------|
| `github` | GitHub CLI integration |
| `coding-agent` | Advanced coding assistance |
| `canvas` | Visual UI rendering |
| `healthcheck` | Server security audits |
| `tmux` | Terminal session management |
| `summarize` | Content summarization |
| `weather` | Weather forecasts |

## 🖥️ Server

- **OS:** Debian Bookworm (Linux 6.1)
- **CPU:** 2x AMD EPYC 7763
- **RAM:** 853MB + 4GB swap
- **Disk:** 30GB

## 👤 Author

- **Human:** Muh Bagus Saputro ([@basiropenclaw](https://github.com/basiropenclaw))
- **AI:** BASIR 👁️

## 📄 License

MIT

---

*Powered by [OpenClaw](https://docs.openclaw.ai) 🦞*
