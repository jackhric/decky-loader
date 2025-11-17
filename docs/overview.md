# Decky Loader - Overview

## What is Decky Loader?

Decky Loader is a plugin system and extensibility framework for the Steam Deck. It allows developers to extend and customize the Steam Deck's user interface (SteamOS Gaming Mode / Big Picture Mode) through custom plugins written in React and Python.

Decky Loader acts as a bridge between custom code and the Steam Deck's interface, injecting a React-based UI framework and providing backend services that plugins can leverage to:

- Add custom UI elements to the Quick Access menu
- Create full-page interfaces
- Manage persistent settings
- Execute system commands
- Communicate between frontend (React) and backend (Python)
- Inject custom CSS into Steam's UI
- Access Steam's internal APIs

## Who is This Documentation For?

This documentation is for **plugin developers** who want to:

- Understand how Decky Loader works internally
- Create custom plugins for the Steam Deck
- Extend the Steam Deck's user interface
- Add functionality to SteamOS Gaming Mode

If you've never written a Decky plugin before, this guide will walk you through the architecture, APIs, and development workflow.

## Key Concepts

Before diving into plugin development, here are the essential concepts:

### 1. **Dual Architecture: Frontend + Backend**

Decky Loader operates on two layers:

- **Frontend (TypeScript/React)**: Runs inside Steam's Chromium browser, renders UI components
- **Backend (Python)**: Runs as a local HTTP/WebSocket server, manages plugins and system operations

```
┌────────────────────────────────────┐
│    Steam Client (CEF Browser)      │
│  ┌──────────────────────────────┐  │
│  │  Decky Frontend (React/TS)   │  │
│  │  - Plugin UI components      │  │
│  │  - Quick Access tabs         │  │
│  └──────────┬───────────────────┘  │
└─────────────┼──────────────────────┘
              │ WebSocket (ws://127.0.0.1:1337)
              ▼
┌─────────────────────────────────────┐
│  Decky Backend (Python/aiohttp)     │
│  - HTTP/WebSocket server            │
│  - Plugin manager                   │
│  - System utilities                 │
│  - Settings manager                 │
└─────────────────────────────────────┘
```

### 2. **Plugin Isolation**

Each plugin with a Python backend runs in its own subprocess:

- Plugins cannot crash the entire loader
- Plugins can be reloaded independently
- Isolated environment prevents conflicts

### 3. **UI Injection via DevTools Protocol**

Decky doesn't modify Steam's files. Instead:

1. Backend connects to Steam's Chromium DevTools endpoint
2. Injects JavaScript via `Runtime.evaluate`
3. Frontend loads as an ES module
4. React components render into Steam's existing UI using portals

### 4. **Plugin Types**

Plugins can be:

- **Frontend-only**: Just React UI (no `main.py`)
- **Backend-only**: Just Python services (no frontend)
- **Full-stack**: Both frontend UI and backend services

## How Decky Integrates with Steam

```mermaid
sequenceDiagram
    participant Steam
    participant Injector
    participant Frontend
    participant Backend
    participant Plugin

    Backend->>Injector: Start DevTools client
    Injector->>Steam: Connect to localhost:8080
    Injector->>Steam: Runtime.evaluate (inject script)
    Steam->>Frontend: Load http://localhost:1337/frontend/index.js
    Frontend->>Backend: Fetch auth token
    Frontend->>Backend: Connect WebSocket
    Frontend->>Backend: Request plugin list
    Backend->>Plugin: Start plugin subprocess
    Backend->>Frontend: Send plugin metadata
    Frontend->>Frontend: Render plugin UI
```

## Project Structure

```
decky-loader/
├── frontend/                # React/TypeScript UI
│   ├── src/
│   │   ├── index.ts        # Bootstrap entry point
│   │   ├── start.tsx       # Initializes PluginLoader
│   │   ├── plugin-loader.tsx  # Core orchestrator
│   │   └── components/     # UI components
│   └── package.json
│
├── backend/                 # Python server
│   └── decky_loader/
│       ├── main.py         # PluginManager (server)
│       ├── loader.py       # Plugin loading logic
│       ├── injector.py     # CEF injection
│       ├── wsrouter.py     # WebSocket router
│       ├── utilities.py    # Utility APIs
│       └── plugin/
│           ├── plugin.py   # PluginWrapper
│           └── sandboxed_plugin.py  # Plugin subprocess
│
└── plugins/                 # Installed plugins (runtime)
    └── example-plugin/
        ├── plugin.json     # Required metadata
        ├── main.py         # Optional backend
        └── dist/
            └── index.js    # Optional frontend
```

