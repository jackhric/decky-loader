# Glossary

Definitions of common terms, acronyms, and concepts used in Decky Loader development.

## A

**aiohttp**
: Python library for asynchronous HTTP client/server. Used by Decky's backend for the HTTP server and WebSocket communication.

**API Version**
: Version number in `plugin.json` indicating which Decky API the plugin is compatible with. Currently `1`.

**async/await**
: JavaScript/Python syntax for asynchronous programming. Used throughout Decky for non-blocking operations.

## B

**Backend**
: The Python server component of Decky Loader that runs as a process on the system. Handles plugin subprocesses, provides utility APIs, and communicates with the frontend via WebSocket.

**Big Picture Mode**
: Steam's full-screen interface designed for TVs and controllers. The Steam Deck uses a similar interface called Gaming Mode.

## C

**callable**
: Function from `@decky/api` that creates a typed interface for calling backend methods from the frontend.
```typescript
const myMethod = callable<[arg: string], number>('method_name');
```

**CEF (Chromium Embedded Framework)**
: The web browser engine used by Steam. Decky injects JavaScript into Steam's CEF browser to render the UI.

**CORS (Cross-Origin Resource Sharing)**
: Security feature that restricts web pages from making requests to different domains. Decky's backend allows CORS from `https://steamloopback.host` only.

**CSRF (Cross-Site Request Forgery)**
: Security vulnerability that Decky protects against using tokens. All requests to the backend must include a valid CSRF token.

**CSS Injection**
: Adding custom CSS styles to Steam's UI to modify appearance. Done via `utilities/inject_css_into_tab`.

## D

**Decky**
: Short for Decky Loader. The plugin system this documentation describes.

**DeckyBackend**
: Global object in the frontend that provides APIs for communicating with the backend.
```typescript
await DeckyBackend.call('route/name', args);
```

**DevTools Protocol**
: Chrome/Chromium debugging protocol that Decky uses to inject JavaScript into Steam's browser.

**DFL (Decky Frontend Library)**
: Now called `@decky/ui`. The library providing Steam-styled UI components.

## E

**Environment Variables**
: System variables set in plugin processes. Includes `DECKY_PLUGIN_DIR`, `DECKY_PLUGIN_SETTINGS_DIR`, etc.

**ES Module (ESM)**
: Modern JavaScript module system using `import`/`export`. Decky plugins can use ES modules by setting `"type": "module"` in `package.json`.

**Event**
: Message sent from backend to frontend without a request. Used for pushing updates.
```python
await decky.emit("my_event", {"data": "value"})
```

## F

**flags**
: Permission flags in `plugin.json`. Can be `"root"` (run with root privileges) or `"native"` (allow native code).

**Frontend**
: The React/TypeScript UI component of Decky Loader that runs inside Steam's browser.

## G

**Gaming Mode**
: SteamOS interface on the Steam Deck. Similar to Big Picture Mode on desktop.

**Gamepad UI**
: Steam's controller-friendly interface. Decky injects into the "GamepadUI" tab.

## H

**homebrew**
: Directory on the Steam Deck where Decky and plugins are installed. Located at `~/homebrew/` (`/home/deck/homebrew/`).

**Hot Reload**
: Feature that automatically reloads plugins when their files change. Enabled in Decky developer settings.

## I

**IIFE (Immediately Invoked Function Expression)**
: JavaScript pattern for legacy plugin loading: `(function(){ ... })()`. Used by `PluginLoadType.LEGACY_EVAL_IIFE`.

**Injector**
: Decky component that uses DevTools Protocol to inject JavaScript into Steam's browser.

**IPC (Inter-Process Communication)**
: Communication between plugin subprocess and Decky backend using LocalSocket (Unix socket or named pipe).

## J

**JSX**
: JavaScript XML. Syntax extension for writing React components:
```tsx
<PanelSection title="Hello">
  <div>Content</div>
</PanelSection>
```

## L

**Legacy Mode**
: Old plugin loading method using IIFE evaluation. Modern plugins use ES modules instead.

**Loader**
: Decky component responsible for discovering, loading, and managing plugins. Located at `backend/decky_loader/loader.py`.

**LocalSocket**
: Communication channel between PluginWrapper and SandboxedPlugin using Unix sockets (Linux) or named pipes (Windows).

**Load Type**
: How a plugin's frontend is loaded. Either `LEGACY_EVAL_IIFE` (0) or `ESMODULE_V1` (1).

## M

**main.py**
: Python file in plugin directory containing the `Plugin` class. If present, the plugin has a backend.

**Method Call**
: Request from frontend to backend to execute a plugin method.
```typescript
const result = await callable<[], string>('my_method')();
```

**Modal**
: Dialog box displayed over the main UI. Created with `showModal()` from `@decky/ui`.

## P

**Passive Plugin**
: Plugin without `main.py`. Has only a frontend UI, no backend.

**Plugin**
: Extension that adds functionality to Decky Loader. Can have frontend (React), backend (Python), or both.

**plugin.json**
: Required metadata file in every plugin directory. Contains name, author, flags, and API version.

**PluginLoader**
: Frontend class that manages all loaded plugins, creates Quick Access tabs, and handles plugin events.

**PluginManager**
: Backend class that runs the HTTP/WebSocket server and orchestrates the entire Decky backend.

**PluginWrapper**
: Backend class representing a plugin. Manages the plugin subprocess and handles method calls.

**pnpm**
: Package manager for Node.js. Used instead of npm for faster, more efficient dependency management.

**Process Isolation**
: Each plugin runs in its own subprocess, preventing crashes from affecting other plugins or Decky.

## Q

