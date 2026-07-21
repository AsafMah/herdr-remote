# Quick Start

Get mobile notifications + approval for your herdr agents in 60 seconds.

## 1. Start the relay (macOS, Linux, or Windows)

Herdi.app is the macOS-only menu-bar app. Windows has no native tray app, but the Python relay and web/TUI/Telegram clients run natively.

**macOS/Linux:**

```bash
git clone https://github.com/dcolinmorgan/herdr-remote
cd herdr-remote
uv run --script relay/herdr_relay.py
```

**Windows (PowerShell):**

With Git, [uv](https://docs.astral.sh/uv/), and `herdr` installed:

```powershell
git clone https://github.com/dcolinmorgan/herdr-remote
Set-Location herdr-remote

# Uncomment only the relay settings you need.
# $env:HERDR_RELAY_TOKEN = [guid]::NewGuid().ToString("N")
# $env:HERDR_REMOTES = "user@host-one,user@host-two"
# $env:HERDR_BIN = "C:\path\to\herdr.exe"

./relay/start.ps1
```

The launcher starts the relay and, when `cloudflared` is available, a temporary tunnel; press Ctrl+C to stop both. If `cloudflared` is unavailable, the relay still runs locally and the launcher prints a Windows install hint. Set `$env:HERDR_TUNNEL_MODE = "none"` for local-only use. Plugin commands do not start or manage the relay. The relay discovers `herdr` from `PATH` by default; set `HERDR_BIN` only to override it, and use `HERDR_REMOTES` for a comma-separated list of SSH targets.

## 2. Open the dashboard

On the relay machine, open [http://127.0.0.1:8375](http://127.0.0.1:8375). Localhost access does not require Cloudflare.

For access from a phone or another remote device, open [herdr-remote.pages.dev](https://herdr-remote.pages.dev) on the remote device, tap ⚙, and paste the tunnel URL shown by `./relay/start.ps1`.

## 3. Link the event plugin (macOS, Linux, or Windows)

The Herdr app/server must already be running because `herdr plugin link .` uses Herdr's local API. In a second terminal, from the repository root:

```
herdr plugin link .
herdr plugin list
```

`herdr plugin link .` persists and activates the repository plugin immediately. No herdr restart or `herdr server reload-config` is needed after linking.

The repository plugin pushes status events to the already-running local relay for faster delivery. It does not start the relay. The relay continues polling `herdr`, so the dashboard, TUI, and Telegram bot remain functional without the plugin.

**Alternative macOS remote-relay plugin:**

```bash
herdr plugin install dcolinmorgan/herdr-push
export HERDR_RELAY="https://your-tunnel.trycloudflare.com"
launchctl setenv HERDR_RELAY "$HERDR_RELAY"
herdr server reload-config
```

## 4. Other clients

**Menu bar app** (macOS only; no Windows tray app is included):
Download from [Releases](https://github.com/dcolinmorgan/herdr-remote/releases).

**Telegram bot** (macOS/Linux):
```bash
export HERDR_TG_TOKEN="your-token" HERDR_TG_CHAT_ID="your-id"
uv run relay/herdr_telegram.py
```

**Telegram bot** (Windows PowerShell):
```powershell
$env:HERDR_TG_TOKEN = "your-token"
$env:HERDR_TG_CHAT_ID = "your-id"
uv run relay/herdr_telegram.py
```

**Terminal TUI**:
```
uv run relay/herdr_tui.py
```

## 5. Verify

Run `herdr plugin list` immediately after linking—without restarting herdr or running `herdr server reload-config`—and confirm the linked repository plugin appears. With the separately started relay and [local dashboard](http://127.0.0.1:8375) open, start or use a `herdr` agent. Plugin events should make status changes appear promptly; relay polling still discovers the agent if no event arrives.

On macOS with the alternative remote-relay plugin installed, you can also send a test event:

```bash
herdr plugin action invoke herdr.push test
```

The test agent should appear on your dashboard.
