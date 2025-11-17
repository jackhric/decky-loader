# Architecture

This document provides a comprehensive technical overview of Decky Loader's architecture, explaining how the system works at a deep level.

## Table of Contents

1. [System Overview](#system-overview)
2. [Frontend Architecture](#frontend-architecture)
3. [Backend Architecture](#backend-architecture)
4. [Plugin System](#plugin-system)
5. [Communication Layer](#communication-layer)
6. [UI Injection Mechanism](#ui-injection-mechanism)
7. [Data Flow](#data-flow)
8. [Security Model](#security-model)

## System Overview

Decky Loader follows a **client-server architecture** with **process isolation** for plugins:

```
┌─────────────────────────────────────────────────────────────┐
│                     Steam Client (CEF)                       │
│  ┌────────────────────────────────────────────────────────┐ │
│  │         Decky Frontend (React/TypeScript)              │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │ │
│  │  │ PluginLoader │  │  UI Patches  │  │   Plugins   │  │ │
│  │  └──────┬───────┘  └──────────────┘  └─────────────┘  │ │
│  └─────────┼─────────────────────────────────────────────┘ │
└────────────┼──────────────────────────────────────────────┘
             │ WebSocket (port 1337)
             ▼
┌──────────────────────────────────────────────────────────────┐
│          Decky Backend (Python/aiohttp)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │PluginManager │  │   WSRouter   │  │    Utilities     │   │
│  └──────┬───────┘  └──────────────┘  └──────────────────┘   │
│         │                                                     │
│  ┌──────▼─────────────────────────────────────────────────┐  │
│  │                Loader (Plugin Manager)                  │  │
│  └──────┬──────────────────────────────────────────────────┘  │
└─────────┼──────────────────────────────────────────────────┘
          │ Socket IPC
          ▼
┌─────────────────────────────────────────┐
│         Plugin Subprocesses             │
│  ┌────────────┐  ┌────────────┐         │
│  │  Plugin A  │  │  Plugin B  │  ...    │
│  │  (main.py) │  │  (main.py) │         │
│  └────────────┘  └────────────┘         │
└─────────────────────────────────────────┘
```

### Key Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Frontend** | React 19 + TypeScript | UI rendering, plugin interface |
| **Backend** | Python 3.10-3.13 + aiohttp | HTTP/WS server, plugin management |
| **WSRouter** | WebSocket | Frontend ↔ Backend communication |
| **PluginManager** | Python multiprocessing | Plugin process orchestration |
| **Injector** | Chrome DevTools Protocol | UI injection into Steam |
| **Loader** | File watcher + dynamic import | Plugin discovery and loading |

## Frontend Architecture

### Entry Points and Bootstrap Sequence

The frontend bootstraps in multiple stages:

```
1. Steam starts → CEF browser initialized
2. Backend Injector connects to CEF DevTools (http://localhost:8080)
3. Injector executes script via Runtime.evaluate:
   - Checks if Decky already loaded (window.deckyHasLoaded)
   - Imports http://localhost:1337/frontend/index.js
4. index.ts loads:
   - Waits for Steam App initialization (BFinishedInitStageOne)
   - Extracts React/ReactDOM from Steam's webpack
   - Sets up global JSX runtime
   - Imports @decky/ui library
   - Fetches authentication token
   - Connects WebSocket
   - Imports start.tsx
5. start.tsx executes:
   - Initializes i18next for translations
   - Creates global PluginLoader instance
   - Calls DeckyPluginLoader.init()
6. PluginLoader.init():
   - Creates Quick Access tabs
   - Fetches plugin list from backend
   - Loads plugin frontends
   - Renders UI
```

**Key Files:**

- `frontend/src/index.ts` - Bootstrap and setup
- `frontend/src/start.tsx` - PluginLoader initialization
- `frontend/src/plugin-loader.tsx` - Main orchestrator (500+ lines)
- `frontend/src/wsrouter.ts` - WebSocket client

### PluginLoader Class

Located at: `frontend/src/plugin-loader.tsx`

The `PluginLoader` class is the frontend's **central orchestrator**:

```typescript
class PluginLoader extends Logger {
  private plugins: Plugin[] = [];
  private tabsHook: TabsHook = new TabsHook();
  public routerHook: RouterHook = new RouterHook();
  public toaster: Toaster = new Toaster();
  private deckyState: DeckyState = new DeckyState();
  private pluginEventListeners: Map<string, listenerMap> = new Map();

  constructor() {
    // Register backend event listeners
    DeckyBackend.addEventListener('loader/notify_updates', ...);
    DeckyBackend.addEventListener('loader/import_plugin', ...);
    DeckyBackend.addEventListener('loader/unload_plugin', ...);

    // Initialize UI hooks
    this.tabsHook.init();

    // Add Decky tab to Quick Access
    this.tabsHook.add({
      id: QuickAccessTab.Decky,
      content: <PluginView />,
      icon: <FaPlug />
    });

    // Register routes
    this.routerHook.addRoute('/decky/store', () => <StorePage />);
    this.routerHook.addRoute('/decky/settings', () => <SettingsPage />);

    // Load plugins
    this.loadPlugins();
  }
}
```

**Responsibilities:**

- Manages plugin lifecycle (import, reload, unload)
- Creates and manages Quick Access tabs
- Routes navigation for Decky pages
- Handles plugin updates and notifications
- Coordinates between plugins and backend
- Provides global state via `DeckyState` context

### Frontend State Management

Decky uses **React Context** for global state:

```typescript
// DeckyState stores:
class DeckyState {
  publicState: () => {
    plugins: Plugin[];
    updates: Map<string, any>;
    hasLoaderUpdate: boolean;
    isLoaderUpdating: boolean;
    activePlugin: Plugin | null;
    notifications: Notification[];
  }
}

// Access in components:
function MyComponent() {
  const { plugins, updates } = useDeckyState();
  // ...
}
```

### UI Hooks System

Decky provides several hooks to patch Steam's UI:

**TabsHook** (`tabs-hook.ts`):
```typescript
// Adds tabs to Quick Access menu
tabsHook.add({
  id: QuickAccessTab.Decky,
  title: "Decky",
  content: <YourComponent />,
  icon: <YourIcon />
});
```

**RouterHook** (`router-hook.ts`):
```typescript
// Adds routes for full-page navigation
routerHook.addRoute('/decky/my-page', () => <MyPage />);
// Navigate: Navigation.Navigate('/decky/my-page')
```

### Frontend Build Configuration

**rollup.config.js**:
```javascript
{
  input: 'src/index.ts',
  output: {
    dir: '../backend/decky_loader/static',
    format: 'esm',  // ES Module
  },
  external: ['react', 'react-dom'],  // Use Steam's versions
  plugins: [
    typescript(),
    resolve(),
    commonjs(),
    externalGlobals({
      'react': 'SP_REACT',              // Steam's React
      'react-dom': 'SP_REACTDOM'        // Steam's ReactDOM
    })
  ]
}
```

**Why ES modules?**
- Modern import/export syntax
- Tree-shaking for smaller bundles
- Dynamic imports for lazy loading
- Better integration with Steam's webpack

## Backend Architecture

### PluginManager - Main Orchestrator

Located at: `backend/decky_loader/main.py`

The `PluginManager` class runs the entire backend:

```python
class PluginManager:
    def __init__(self, loop: AbstractEventLoop) -> None:
        self.loop = loop
        self.reinject: bool = True

        # aiohttp web application
        self.web_app = Application()
        self.web_app.middlewares.append(csrf_middleware)

        # CORS configuration
        self.cors = aiohttp_cors.setup(self.web_app, defaults={
            "https://steamloopback.host": aiohttp_cors.ResourceOptions(
                expose_headers="*",
                allow_headers="*",
                allow_credentials=True
            )
        })

        # Core services
        self.ws = WSRouter(self.loop, self.web_app)
        self.plugin_loader = Loader(self, self.ws, plugin_path, ...)
        self.settings = SettingsManager("loader", settings_path)
        self.plugin_browser = PluginBrowser(...)
        self.utilities = Utilities(self)
        self.updater = Updater(self)

        # HTTP routes
        self.web_app.add_routes([
            get("/auth/token", self.get_auth_token)
        ])
```

**Startup sequence:**
1. Create `Application` instance
2. Configure CORS for `https://steamloopback.host`
3. Initialize WSRouter for WebSocket handling
4. Create Loader for plugin management
5. Start HTTP server on `127.0.0.1:1337`
6. Start injector loop to inject into Steam
7. Load plugins from `~/homebrew/plugins/`

### Loader - Plugin Discovery and Management

Located at: `backend/decky_loader/loader.py`

The `Loader` class handles plugin discovery, loading, and hot reload:

```python
class Loader:
    def __init__(self, plugin_path: str, live_reload: bool = True):
        self.plugins: dict[str, PluginWrapper] = {}
        self.plugin_path = plugin_path
        self.watcher: PluginFileWatcher | None = None  # File watcher

    async def import_plugins(self):
        """Scan plugin_path and load all plugins"""
        for directory in os.listdir(self.plugin_path):
            plugin_dir = path.join(self.plugin_path, directory)
            plugin_json = path.join(plugin_dir, "plugin.json")

            if path.isfile(plugin_json):
                main_file = path.join(plugin_dir, "main.py")
                await self.import_plugin(main_file, directory)

        if self.live_reload:
            self.enable_reload()  # Start file watcher

    async def import_plugin(self, file: str, plugin_directory: str):
        """Load a single plugin"""
        plugin = PluginWrapper(
            file,
            plugin_directory,
            self.plugin_path,
            self.emit_plugin_event
        )
        plugin.start()  # Starts subprocess if main.py exists

        self.plugins[plugin.name] = plugin

        # Notify frontend
        await self.ws.emit("loader/import_plugin", {
            "name": plugin.name,
            "version": plugin.version,
            ...
        })
```

**Key Features:**
- **File watching**: Monitors plugin directories for changes
- **Hot reload**: Automatically reloads plugins when files change
- **Crash resilience**: Plugin crashes don't affect other plugins
- **Event emission**: Notifies frontend of plugin changes

### WSRouter - WebSocket Communication

Located at: `backend/decky_loader/wsrouter.py`

The `WSRouter` handles bidirectional communication:

```python
class WSRouter:
    def __init__(self, loop, web_app):
        self.methods: dict[str, Callable] = {}  # Route handlers
        self.listeners: set[WebSocket] = set()  # Connected clients

        web_app.add_routes([get("/ws", self.handle_websocket)])

    def add_route(self, route: str, handler: Callable):
        """Register a callable route"""
        self.methods[route] = handler

    async def handle_message(self, message):
        """Process incoming message from frontend"""
        if message["type"] == MessageType.CALL:
            route = message["route"]
            handler = self.methods.get(route)

            if handler:
                result = await handler(*message["args"])
                await self.send_response(message["id"], result)
            else:
                await self.send_error(message["id"], "Route not found")

    async def emit(self, event: str, data):
        """Send event to all connected clients"""
        for ws in self.listeners:
            await ws.send_json({
                "type": MessageType.EVENT,
                "event": event,
                "args": data
            })
```

**Registered Routes:**

Routes are registered in various modules:

```python
# From loader.py
ws.add_route("loader/get_plugins", self.get_plugins)
ws.add_route("loader/call_plugin_method", self.call_plugin_method)
ws.add_route("loader/reload_plugin", self.reload_plugin)

# From utilities.py
ws.add_route("utilities/install_plugin", self.install_plugin)
ws.add_route("utilities/settings/get", self.get_setting)
ws.add_route("utilities/settings/set", self.set_setting)
ws.add_route("utilities/execute_in_tab", self.execute_in_tab)
# ... many more
```

## Plugin System

### Plugin Process Architecture

Each plugin with a `main.py` runs in a **separate subprocess**:

```
Backend Process (PluginManager)
    │
    ├─ PluginWrapper("PluginA")
    │   │
    │   ├─ Creates LocalSocket (Unix socket / named pipe)
    │   ├─ Spawns subprocess: Process(target=SandboxedPlugin.initialize)
    │   └─ Listens for messages on socket
    │
    └─ PluginWrapper("PluginB")
        │
        └─ (same as above)

Subprocess: SandboxedPlugin("PluginA")
    │
    ├─ Sets environment variables (DECKY_PLUGIN_DIR, etc.)
    ├─ Imports plugin's main.py
    ├─ Instantiates Plugin class
    ├─ Connects to socket
    └─ Listens for method calls, executes, responds
```

### PluginWrapper Class

Located at: `backend/decky_loader/plugin/plugin.py`

**Frontend-facing representation of a plugin:**

```python
class PluginWrapper:
    def __init__(self, file: str, plugin_directory: str, ...):
        # Load plugin.json
        json = load(open("plugin.json"))
        self.name = json["name"]
        self.author = json["author"]
        self.flags = json["flags"]  # ["native", "root"]
        self.api_version = json["api_version"]

        # Load package.json (if exists)
        if path.isfile("package.json"):
            package_json = load(open("package.json"))
            self.version = package_json["version"]

            # Determine load type
            if package_json.get("type") == "module":
                self.load_type = PluginLoadType.ESMODULE_V1
            else:
                self.load_type = PluginLoadType.LEGACY_EVAL_IIFE

        # Create sandboxed plugin
        self.sandboxed_plugin = SandboxedPlugin(...)
        self.proc: Process | None = None
        self._socket = LocalSocket()

    def start(self):
        """Start plugin subprocess"""
        if self.passive:  # No main.py
            return self

        self.proc = Process(
            target=self.sandboxed_plugin.initialize,
            args=[self._socket]
        )
        self.proc.start()
        self._listener_task = create_task(self._response_listener())
        return self

    async def execute_method(self, method_name: str, *args):
        """Call a method in the plugin subprocess"""
        request = MethodCallRequest()

        # Send via socket
        await self._socket.write_single_line(dumps({
            "type": SocketMessageType.CALL,
            "method": method_name,
            "args": args,
            "id": request.id
        }))

        # Wait for response
        return await request.wait_for_result()
```

### SandboxedPlugin Class

Located at: `backend/decky_loader/plugin/sandboxed_plugin.py`

**Runs in the plugin's subprocess:**

```python
class SandboxedPlugin:
    def initialize(self, socket: LocalSocket):
        """Entry point for plugin subprocess"""

        # Set environment variables
        environ["DECKY_PLUGIN_NAME"] = self.name
        environ["DECKY_PLUGIN_DIR"] = f"{plugin_path}/{directory}"
        environ["DECKY_PLUGIN_SETTINGS_DIR"] = f"{homebrew}/settings/{directory}"
        environ["DECKY_PLUGIN_RUNTIME_DIR"] = f"{homebrew}/data/{directory}"
        environ["DECKY_PLUGIN_LOG_DIR"] = f"{homebrew}/logs/{directory}"
        environ["DECKY_VERSION"] = loader_version

        # Import plugin
        spec = importlib.util.spec_from_file_location("main", self.file)
        module = importlib.util.module_from_spec(spec)
        spec.loader.exec_module(module)

        # Instantiate Plugin class
        self.plugin = module.Plugin()

        # Listen for method calls
        while True:
            message = await socket.read_single_line()
            data = loads(message)

            if data["type"] == SocketMessageType.CALL:
                method = getattr(self.plugin, data["method"])
                result = await method(*data["args"])

                await socket.write_single_line(dumps({
                    "type": SocketMessageType.RESPONSE,
                    "id": data["id"],
                    "success": True,
                    "res": result
                }))
```

### Plugin Load Types

**LEGACY_EVAL_IIFE (0)**:
```javascript
// Plugin bundle is wrapped in IIFE
(function(){
  // Plugin code
  return {
    default: PluginComponent
  };
})()
```

**ESMODULE_V1 (1)**:
```javascript
// Modern ES module
export default function PluginComponent() {
  // ...
}
```

Set in `package.json`:
```json
{
  "type": "module"  // Triggers ESMODULE_V1
}
```

## Communication Layer

### Frontend → Backend (Request-Reply)

```typescript
// Frontend
const result = await DeckyBackend.call("loader/get_plugins");

// WSRouter sends:
{
  type: MessageType.CALL,
  route: "loader/get_plugins",
  args: [],
  id: "uuid-1234"
}

// Backend processes and responds:
{
  type: MessageType.REPLY,
  id: "uuid-1234",
  result: [{name: "Plugin1", ...}, ...]
}
```

### Backend → Frontend (Events)

```python
# Backend
await self.ws.emit("loader/import_plugin", {
    "name": "NewPlugin",
    "version": "1.0.0"
})

# Frontend receives:
{
  type: MessageType.EVENT,
  event: "loader/import_plugin",
  args: {...}
}

# Triggers listeners:
DeckyBackend.addEventListener("loader/import_plugin", (data) => {
  console.log("Plugin loaded:", data.name);
});
```

### Frontend → Plugin Backend (Method Call)

```typescript
// Frontend (in plugin component)
const result = await DeckyBackend.call(
  "loader/call_plugin_method",
  "my-plugin",
  "my_method",
  arg1,
  arg2
);

// Routes through:
// 1. Frontend WSRouter → Backend WSRouter
// 2. Backend Loader.call_plugin_method()
// 3. PluginWrapper.execute_method()
// 4. Socket → SandboxedPlugin
// 5. Calls Plugin.my_method(arg1, arg2)
// 6. Returns result through same chain
```

## UI Injection Mechanism

### Chrome DevTools Protocol

Decky uses CDP to inject JavaScript into Steam's CEF browser:

```python
# backend/decky_loader/injector.py

async def get_gamepadui_tab() -> Tab:
    """Find Steam's GamepadUI tab via DevTools"""
    async with ClientSession() as session:
        # Connect to Steam's DevTools endpoint
        response = await session.get("http://localhost:8080/json")
        tabs = await response.json()

        # Find GamepadUI tab
        for tab_data in tabs:
            if "gamepadui" in tab_data["url"]:
                return Tab(tab_data["id"], tab_data["webSocketDebuggerUrl"])

class Tab:
    async def evaluate(self, script: str):
        """Execute JavaScript in tab's context"""
        await self.ws.send_json({
            "id": self.message_id,
            "method": "Runtime.evaluate",
            "params": {
                "expression": script,
                "returnByValue": True
            }
        })
```

### Injection Script

The injected script bootstraps Decky:

```javascript
try {
  if (window.deckyHasLoaded) {
    // Already loaded, restart context
    setTimeout(() => SteamClient.Browser.RestartJSContext(), 100);
  } else {
    window.deckyHasLoaded = true;
    (async () => {
      await import('http://localhost:1337/frontend/index.js?v=VERSION');
    })();
  }
} catch (e) {
  console.error('[Decky] Injection failed:', e);
}
```

## Data Flow

### Complete Plugin Method Call Flow

```
┌──────────────┐
│   React UI   │ User clicks button
└──────┬───────┘
       │ await callPluginMethod("my-plugin", "do_something", 42)
       ▼
┌──────────────────┐
│   WSRouter (FE)  │ Creates unique ID, sends WebSocket message
└──────┬───────────┘
       │ {type: CALL, route: "loader/call_plugin_method", args: [...]}
       ▼
┌──────────────────┐
│   WSRouter (BE)  │ Routes to handler
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│      Loader      │ loader.call_plugin_method("my-plugin", ...)
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  PluginWrapper   │ wrapper.execute_method("do_something", 42)
└──────┬───────────┘
       │ {type: CALL, method: "do_something", args: [42], id: "..."}
       ▼
┌─────────────────────┐
│  LocalSocket (IPC)  │ Unix socket / named pipe
└──────┬──────────────┘
       ▼
┌───────────────────────┐
│  SandboxedPlugin      │ Receives message
│  (subprocess)         │
└──────┬────────────────┘
       │ method = getattr(plugin, "do_something")
       │ result = await method(42)
       ▼
┌───────────────────────┐
│   Plugin.do_something │ User's Python code
└──────┬────────────────┘
       │ return "success"
       ▼
┌───────────────────────┐
│  SandboxedPlugin      │ Sends response via socket
└──────┬────────────────┘
       │ {type: RESPONSE, id: "...", success: True, res: "success"}
       ▼
┌──────────────────┐
│  PluginWrapper   │ Resolves promise
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│   WSRouter (BE)  │ Sends WebSocket reply
└──────┬───────────┘
       │ {type: REPLY, id: "...", result: "success"}
       ▼
┌──────────────────┐
│   WSRouter (FE)  │ Resolves frontend promise
└──────┬───────────┘
       │
       ▼
┌──────────────┐
│   React UI   │ result = "success"
└──────────────┘
```

## Security Model

### CSRF Protection

All non-static HTTP requests require a CSRF token:

```python
# Middleware checks for X-DECKY-CSRF-TOKEN header
@middleware
async def csrf_middleware(request: Request, handler):
    if request.path.startswith('/static'):
        return await handler(request)

    token = request.headers.get('X-DECKY-CSRF-TOKEN')
    if token != get_csrf_token():
        return Response(status=403)

    return await handler(request)
```

Token is fetched on startup:
```typescript
const token = await fetch("http://127.0.0.1:1337/auth/token").then(r => r.text());
```

### CORS Restrictions

Only `https://steamloopback.host` can access the backend:

```python
cors = aiohttp_cors.setup(web_app, defaults={
    "https://steamloopback.host": aiohttp_cors.ResourceOptions(
        expose_headers="*",
        allow_headers="*",
        allow_credentials=True
    )
})
```

### Plugin Isolation

- Each plugin runs in a separate process
- Plugins cannot access each other's memory
- Plugin crashes don't affect Decky or other plugins
- Plugins can be granted elevated permissions via flags:
  - `"root"`: Run with root privileges
  - `"native"`: Allow native code execution

### Network Security

- Backend only listens on `127.0.0.1` (localhost)
- No external network access by default
- Remote debugging requires explicit opt-in

## Summary

Decky Loader's architecture prioritizes:

1. **Modularity**: Clear separation between frontend, backend, and plugins
2. **Reliability**: Process isolation prevents cascading failures
3. **Extensibility**: Plugin system allows infinite customization
4. **Performance**: Async I/O throughout, lazy loading, code splitting
5. **Security**: CSRF protection, CORS restrictions, localhost-only binding

The system is designed to be **developer-friendly** while maintaining **stability** for end users.