**Quick Access**
: Steam Deck menu accessed by pressing the "..." button. Where Decky plugins appear.

**QuickAccessTab**
: Tab in the Quick Access menu. Decky adds a tab with the plug icon.

## R

**React**
: JavaScript library for building user interfaces. Decky plugins use React for the frontend.

**Rollup**
: JavaScript bundler used to compile plugin frontend code into a single `dist/index.js` file.

**Route**
: WebSocket endpoint that handles specific backend calls. Registered via `ws.add_route()`.

## S

**SandboxedPlugin**
: Class that runs in the plugin subprocess. Imports plugin's `main.py` and handles method calls.

**semver (Semantic Versioning)**
: Versioning scheme: MAJOR.MINOR.PATCH (e.g., 1.2.3). Used for plugin versions.

**Settings**
: Persistent configuration stored in `~/homebrew/settings/{plugin-name}/`. Accessed via `useSetting()` hook or file I/O.

**Steam Deck**
: Valve's handheld gaming PC running SteamOS. Primary platform for Decky Loader.

**SteamOS**
: Linux-based operating system on the Steam Deck.

**Subprocess**
: Separate process created for each plugin with a Python backend. Provides isolation and independent execution.

## T

**TypeScript**
: Typed superset of JavaScript. Decky plugins are written in TypeScript for better type safety and IDE support.

**Toast**
: Temporary notification that appears on screen. Created via `ToastNotification` from `@decky/api`.

## U

**useSetting**
: React hook for persistent settings. Automatically syncs value with backend storage.
```tsx
const [value, setValue] = useSetting<string>('key', 'default');
```

**Utilities**
: Backend module providing helper APIs like settings management, HTTP requests, CSS injection, etc.

## V

**VFC (VoidFunctionComponent)**
: React component type that doesn't accept children. Common type for plugin components:
```tsx
const MyPlugin: VFC = () => { ... };
```

## W

**WebSocket**
: Protocol for bidirectional communication between frontend and backend. Decky uses WebSocket for all frontend-backend communication.

**WSRouter**
: WebSocket router that handles message routing between frontend and backend. Maps routes to handler functions.

## Acronyms

| Acronym | Full Term | Description |
|---------|-----------|-------------|
| API | Application Programming Interface | Interface for plugins to interact with Decky |
| CEF | Chromium Embedded Framework | Browser engine used by Steam |
| CORS | Cross-Origin Resource Sharing | Security policy for HTTP requests |
| CSRF | Cross-Site Request Forgery | Security attack that Decky protects against |
| CSS | Cascading Style Sheets | Styling language for web pages |
| DFL | Decky Frontend Library | Legacy name for @decky/ui |
| ESM | ECMAScript Module | Modern JavaScript module system |
| HTTP | Hypertext Transfer Protocol | Protocol for web communication |
| IIFE | Immediately Invoked Function Expression | JavaScript pattern |
| IPC | Inter-Process Communication | Communication between processes |
| JSON | JavaScript Object Notation | Data format for configuration |
| JSX | JavaScript XML | Syntax for React components |
| RPC | Remote Procedure Call | Pattern for calling methods remotely |
| UI | User Interface | Visual components |
| VFC | VoidFunctionComponent | React component type |
| WS | WebSocket | Bidirectional communication protocol |

## File Extensions

| Extension | Type | Description |
|-----------|------|-------------|
| .tsx | TypeScript React | TypeScript file with JSX |
| .ts | TypeScript | TypeScript file |
| .jsx | JavaScript React | JavaScript file with JSX |
| .js | JavaScript | JavaScript file |
| .json | JSON | Configuration/data file |
| .py | Python | Python file |
| .md | Markdown | Documentation file |
| .css | CSS | Stylesheet |

## Directory Structure Terms

**~/homebrew/**
: Root directory for Decky on Steam Deck. Contains plugins, settings, data, logs.

**~/homebrew/plugins/**
: Directory containing all installed plugins.

**~/homebrew/settings/{plugin-name}/**
: Directory for plugin settings (DECKY_PLUGIN_SETTINGS_DIR).

**~/homebrew/data/{plugin-name}/**
: Directory for plugin runtime data (DECKY_PLUGIN_RUNTIME_DIR).

**~/homebrew/logs/{plugin-name}/**
: Directory for plugin logs (DECKY_PLUGIN_LOG_DIR).

**dist/**
: Build output directory containing compiled frontend code.

**src/**
: Source code directory for frontend TypeScript/React files.

**node_modules/**
: NPM package dependencies (not distributed with plugin).

## Common Patterns

**Callable Pattern**
: Type-safe method calls from frontend to backend:
```tsx
const method = callable<[InputType], ReturnType>('method_name');
const result = await method(arg);
```

**Event Listener Pattern**
: Subscribe to backend events:
```tsx
const unregister = addEventListener<EventData>('event_name', (data) => {
  // Handle event
});
return () => unregister();  // Cleanup
```

**Setting Pattern**
: Persistent storage:
```tsx
const [value, setValue] = useSetting<Type>('key', defaultValue);
```

**Lifecycle Pattern**
: Plugin initialization and cleanup:
```python
async def _main(self):      # Startup
async def _unload(self):    # Shutdown
async def _migration(self):  # After update
async def _uninstall(self): # Before uninstall
```

## See Also

- [Architecture](architecture.md) - System architecture details
- [Plugin Development](plugin_development.md) - Plugin creation guide
- [API Reference](plugin_development.md#plugin-apis) - API documentation

---

**Last Updated:** 2024

For the latest terminology and API changes, see the [Decky Loader repository](https://github.com/SteamDeckHomebrew/decky-loader).
