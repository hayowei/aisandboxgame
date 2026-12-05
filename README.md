<p align="center">
  <img src="assets/logos/logo-sandbox.jpg" width="100" alt="AI Sandbox Game logo">
</p>

<h1 align="center">AI Sandbox Game</h1>

<p align="center">
  A local-first, LLM-driven sandbox RPG framework.<br>
  Agent orchestration · Structured world building · Persistent game state
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-5.0.0-2ea043?style=flat-square" alt="Version 5.0.0">
  <a href="LICENSE"><img src="https://img.shields.io/badge/code-AGPL--3.0%2B-3979bb?style=flat-square" alt="Code: AGPL-3.0-or-later"></a>
  <a href="prompts/LICENSE"><img src="https://img.shields.io/badge/prompts-CC%20BY--NC--SA%204.0-92783d?style=flat-square" alt="Prompts: CC BY-NC-SA 4.0"></a>
  <a href="https://github.com/hayowei/aisandboxgame/stargazers"><img src="https://img.shields.io/github/stars/hayowei/aisandboxgame?style=flat-square&color=777777" alt="Stars"></a>
  <a href="https://github.com/hayowei/aisandboxgame/network/members"><img src="https://img.shields.io/github/forks/hayowei/aisandboxgame?style=flat-square&color=777777" alt="Forks"></a>
</p>

<p align="center">
  <a href="https://aisandboxgame.com"><img src="https://img.shields.io/badge/Website-333333?style=flat-square" alt="Website"></a>
  <a href="#getting-started"><img src="https://img.shields.io/badge/Quick%20Start-555555?style=flat-square" alt="Quick Start"></a>
  <a href="#system-architecture"><img src="https://img.shields.io/badge/Architecture-555555?style=flat-square" alt="Architecture"></a>
  <a href="https://github.com/hayowei/aisandboxgame/releases"><img src="https://img.shields.io/badge/Releases-555555?style=flat-square&logo=github&logoColor=white" alt="Releases"></a>
  <a href="https://github.com/hayowei/aisandboxgame/issues"><img src="https://img.shields.io/badge/Issues-555555?style=flat-square&logo=github&logoColor=white" alt="Issues"></a>
</p>

<p align="center">
  <img src="assets/launcher/readme-hero.png" width="100%" alt="AI Sandbox Game interface">
</p>

## Overview

AI Sandbox Game is a browser-based framework for LLM-driven role-playing and world simulation. It separates structured world authoring, narrative orchestration, game mechanics, model communication, and persistent game state.

The public web application supports bring-your-own-key (BYOK) model configuration and can be served without a dedicated application backend. Its game systems include NPC state and relationships, dice-based checks, inventory, status panels, hex-grid navigation, in-game SMS, and persistent saves.

| Component | Purpose |
| --- | --- |
| Agent runtime | Tool-based orchestration and structured game turns |
| World authoring | Create, validate, import, and edit reusable world cards |
| Model adapters | Multiple API protocol families and custom endpoints |
| Local persistence | Browser-native world-card and save storage |

## System Architecture

<p align="center"><img src="docs/diagrams/architecture.svg" width="720" alt="Conceptual system architecture: browser application, world and story runtimes, shared services, model APIs and local persistence"></p>

The application uses native JavaScript and selected precompiled React islands. `GameState`, `EventBus`, and `ServiceRegistry` provide shared state, event distribution, and the save/restore lifecycle. The AI layer integrates model adapters, tool registration, and specialized workflows.

The diagrams describe component responsibilities rather than exact call graphs.

## Core Engines

### PZWC — World Card Engine

PZWC constructs structured world cards from a natural-language brief through clarification, planning, approval, incremental construction, and validation. Completed drafts are persisted to the world-card library.

The separate P3 editor supports inspection, schema lookup, consistency checks, reviewable RFC 6902 JSON Patch operations, and undo.

<p align="center"><img src="docs/diagrams/pzwc.svg" width="720" alt="World authoring lifecycle from user requirements to a persisted card and P3 editing"></p>

Entry points: [PZWC controller](js/services/pzwcDesignController.js) · [Design service](js/services/designService.js) · [P3 editor](js/services/p3/) · [World card manager](js/services/worldCardManager.js)

### PZGM — Game Master Engine

PZGM coordinates a complete game turn: streamed narration, dice-based resolution, NPC reactions, world expansion, tool interactions, state settlement, and choices. Its host controller integrates the resulting `turnResult` and `nextSave` with the existing application and save lifecycle.

<p align="center"><img src="docs/diagrams/pzgm.svg" width="720" alt="Conceptual game-turn execution and outputs"></p>

New games select PZGM when its runtime and controller are available. Existing legacy ReAct saves retain the original runtime for compatibility. The legacy workflow implements parallel narrative and read-only branches alongside NPC reaction and action classification, followed by settlement and closing stages.

Entry points: [PZGM controller](js/services/pzgmStoryController.js) · [Engine selection](js/config/storyEngineFlag.js) · [Legacy ReAct workflow](js/services/ai/react.js) · [Tool registry](js/services/toolRegistry.js)

