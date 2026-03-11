# 🦞 Pixel Agents — OpenClaw Dashboard

A pixel art real-time dashboard for monitoring OpenClaw agents. Built as a single HTML file with Canvas 2D rendering and WebSocket connection to the OpenClaw Gateway.

![Pixel Agents](https://img.shields.io/badge/pixel-art-e94560?style=flat-square) ![OpenClaw](https://img.shields.io/badge/OpenClaw-compatible-0f3460?style=flat-square)

## Features

- 🎮 **Pixel art characters** — each agent rendered as a unique pixel character sitting at a desk
- 🔌 **Real-time WebSocket** — connects to OpenClaw Gateway, polls sessions every 2s
- 🎨 **State animations**:
  - **Running** → typing animation, keyboard particles
  - **Thinking** → wobble + speech bubble with animated dots
  - **Idle** → sitting calmly, blinking every 3s
  - **Offline** → grayscale
- 📋 **Click to inspect** — modal with session details (key, model, state, last update)
- 🌙 **Dark theme** — `#1a1a2e` background, `#e94560` accent
- 📝 **Live log panel** — real-time connection events

## Quick Start

1. **Edit `index.html`** — update these constants with your gateway details:
   ```javascript
   const GW_WS    = 'ws://localhost:19789';  // Your gateway WebSocket URL
   const GW_TOKEN = 'your-gateway-token';     // Your gateway auth token
   ```

2. **Serve via HTTP** (WebSocket requires HTTP origin, not `file://`):
   ```bash
   npx serve -p 19790 -s .
   # or
   python -m http.server 19790
   ```

3. **Open** `http://localhost:19790` in your browser

## Requirements

- [OpenClaw](https://github.com/openclaw/openclaw) Gateway running locally
- A modern browser with WebSocket support
- HTTP server (any static file server works)

## Protocol

Connects to OpenClaw Gateway WebSocket using protocol v3:
1. Receives `connect.challenge` event
2. Sends `connect` request with auth token
3. Polls `sessions.list` every 2 seconds

## Agent State Detection

| Condition | State |
|---|---|
| Updated < 5s ago | 🟢 Running |
| Updated < 30s ago | 🟡 Thinking |
| Updated > 30s ago | 🔵 Idle |
| Gateway disconnected | ⚫ Offline |

## Customization

- **Colors**: Edit the `PAL` array for character palettes
- **Timing**: Adjust `2000` (poll interval) in `startPoll()`
- **Layout**: Modify `agentPos()` for different arrangements

## Inspired By

[Pixel Agents](https://github.com/pablodelucca/pixel-agents) by Pablo de Lucca — pixel art coding agents for Claude Code.

## License

MIT
