# AgentJuggler

Orchestrate multiple AI coding agents across your projects. One interface, real terminals, zero chaos.

## What is AgentJuggler?

A desktop app for developers who juggle multiple AI coding agents (Claude, Codex) and projects at the same time. Instead of drowning in terminal tabs, AgentJuggler groups everything by project — your agents, your bash sessions, your tools — all in one place.

- **Multi-project tabs** — open several projects, switch with Ctrl+1-9
- **Up to 10 worktabs per project** — each is a real PTY terminal, not a fake console
- **AI agent support** — launch Claude, Codex, or plain Bash per worktab
- **FORK worktab** — duplicate agent state into independent forks, run in parallel
- **Session persistence** — remembers your layout on restart
- **System tray app** — runs as a tray icon, opens in your browser
- **Local-first** — no cloud, no accounts, no telemetry

## Download

Grab the latest release from the [Releases](../../releases) page.

### Linux x86_64 (fully supported)

```bash
# Download the latest release from the Releases page, then:
chmod +x AgentJuggler
./AgentJuggler
```

### Other platforms

| Platform | Status |
|---|---|
| Linux x86_64 | Fully supported |
| Linux ARM | Coming soon |
| macOS | Coming soon |

## Requirements

- Linux x86_64 (for now)
- Claude Code and/or Codex CLI installed for AI agent worktabs
- No API keys needed for the app itself — agents use your existing CLI setup

## How It Works

AgentJuggler installs as a standalone desktop app (~78 MB). The system tray icon launches a local server on `localhost:8080` and opens the UI in your browser. Everything runs on your machine.

## Links

- **Website:** [agentjuggler.com](https://agentjuggler.com)
- **Blog / Updates:** [agentjuggler.com/blog](https://agentjuggler.com/blog)
- **Follow development:** [@Pawon_Pawon on X](https://x.com/Pawon_Pawon)

## Issues & Feature Requests

Found a bug or have an idea? [Open an issue](../../issues).

## License

AgentJuggler is proprietary software. See [LICENSE](LICENSE) for details.
