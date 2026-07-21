# herdr-remote

Agent dashboard for [herdr](https://herdr.dev) -- menu bar, phone, Telegram. Zero config locally, free tunnel for remote.

**[Try the live demo](https://herdr-demo.pages.dev)**

## Install (macOS menu bar, 10 seconds)

[Herdi.app](https://github.com/dcolinmorgan/herdr-remote/releases/latest) is the macOS-only menu-bar app. Download it and drag it to Applications.

Herdi.app monitors all your local herdr agents automatically -- no relay, no config, no account.

```bash
curl -sL https://github.com/dcolinmorgan/herdr-remote/releases/latest/download/Herdi-0.6.3.dmg -o /tmp/Herdi.dmg && open /tmp/Herdi.dmg
```

There is no native Windows tray app. On Windows, run the cross-platform Python relay and use the web app, TUI, or Telegram as described below.

## What you get

- **Live agent timeline** -- who worked when, who blocked, who finished
- **One-tap approvals** from phone, menu bar, or Telegram
- **Daily activity digest** -- `/digest` in Telegram shows working time + block count
- **Terminal interaction** -- read output, send commands, interrupt agents remotely
- **Notifications** -- know instantly when agents need you or finish
- **11 themes** -- dark, herdr, light, sand, clay, dune, nord, rose, dracula, kanagawa, midnight

## Screenshots

| Menu Bar App | Settings |
|:--:|:--:|
| ![Menu bar](public/mac_main.png) | ![Settings](public/mac_settings.png) |

| Agent List | Terminal View |
|:--:|:--:|
| ![Agent list](public/herdr-remote-menu.png) | ![Terminal](public/herdr-remote-quick-menu.png) |

## Remote monitoring (phone/Telegram)

The Python relay runs on macOS, Linux, and Windows for monitoring agents across machines or from your phone.

### macOS/Linux

```bash
herdr plugin install dcolinmorgan/herdr-push
cd herdr-remote/relay && ./start.sh
```

### Windows (PowerShell)

With Git, [uv](https://docs.astral.sh/uv/), and `herdr` installed, make sure the Herdr app/server is already running. `herdr plugin link .` uses Herdr's local API.

```powershell
git clone https://github.com/dcolinmorgan/herdr-remote
Set-Location herdr-remote

# Link and activate the repository-root plugin, then verify the persistent link.
herdr plugin link .
herdr plugin list

# Uncomment only the relay settings you need.
# $env:HERDR_RELAY_TOKEN = [guid]::NewGuid().ToString("N")
# $env:HERDR_REMOTES = "user@host-one,user@host-two"
# $env:HERDR_BIN = "C:\path\to\herdr.exe"

# Start the relay and, when cloudflared is available, a temporary tunnel.
./relay/start.ps1
```

`herdr plugin link .` persists and activates the plugin immediately. No herdr restart or `herdr server reload-config` is needed after linking.

The plugin pushes status events to the already-running local relay for faster delivery; it does not start or manage the relay. The relay also polls `herdr`, so monitoring remains functional if the plugin is absent or not loaded. The relay discovers `herdr` from `PATH` by default; set `HERDR_BIN` only to override it, and use `HERDR_REMOTES` for a comma-separated list of SSH targets.

Open the local dashboard at [http://127.0.0.1:8375](http://127.0.0.1:8375). Cloudflare is not needed for localhost. `./relay/start.ps1` starts the relay and, when `cloudflared` is available, a temporary tunnel; press Ctrl+C to stop both. If `cloudflared` is unavailable, the relay still runs locally and the launcher prints a Windows install hint. Set `$env:HERDR_TUNNEL_MODE = "none"` for local-only use.

For remote access, open [herdr-demo.pages.dev](https://herdr-demo.pages.dev) on the remote device and paste the tunnel URL shown by the launcher. If you have configured a local `herdr-remote` command as a shortcut, you may use it instead of `./relay/start.ps1`; the repository does not install that shortcut.

## Telegram Bot

Full agent interaction:

```bash
export HERDR_TG_TOKEN="your-token"
export HERDR_TG_CHAT_ID="your-chat-id"
uv run relay/herdr_telegram.py
```

| Command | Action |
|---------|--------|
| `/agents` | List all with status |
| `/read` | Read agent output |
| `/reply` | Read + respond in one flow |
| `/send` | Send text to an agent |
| `/trust` | Trust all tools for blocked agent |
| `/interrupt` | Send Ctrl+C |
| `/digest` | Today's activity summary |

## Architecture

```
                    ┌──────────────────────────────┐
                    │  macOS Menu Bar (Herdi.app)   │ <- zero config
                    └──────────────────────────────┘

┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Web App     │  │  Telegram    │  │  TUI         │
│  (phone)     │  │  Bot         │  │  (terminal)  │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                  │                  │
       └───── WebSocket ──┴──────────────────┘
                   │
        ┌──────────┴──────────┐
        │   relay (:8375)     │  <- optional Cloudflare tunnel for remote access
        └──────────┬──────────┘
                   │
     ┌─────────────┼─────────────┐
     │ local poll  │ herdr-push  │
     │ (herdr CLI) │ (HTTP POST) │
     └──────┬──────┘──────┬──────┘
         ┌──┴──┐     ┌────┴────┐
         │herdr│     │herdr    │
         │local│     │remote   │
         └─────┘     └─────────┘
```

## Terminal TUI

```bash
uv run relay/herdr_tui.py
```

## Token Auth

macOS/Linux:

```bash
export HERDR_RELAY_TOKEN="$(openssl rand -hex 16)"
uv run relay/herdr_relay.py
```

Windows PowerShell:

```powershell
$env:HERDR_RELAY_TOKEN = [guid]::NewGuid().ToString("N")
uv run relay/herdr_relay.py
```

## Requirements

- macOS 14+ (Herdi menu-bar app only; no Windows tray app is included)
- Python 3.10+ with [uv](https://docs.astral.sh/uv/) (relay/TUI/bot on macOS, Linux, or Windows)
- `cloudflared` (optional, for access from a remote device)
- herdr 0.7+
- Zero-dep plugin: [`herdr-push`](https://github.com/dcolinmorgan/herdr-push)

## Changelog

### v0.6.0

- **Workspace drill-down** — agents grouped by workspace/space; blocked "Needs you" agents hoisted to top of dashboard before workspace cards
- **Prettier cards** — shadcn-style: 12px radius, subtle borders, hover lift/shadow, `active:scale(0.99)`, cwd display, chevron navigation
- **Web Push (VAPID)** — subscribe in Settings; get notified when agents block even with tab closed; auto-clears when agent unblocks
- **Structured audit log** — all write actions (respond, send_text, send_keys) logged as JSONL to `~/Library/Logs/herdr-remote/audit.log`
- **Push collapse + TTL** — offline devices get only the latest notification (Topic: `herdr-herd`, TTL: 6h), not a burst of stale alerts
- **Count pills** — workspace cards show pane/tab counts at a glance

### v0.5.0

Telegram bot (`/agents /read /send /reply /trust /interrupt`), demo bot, linux setup script.
