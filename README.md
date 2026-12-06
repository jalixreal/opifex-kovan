<div align="center">

<img src="./assets/hero-banner.svg" alt="Opifex Kovan Banner" width="100%" />

<br />

<p>
  <img src="https://img.shields.io/badge/Platform-Windows%2011-0f0c29?style=for-the-badge&logo=windows&logoColor=b9adff" alt="Windows 11" />
  <img src="https://img.shields.io/badge/Electron-Desktop-0f0c29?style=for-the-badge&logo=electron&logoColor=b9adff" alt="Electron" />
  <img src="https://img.shields.io/badge/TypeScript-React%2019-0f0c29?style=for-the-badge&logo=typescript&logoColor=b9adff" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Opifex-Ecosystem-0f0c29?style=for-the-badge&color=7c6cff" alt="Opifex Ecosystem" />
</p>

**A calm, high-craft Windows 11 desktop control center for Discord bots, Node.js, Python, web servers, and `.exe` processes.**

</div>

---

## Overview

**Opifex Kovan** brings all of your bots and background processes under a single, unified desktop roof. Powered by an independent local background agent (`Kovan Agent`), it keeps your processes running smoothly even when the UI is closed, while giving you real-time observability, safe test cloning, built-in code editing, load testing, a local REST API, and a full CLI.

### Key Highlights

- **Hexagonal Honeycomb Dashboard** — Monitor all bots at a glance with live status rings, server/voice counters, maintenance mode, and multi-select bulk actions.
- **Command Palette (`Ctrl+K`)** — Start, stop, restart, or jump to any bot or feature instantly from the keyboard.
- **Built-in Code Editor & Git** — Inspect and edit bot files directly inside Kovan with Monaco Editor and one-click *Save & Restart*.
- **Kovan Marketplace (Pazar)** — Install modular SDK features (Giveaways, Welcome Cards, Leveling) or import bot templates from a folder, ZIP, or Git URL.
- **Offline Load Testing Simulator** — Benchmark slash command latency (`p50 / p95 / p99`), error rates, event loop lag, and RAM delta with zero requests sent to Discord.
- **Kovan Threat Network (Ağ)** — Peer-to-peer signed threat intelligence sharing (raid IDs, scam domains, spam patterns) with zero personal data exchanged.
- **Local REST API & `kovan` CLI** — Automate everything from Stream Deck, PowerShell, or terminal scripts.

---

## Visual Tour

### Honeycomb Dashboard
Live overview of all managed bots in a hexagonal grid with multi-select bulk controls (`Start`, `Restart`, `Stop`), maintenance mode toggle, and real-time fleet metrics.

<img src="./assets/honeycomb-dashboard.png" alt="Opifex Kovan Honeycomb Dashboard" width="100%" />

---

### Quick Command Palette
Fast keyboard-first navigation and bulk actions without leaving your workflow.

<img src="./assets/command-palette.png" alt="Opifex Kovan Command Palette" width="100%" />

---

### Built-in Code Editor
Edit bot source files directly with syntax highlighting, file tree, Git tab, and instant *Save & Restart* deployment.

<img src="./assets/code-editor.png" alt="Opifex Kovan Code Editor" width="100%" />

---

### Kovan Marketplace
Extend bots with built-in SDK modules and reusable templates — or import custom modules via folder, ZIP archive, or Git URL.

<img src="./assets/marketplace.png" alt="Opifex Kovan Marketplace" width="100%" />

---

### Load Testing & Server Simulator
Stress-test commands locally before going live. Measure `p50 / p95 / p99` latency, error rate, event loop delay, and memory impact safely.

<img src="./assets/load-tester.png" alt="Opifex Kovan Load Tester" width="100%" />

---

### Kovan Threat Network
Share and sync cryptographically signed threat signatures (scam domains, raid IDs, spam patterns) across trusted Kovan peers.

<img src="./assets/threat-network.png" alt="Opifex Kovan Threat Network" width="100%" />

---

## Architecture

```mermaid
flowchart LR
    UI["Opifex Kovan UI\n(Electron + React 19 + Tailwind)"] <-->|Local IPC / WS| Agent["Kovan Background Agent\n(Node.js Process Supervisor)"]
    CLI["kovan CLI"] -->|Bearer Token| API["Local REST API\n127.0.0.1"]
    SD["Stream Deck / Scripts"] -->|Bearer Token| API
    API <--> Agent
    Agent --> B1["Discord Bots\n(discord.js + kovan-baglanti)"]
    Agent --> B2["Python / Node.js / Web / .exe"]
    Agent <--> Net["Kovan Peer Network\n(Signed Threat Intel)"]
```

---

## Local REST API & CLI

Kovan Agent exposes a localhost-only (`127.0.0.1`) HTTP REST API secured with a bearer token stored in `%APPDATA%\OpifexKovan\agent.json`.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/bots` | List all managed bots and processes |
| `GET` | `/bots/:id` | Get detailed status and metrics for a bot |
| `POST` | `/bots/:id/start` | Start a bot or process |
| `POST` | `/bots/:id/stop` | Stop a bot or process |
| `POST` | `/bots/:id/restart` | Restart a bot or process |
| `GET` | `/bots/:id/logs?lines=100` | Fetch recent `stdout` / `stderr` logs |
| `GET` | `/events?limit=50` | Fetch recent Kovan lifecycle events |

### CLI Examples

```bash
kovan list
kovan start my-bot
kovan restart my-bot
kovan logs my-bot -f --lines 100
```

---

## Tech Stack

- **Desktop & UI:** Electron, electron-vite, React 19, TypeScript, Tailwind CSS v4, Zustand, Lucide Icons, Monaco Editor
- **Core & Agent:** Node.js, Local HTTP REST API, WebSocket IPC, `kovan-baglanti` SDK, `kovan` CLI
- **Design System:** Opifex Dark (`#08080d` base, `#7c6cff` violet accent, Inter + JetBrains Mono)

---

<div align="center">
  <sub>Built by <a href="https://github.com/jalixreal">Jalix</a> · <strong>Opifex Technologies</strong></sub>
</div>