## Technology Stack

### Frontend
- **Language**: TypeScript 5.4.5
- **Framework**: React 19.1.1
- **UI Library**: `@decky/ui` (Steam UI components)
- **Bundler**: Rollup 4.22.4
- **Internationalization**: i18next + react-i18next

### Backend
- **Language**: Python 3.10-3.13
- **Web Framework**: aiohttp 3.10.11 (async HTTP/WebSocket server)
- **Process Management**: multiprocessing
- **File Watching**: watchdog 4.x (for hot reload)
- **Packaging**: PyInstaller (distributable executable)

## What Can Plugins Do?

Plugins have access to:

### UI Capabilities
- Add tabs to the Quick Access menu
- Create full-page routes
- Use Steam's native UI components (buttons, panels, modals, etc.)
- Inject custom CSS into Steam's interface
- Show toasts and notifications
- Open modals and dialogs

### Backend Capabilities
- Run persistent Python services
- Execute shell commands
- Read/write files
- Make HTTP requests (bypassing CORS)
- Store persistent settings (JSON-based)
- Emit events to the frontend
- Access system information

### Communication
- WebSocket-based RPC between frontend and backend
- Event-driven architecture
- Async/await patterns throughout

## Getting Started

To develop a Decky plugin, you'll typically:

1. **Clone the plugin template**
   ```bash
   git clone https://github.com/SteamDeckHomebrew/decky-plugin-template
   ```

2. **Write your frontend UI** (React/TypeScript in `src/`)
   ```tsx
   export default function MyPlugin() {
     return <div>Hello from Decky!</div>;
   }
   ```

3. **Optional: Write backend services** (`main.py`)
   ```python
   class Plugin:
       async def my_method(self):
           return "Hello from Python!"
   ```

4. **Build and deploy**
   ```bash
   pnpm run build  # Creates dist/index.js
   # Copy to Steam Deck's ~/homebrew/plugins/
   ```

5. **Install and test** on your Steam Deck

## Documentation Roadmap

This documentation is organized into the following sections:

1. **[Architecture](architecture.md)** - Detailed system architecture and design patterns
2. **[Plugin Development](plugin_development.md)** - Step-by-step guide to creating plugins
3. **[UI Guide](ui_guide.md)** - Working with React and Steam UI components
4. **[Backend Integration](backend_integration.md)** - Python backend development
5. **[Lifecycle](lifecycle.md)** - Plugin loading, execution, and shutdown
6. **[Capabilities & Limitations](capabilities_and_limitations.md)** - What you can and cannot do
7. **[Example Plugins](example_plugins.md)** - Practical code examples
8. **[Build & Distribution](build_and_distribution.md)** - Packaging and deployment
9. **[Glossary](glossary.md)** - Common terms and definitions

## Community and Support

- **GitHub Repository**: [SteamDeckHomebrew/decky-loader](https://github.com/SteamDeckHomebrew/decky-loader)
- **Plugin Template**: [SteamDeckHomebrew/decky-plugin-template](https://github.com/SteamDeckHomebrew/decky-plugin-template)
- **Plugin Database**: [SteamDeckHomebrew/decky-plugin-database](https://github.com/SteamDeckHomebrew/decky-plugin-database)

## Version Information

This documentation covers:
- Decky Loader API Version: **1**
- Plugin Load Types: **LEGACY_EVAL_IIFE (0)** and **ESMODULE_V1 (1)**
- Backend Protocol: WebSocket-based RPC
- Supported Python: 3.10 - 3.13

## Next Steps

Start with the **[Architecture](architecture.md)** guide to understand how Decky Loader works under the hood, or jump directly to **[Plugin Development](plugin_development.md)** to start building your first plugin.