## Game Systems

| System | Implementation |
| --- | --- |
| NPCs | Cognitive and relationship state, reactions, character dossiers |
| Action resolution | Dice checks, player choices, game-state updates |
| World navigation | Hex-grid generation, terrain, and location tracking |
| Inventory and status | Items, attributes, structured state and settlement |
| Memory and timeline | Narrative history, summaries, timeline data |
| Communication | In-game SMS and character interactions |
| Persistence | Save slots, state restoration, and schema migrations |

## Model Compatibility

The AI layer supports multiple API protocol families through model adapters.

<p align="center"><img src="docs/diagrams/providers.svg" width="720" alt="OpenAI-compatible, Anthropic and Gemini API adapter families"></p>

API keys, model IDs, and custom endpoints are configured by the user. Tool-calling, streaming, and browser CORS compatibility depend on the selected model and endpoint. Live inference requires access to a compatible model service.

See [AI adapters](js/services/aiAdapters.js) and [provider configuration](js/services/ai/provider.js).

## Technology Stack

| Layer | Technology |
| --- | --- |
| Application | HTML, CSS, JavaScript |
| UI | Native DOM and React islands |
| AI integration | Streaming and function calling |
| Local storage | IndexedDB and localStorage |
| Structured editing | JSON Pointer and RFC 6902 JSON Patch |
| Caching | Service Worker and Cache API |
| Deployment | Static web hosting |

## Getting Started

The supplied public web distribution includes precompiled runtime modules; no build step is required to serve it.

```bash
git clone https://github.com/hayowei/aisandboxgame.git
cd aisandboxgame
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080), configure your LLM provider and API key in the application, and select or create a world card.

For remote deployment, use HTTPS and serve the repository's static files from the site root. Keep API credentials private. Browser storage is origin-specific; export important saves before changing the hosting origin or clearing site data.

The project includes service-worker and PWA infrastructure. Full installation and offline caching depend on the deployment assets; model requests still require access to the configured endpoint.

## Project Structure

```text
aisandboxgame/
├── assets/          Static assets and vendored dependencies
├── css/             Application styles
├── dist/            Precompiled engines and React UI islands
├── docs/diagrams/   Architecture and workflow diagrams
├── js/
│   ├── core/        Shared state, events and service lifecycle
│   ├── services/    AI orchestration and application logic
│   ├── tools/       Agent tool implementations
│   ├── skills/      Settlement skills
│   ├── stores/      Local persistence
│   ├── analyzers/   Character and state analysis
│   ├── map/         Hex-grid navigation
│   ├── renderers/   Output rendering
│   ├── migrations/  Data-schema migrations
│   └── ui/          UI controllers
├── prompts/         Bundled prompts and world-card data
├── index.html       Browser application entry
└── sw.js            Service Worker
```

### Public distribution

The repository includes browser application source and precompiled modules under `dist/`, including PZWC, PZGM, and UI islands. Their original build inputs and build scripts are not included in the current public tree. Running the supplied distribution and rebuilding all of its components from original source are distinct tasks.

## Licensing

This repository uses separate licenses for framework code and bundled creative assets, not a choice of alternative licenses for the same material.

<p align="center"><img src="docs/diagrams/licensing.svg" width="720" alt="Separate licensing for framework code, bundled creative assets, and third-party materials"></p>

- **Framework code:** [AGPL-3.0-or-later](LICENSE). Commercial use is permitted subject to its terms.
- **Bundled prompts and world settings:** [CC BY-NC-SA 4.0](prompts/LICENSE), as described in [prompts/README.md](prompts/README.md). Commercial use of covered material requires separate permission from the relevant rights holder unless an applicable legal exception permits it.
- **Third-party materials:** their respective licenses apply; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

See [LICENSING.md](LICENSING.md) for the complete scope. *The diagram is a summary; the applicable license texts and law govern.*

## Community

<p align="center">
  <a href="https://qm.qq.com/q/LYMQ4xXJ2o"><img src="https://img.shields.io/badge/QQ%20Group-1EBAFC?style=flat-square&logo=tencentqq&logoColor=white" alt="QQ Group"></a>
  <a href="https://b23.tv/UiDMUQA"><img src="https://img.shields.io/badge/Bilibili-FB7299?style=flat-square&logo=bilibili&logoColor=white" alt="Bilibili"></a>
  <a href="https://discord.gg/JdrUx6hfJ"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/hayowei/aisandboxgame/issues"><img src="https://img.shields.io/badge/GitHub%20Issues-333333?style=flat-square&logo=github&logoColor=white" alt="GitHub Issues"></a>
</p>

## Disclaimer

This project does not bundle AI models or private API credentials. Users are responsible for their deployment, use of third-party AI services, and compliance with applicable laws and service terms. The software is provided without warranty, subject to the applicable licenses and law.

---

<p align="center">Copyright © 2026 hayowei</p>
