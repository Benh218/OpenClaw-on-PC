# OpenClaw on PC

A step-by-step guide for installing OpenClaw on a Windows desktop or laptop.

OpenClaw is the desktop version of the AnyClaw Android app — same AI agent platform, same chat interface, built for PC.

## What is OpenClaw?

OpenClaw is an open-source personal AI agent platform. It runs as a background service on your computer and provides:
- A **web chat dashboard** at `http://localhost:18789`
- **CLI access** via `openclaw` terminal commands
- **Messaging integrations** (Telegram, Discord, WhatsApp)
- **Skills & plugins** for automation

## System Requirements

- Windows 10 (version 1903+) or Windows 11
- 8 GB RAM minimum (16 GB recommended)
- An API key from an AI provider (Anthropic, OpenAI, OpenRouter, or Ollama for local)

## Quick Install

### One-liner (PowerShell)

1. Right-click **Start** → **Terminal (Admin)**
2. Paste and run:

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

3. Follow the setup wizard:
   - Select **QuickStart** mode
   - Choose your AI provider (Anthropic/OpenAI/Ollama)
   - Enter your API key
   - Default settings for everything else
4. Let the installer finish (it auto-installs Node.js if needed)

### Alternative: WSL2 (more stable for 24/7 use)

1. **PowerShell as Admin** → `wsl --install` → restart
2. Inside Ubuntu terminal:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo bash -
sudo apt install -y nodejs
sudo npm install -g openclaw
openclaw onboard
```

## First Run

After install, start your agent:

```powershell
openclaw gateway start
```

Open your browser to **http://localhost:18789** for the chat dashboard.

Other useful commands:

| Command | What it does |
|---|---|
| `openclaw dashboard` | Opens the web dashboard in your browser |
| `openclaw gateway status` | Check if the service is running |
| `openclaw gateway install` | Install as a Windows service (auto-start) |
| `openclaw status` | Overall agent health |
| `openclaw onboard` | Re-run setup wizard |
| `openclaw update` | Update to latest version |

## What's the Difference from AnyClaw?

| | AnyClaw (Android) | OpenClaw (Desktop) |
|---|---|---|
| Platform | Android APK | Windows / macOS / Linux |
| Interface | Native mobile GUI | Web dashboard + CLI |
| AI models | Same | Same |
| Skills/plugins | Same | Same |
| Runs 24/7 | On phone | On computer |

OpenClaw on desktop gives you the same AI capabilities with more screen space and the ability to run resource-intensive tasks.

## Troubleshooting

**"Port already in use"** — Change the dashboard port:
```powershell
openclaw config set port 18790
```

**"Node.js not found"** — Download from [nodejs.org](https://nodejs.org) (LTS version), re-run installer.

**Gateway not running** — `openclaw gateway start --foreground` shows live logs.

## Links

- Official site: https://openclaw.ai
- Documentation: https://docs.openclaw.ai
- GitHub: https://github.com/openclaw/openclaw
