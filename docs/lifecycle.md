# Plugin Lifecycle

This document explains the complete lifecycle of a Decky plugin, from discovery to uninstallation.

## Table of Contents

1. [Lifecycle Overview](#lifecycle-overview)
2. [Plugin Discovery](#plugin-discovery)
3. [Plugin Loading](#plugin-loading)
4. [Plugin Execution](#plugin-execution)
5. [Plugin Reloading](#plugin-reloading)
6. [Plugin Unloading](#plugin-unloading)
7. [Plugin Updates](#plugin-updates)
8. [Plugin Uninstallation](#plugin-uninstallation)
9. [Error Handling](#error-handling)

## Lifecycle Overview

```mermaid
graph TD
    A[Plugin Directory Created] --> B[Discovery]
    B --> C{Has plugin.json?}
    C -->|No| Z[Ignored]
    C -->|Yes| D[Load Metadata]
    D --> E{Has main.py?}
    E -->|Yes| F[Start Subprocess]
    E -->|No| G[Passive Plugin]
    F --> H[Call _main]
    H --> I[Plugin Running]
    G --> I
    I --> J{File Changed?}
    J -->|Yes| K[Reload]
    J -->|No| I
    K --> L[Call _unload]
    L --> B
    I --> M{Uninstall?}
    M -->|Yes| N[Call _uninstall]
    N --> O[Stop Process]
    O --> P[Delete Files]
    I --> Q{Decky Shutdown?}
    Q -->|Yes| R[Call _unload]
    R --> S[Stop Process]
```

## Plugin Discovery

### Initial Scan

On startup, Decky scans the plugins directory:

**Location:** `~/homebrew/plugins/`

**Discovery process:**

1. **Enumerate directories** in `~/homebrew/plugins/`
2. **Check for `plugin.json`** in each directory
3. **Parse metadata** from `plugin.json`
4. **Check for `main.py`** (determines if passive or active)
5. **Add to plugin list**

**Example directory structure:**

```
~/homebrew/plugins/
├── plugin-a/
│   ├── plugin.json         ← Required
│   ├── main.py             ← Optional (backend)
│   └── dist/
│       └── index.js        ← Optional (frontend)
├── plugin-b/
│   ├── plugin.json         ← Required
│   └── dist/
│       └── index.js        ← Frontend-only plugin
└── plugin-c/
    └── README.md           ← Ignored (no plugin.json)
```

### File Watcher

After initial scan, Decky watches for changes:

**Watched events:**
- `CREATE`: New plugin directory or `plugin.json`
- `MODIFY`: Changes to `plugin.json`, `main.py`, or `dist/index.js`
- `DELETE`: Plugin directory removed

**Hot reload trigger:**

When `main.py` or `dist/index.js` changes, Decky automatically reloads the plugin.

## Plugin Loading

### Loading Sequence

```
1. Create PluginWrapper instance
   ├─ Parse plugin.json
   ├─ Parse package.json (if exists)
   ├─ Determine load type (LEGACY_EVAL_IIFE or ESMODULE_V1)
   └─ Check for main.py

2. Create plugin directories
   ├─ ~/homebrew/settings/{plugin-name}/
   ├─ ~/homebrew/data/{plugin-name}/
   └─ ~/homebrew/logs/{plugin-name}/

3. Start subprocess (if main.py exists)
   ├─ Create LocalSocket (IPC)
   ├─ Fork process
   ├─ Set environment variables
   └─ Import plugin's main.py

4. Call _main() lifecycle method (if defined)
   └─ Initialize plugin resources

5. Notify frontend
   ├─ Emit "loader/import_plugin" event
   └─ Frontend renders plugin UI
```

### Backend Subprocess Initialization

**In SandboxedPlugin (subprocess):**

```python
# 1. Set environment variables
os.environ["DECKY_PLUGIN_NAME"] = "my-plugin"
os.environ["DECKY_PLUGIN_DIR"] = "/home/deck/homebrew/plugins/my-plugin"
os.environ["DECKY_PLUGIN_SETTINGS_DIR"] = "/home/deck/homebrew/settings/my-plugin"
os.environ["DECKY_PLUGIN_RUNTIME_DIR"] = "/home/deck/homebrew/data/my-plugin"
os.environ["DECKY_PLUGIN_LOG_DIR"] = "/home/deck/homebrew/logs/my-plugin"

# 2. Import plugin
import importlib.util
spec = importlib.util.spec_from_file_location("main", "/path/to/main.py")
module = importlib.util.module_from_spec(spec)
spec.loader.exec_module(module)

# 3. Instantiate Plugin class
plugin = module.Plugin()

# 4. Call _main() if defined
if hasattr(plugin, '_main'):
    await plugin._main()

# 5. Start listening for method calls
while True:
    message = await socket.read()
    method = getattr(plugin, message['method'])
    result = await method(*message['args'])
    await socket.send(result)
```

### Frontend Loading

**In PluginLoader (frontend):**

```typescript
// 1. Receive "loader/import_plugin" event from backend
DeckyBackend.addEventListener('loader/import_plugin', async (pluginData) => {

  // 2. Fetch plugin frontend bundle
  const response = await fetch(
    `http://127.0.0.1:1337/plugins/${pluginData.name}/frontend_bundle`
  );

  // 3. Execute plugin code
  let pluginModule;
  if (pluginData.loadType === PluginLoadType.ESMODULE_V1) {
    // Modern ES module
    pluginModule = await import(response.url);
  } else {
    // Legacy IIFE
    const code = await response.text();
    pluginModule = eval(code);
  }

  // 4. Extract plugin component
  const PluginComponent = pluginModule.default;

  // 5. Create plugin object
  const plugin: Plugin = {
    name: pluginData.name,
    version: pluginData.version,
    icon: PluginComponent.icon || <FaPlug />,
    content: <PluginComponent />,
    onDismount: PluginComponent.onDismount,
    alwaysRender: PluginComponent.alwaysRender || false,
  };

  // 6. Add to plugin list
  this.plugins.push(plugin);

  // 7. Update UI
  this.deckyState.setPlugins([...this.plugins]);
});
```

## Plugin Execution

### Frontend Rendering

Plugin components render when:

1. **Quick Access opened** (if `alwaysRender: false`)
2. **User switches to plugin tab**
3. **Plugin updates state** (React re-render)

**Component lifecycle:**

```tsx
const MyPlugin: VFC = () => {
  // 1. Component mounts
  useEffect(() => {
    console.log('Plugin mounted');

    // Initialize
    fetchData();

    // 2. Component unmounts
    return () => {
      console.log('Plugin unmounted');
      cleanup();
    };
  }, []);

  // 3. Render
  return <div>Content</div>;
};

// 4. Called when plugin is unloaded/reloaded
MyPlugin.onDismount = () => {
  console.log('Plugin dismounting');
};
```

### Backend Method Calls

**Flow:**

```
Frontend calls method
    ↓
DeckyBackend.call("loader/call_plugin_method", "my-plugin", "method_name", args)
    ↓
WSRouter routes to Loader.call_plugin_method
    ↓
Loader finds PluginWrapper for "my-plugin"
    ↓
PluginWrapper.execute_method("method_name", args)
    ↓
Send message via LocalSocket to subprocess
    ↓
SandboxedPlugin receives message
    ↓
plugin.method_name(*args) executed
    ↓
Result sent back via socket
    ↓
PluginWrapper receives result
    ↓
Result returned to frontend via WebSocket
```

## Plugin Reloading

### Automatic Reload (Hot Reload)

When enabled, Decky watches for file changes:

**Triggers:**
- `main.py` modified
- `dist/index.js` modified

**Reload process:**

```
1. File change detected
    ↓
2. Call plugin._unload() (if defined)
    ↓
3. Stop subprocess (SIGTERM)
    ↓
4. Wait for process to exit (up to 5 seconds)
    ↓
5. If still alive, send SIGKILL
    ↓
6. Reload plugin (same as loading)
    ↓
7. Notify frontend to reload UI
```

### Manual Reload

**Via Decky UI:**

1. Open Quick Access
2. Navigate to Decky settings
3. Find plugin in list
4. Click "Reload" button

**Via backend:**

```python
await loader.reload_plugin(file_path, plugin_name)
```

## Plugin Unloading

### Unload Sequence

```
1. Call plugin._unload() (if defined)
   └─ Plugin cleanup code executes

2. Send SIGTERM to subprocess
   └─ Process should gracefully shut down

3. Wait up to 5 seconds for exit
   └─ Process.join(timeout=5)

4. If still alive, send SIGKILL
   └─ Force termination

5. Close socket connection
   └─ LocalSocket.close()

6. Cancel listener task
   └─ _listener_task.cancel()

7. Notify frontend
   └─ Emit "loader/unload_plugin" event

8. Frontend removes plugin UI
   └─ Call plugin.onDismount()
   └─ Remove from plugin list
```

### Example _unload Implementation

```python
class Plugin:
    def __init__(self):
        self.background_tasks = []
        self.connections = []

    async def _main(self):
        # Start resources
        self.background_tasks.append(
            asyncio.create_task(self.monitor())
        )
        self.connections.append(
            await self.connect_database()
        )

    async def _unload(self):
        """Cleanup when plugin unloads"""
        decky.logger.info("Unloading plugin")

        # 1. Cancel background tasks
        for task in self.background_tasks:
            task.cancel()

        # Wait for cancellation
        await asyncio.gather(*self.background_tasks, return_exceptions=True)

        # 2. Close connections
        for conn in self.connections:
            await conn.close()

        # 3. Save state
        await self.save_state()

        decky.logger.info("Plugin unloaded successfully")
```

## Plugin Updates

### Update Detection

Decky checks for updates:

1. **On startup**: Check after 30 seconds
2. **Periodically**: Check every X hours (configurable)
3. **Manual**: User clicks "Check for Updates"

**Update check:**

```python
# In PluginBrowser
async def check_updates(self):
    for plugin_name, plugin in self.plugins.items():
        # Fetch latest version from plugin database
        latest = await self.fetch_latest_version(plugin_name)

        # Compare versions
        if latest > plugin.version:
            # Update available
            self.updates[plugin_name] = {
                "current": plugin.version,
                "latest": latest,
            }
```

### Update Process

```
1. User clicks "Update"
    ↓
2. Call plugin._unload()
    ↓
3. Stop subprocess
    ↓
4. Download new version
    ↓
5. Extract to plugin directory
    ↓
6. Call plugin._migration() (if defined)
    ↓
7. Reload plugin
    ↓
8. Notify user of success
```

### Migration Hook

```python
class Plugin:
    async def _migration(self):
        """Called after update to new version"""
        decky.logger.info("Running migration")

        # Check current data version
        current_version = await self.get_data_version()

        if current_version < "2.0.0":
            # Migrate from v1 to v2
            await self.migrate_v1_to_v2()

        # Update stored version
        await self.set_data_version("2.0.0")
```

## Plugin Uninstallation

### Uninstall Sequence

```
1. User confirms uninstallation
    ↓
2. Call plugin._uninstall() (if defined)
    ↓
3. Call plugin._unload()
    ↓
4. Stop subprocess
    ↓
5. Delete plugin directory
    ↓
6. Optional: Delete settings/data directories
    ↓
7. Notify frontend
    ↓
8. Remove plugin from UI
```

### Example _uninstall Implementation

```python
import os
import shutil
import decky

class Plugin:
    async def _uninstall(self):
        """Cleanup before uninstallation"""
        decky.logger.info("Uninstalling plugin")

        # 1. Remove settings
        settings_dir = decky.DECKY_PLUGIN_SETTINGS_DIR
        if os.path.exists(settings_dir):
            shutil.rmtree(settings_dir)

        # 2. Remove runtime data
        data_dir = decky.DECKY_PLUGIN_RUNTIME_DIR
        if os.path.exists(data_dir):
            shutil.rmtree(data_dir)

        # 3. Remove logs
        log_dir = decky.DECKY_PLUGIN_LOG_DIR
        if os.path.exists(log_dir):
            shutil.rmtree(log_dir)

        # 4. Cleanup any external resources
        await self.cleanup_external_resources()

        decky.logger.info("Plugin uninstalled successfully")
```

## Error Handling

### Plugin Crashes

**If subprocess crashes:**

```
1. PluginWrapper._response_listener catches exception
    ↓
2. Log error
    ↓
3. Attempt to restart subprocess (optional)
    ↓
4. If restart fails, mark plugin as crashed
    ↓
5. Notify frontend (plugin shows error state)
```

### Frontend Errors

**If plugin component throws error:**

```
1. React Error Boundary catches error
    ↓
2. Log error to console
    ↓
3. Show error UI in plugin tab
    ↓
4. Plugin remains loaded (can be reloaded)
```

### Recovery

**Plugin recovery options:**

1. **Reload plugin**: Restart without losing data
2. **Reinstall plugin**: Fresh install, may lose data
3. **Remove plugin**: Delete completely

## Lifecycle State Diagram

```
┌─────────────┐
│   INITIAL   │
└──────┬──────┘
       ↓
┌─────────────┐
│  DISCOVERED │
└──────┬──────┘
       ↓
┌─────────────┐
│   LOADING   │
└──────┬──────┘
       ↓
┌─────────────┐      Reload       ┌─────────────┐
│   RUNNING   ├──────────────────→│  UNLOADING  │
└──────┬──────┘                   └──────┬──────┘
       │                                 │
       │                                 ↓
       │                          ┌─────────────┐
       │                          │   STOPPED   │
       │                          └──────┬──────┘
       │                                 │
       │   Update                        ↓
       ├─────────────────────────────→┌─────────────┐
       │                               │  UPDATING   │
       │                               └──────┬──────┘
       │                                      │
       │                                      ↓
       │                               ┌─────────────┐
       └───────────────────────────────┤  MIGRATING  │
                                       └──────┬──────┘
                                              │
                                              ↓
                                       ┌─────────────┐
                                       │   LOADING   │
                                       └─────────────┘

Uninstall
    ↓
┌─────────────┐
│ UNINSTALLING│
└──────┬──────┘
       ↓
┌─────────────┐
│   DELETED   │
└─────────────┘
```

## Summary

The plugin lifecycle is managed automatically by Decky, with hooks at key points:

- **`_main()`**: Initialize when plugin starts
- **`_unload()`**: Cleanup when plugin stops
- **`_migration()`**: Update data after version change
- **`_uninstall()`**: Final cleanup before removal
- **`onDismount()`**: (Frontend) Cleanup when UI unmounts

Understanding this lifecycle helps you build robust plugins that handle all states gracefully.
