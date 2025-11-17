# Plugin Development Guide

This guide walks you through creating Decky plugins from scratch, explaining the structure, APIs, and development workflow.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Plugin Structure](#plugin-structure)
3. [Getting Started](#getting-started)
4. [Plugin Configuration](#plugin-configuration)
5. [Frontend Development](#frontend-development)
6. [Backend Development](#backend-development)
7. [Plugin APIs](#plugin-apis)
8. [Testing and Debugging](#testing-and-debugging)
9. [Best Practices](#best-practices)

## Prerequisites

### Development Environment

- **Operating System**: Linux, macOS, or Windows (with WSL recommended)
- **Node.js**: 20.x or later
- **pnpm**: Package manager (preferred) or npm
- **Python**: 3.10 or later (if using backend)
- **TypeScript**: Knowledge of TypeScript and React
- **Steam Deck**: For testing (or Steam client in Big Picture Mode)

### Recommended Tools

- **VS Code** with extensions:
  - TypeScript and JavaScript Language Features
  - ESLint
  - Python (if using backend)
- **Git** for version control
- **rsync** or **scp** for deploying to Steam Deck

## Plugin Structure

A minimal plugin has this structure:

```
my-plugin/
├── plugin.json              # REQUIRED: Plugin metadata
├── package.json             # REQUIRED for frontend: npm package info
├── main.py                  # OPTIONAL: Python backend
├── src/
│   └── index.tsx           # Frontend entry point
├── dist/
│   └── index.js            # Built frontend (generated)
├── README.md               # Documentation
└── .gitignore
```

At runtime, Decky creates additional directories:

```
~/homebrew/
├── plugins/
│   └── my-plugin/          # Your plugin
│       ├── plugin.json
│       ├── main.py
│       └── dist/index.js
├── settings/
│   └── my-plugin/          # Plugin settings (DECKY_PLUGIN_SETTINGS_DIR)
├── data/
│   └── my-plugin/          # Runtime data (DECKY_PLUGIN_RUNTIME_DIR)
└── logs/
    └── my-plugin/          # Logs (DECKY_PLUGIN_LOG_DIR)
```

## Getting Started

### Method 1: Using the Plugin Template

The easiest way to start is with the official template:

```bash
# Clone the template
git clone https://github.com/SteamDeckHomebrew/decky-plugin-template.git my-plugin
cd my-plugin

# Install dependencies
pnpm install

# Start development
pnpm run build
# or
pnpm run watch  # Rebuilds on file changes
```

### Method 2: From Scratch

1. **Create project directory:**

```bash
mkdir my-plugin && cd my-plugin
```

2. **Create `package.json`:**

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "build": "rollup -c",
    "watch": "rollup -c -w"
  },
  "devDependencies": {
    "@rollup/plugin-commonjs": "^25.0.0",
    "@rollup/plugin-node-resolve": "^15.0.0",
    "@rollup/plugin-replace": "^5.0.0",
    "@rollup/plugin-typescript": "^11.0.0",
    "rollup": "^4.0.0",
    "rollup-plugin-import-assets": "^1.1.1",
    "tslib": "^2.6.0",
    "typescript": "^5.0.0"
  },
  "dependencies": {
    "@decky/api": "^1.1.2",
    "@decky/ui": "^4.7.2",
    "react-icons": "^4.11.0"
  },
  "peerDependencies": {
    "react": "19.x"
  }
}
```

3. **Create `tsconfig.json`:**

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM"],
    "jsx": "react-jsx",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "moduleResolution": "node"
  },
  "include": ["src/**/*"]
}
```

4. **Create `rollup.config.js`:**

```javascript
import commonjs from '@rollup/plugin-commonjs';
import resolve from '@rollup/plugin-node-resolve';
import typescript from '@rollup/plugin-typescript';

export default {
  input: 'src/index.tsx',
  output: {
    file: 'dist/index.js',
    format: 'esm',
    exports: 'default',
  },
  external: ['react', 'react-dom'],
  plugins: [
    resolve(),
    commonjs(),
    typescript(),
  ],
};
```

## Plugin Configuration

### plugin.json

**Required file** that defines plugin metadata:

```json
{
  "name": "My Plugin",
  "author": "Your Name",
  "flags": [],
  "api_version": 1
}
```

**Field Reference:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Display name (shown in UI) |
| `author` | string | Yes | Plugin author |
| `flags` | array | Yes | Permission flags (see below) |
| `api_version` | number | Yes | Decky API version (currently `1`) |

**Permission Flags:**

- `[]` - No special permissions (default)
- `["native"]` - Allow native code execution
- `["root"]` - Run with root privileges
- `["native", "root"]` - Both native code and root access

**Example:**

```json
{
  "name": "System Monitor",
  "author": "John Doe",
  "flags": ["root"],
  "api_version": 1
}
```

### package.json Configuration

The `package.json` determines how your plugin is loaded:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "type": "module",     // IMPORTANT: Use "module" for ESMODULE_V1
  "scripts": {
    "build": "rollup -c",
    "watch": "rollup -c -w"
  }
}
```

**Load Types:**

- `"type": "module"` → **ESMODULE_V1** (recommended)
- No `type` field or `"type": "commonjs"` → **LEGACY_EVAL_IIFE**

## Frontend Development

### Basic Plugin Component

Create `src/index.tsx`:

```tsx
import { VFC } from 'react';
import { PanelSection, PanelSectionRow } from '@decky/ui';

const PluginPanel: VFC = () => {
  return (
    <PanelSection title="My Plugin">
      <PanelSectionRow>
        Hello from my plugin!
      </PanelSectionRow>
    </PanelSection>
  );
};

export default PluginPanel;
```

### Using Decky UI Components

Decky provides Steam-styled UI components via `@decky/ui`:

```tsx
import {
  PanelSection,
  PanelSectionRow,
  ButtonItem,
  ToggleField,
  SliderField,
  DropdownOption,
  DropdownItem,
} from '@decky/ui';

const MyPlugin: VFC = () => {
  const [enabled, setEnabled] = useState(false);
  const [value, setValue] = useState(50);

  return (
    <PanelSection title="Settings">
      <PanelSectionRow>
        <ButtonItem
          layout="below"
          onClick={() => alert('Clicked!')}
        >
          Click Me
        </ButtonItem>
      </PanelSectionRow>

      <PanelSectionRow>
        <ToggleField
          label="Enable Feature"
          checked={enabled}
          onChange={(checked) => setEnabled(checked)}
        />
      </PanelSectionRow>

      <PanelSectionRow>
        <SliderField
          label="Intensity"
          value={value}
          min={0}
          max={100}
          step={10}
          onChange={(val) => setValue(val)}
        />
      </PanelSectionRow>

      <PanelSectionRow>
        <DropdownItem
          label="Mode"
          menuLabel="Select Mode"
          rgOptions={[
            { label: "Mode 1", data: 1 },
            { label: "Mode 2", data: 2 },
          ]}
          selectedOption={1}
          onChange={(option) => console.log(option.data)}
        />
      </PanelSectionRow>
    </PanelSection>
  );
};

export default MyPlugin;
```

See [UI Guide](ui_guide.md) for comprehensive component documentation.

### Plugin Lifecycle Hooks

Your component can implement lifecycle methods:

```tsx
import { VFC, useEffect } from 'react';

interface PluginComponent {
  onDismount?(): void;
  alwaysRender?: boolean;
}

const MyPlugin: VFC & PluginComponent = () => {
  useEffect(() => {
    console.log('Plugin mounted');

    return () => {
      console.log('Plugin unmounted');
    };
  }, []);

  return <div>Content</div>;
};

// Called when plugin is unloaded
MyPlugin.onDismount = () => {
  console.log('Plugin dismounting');
};

// Keep plugin rendered even when Quick Access is closed
MyPlugin.alwaysRender = false;  // default: false

export default MyPlugin;
```

### Calling Backend Methods

If your plugin has a `main.py`, call methods from the frontend:

```tsx
import { callable } from '@decky/api';

// Define typed callable
const getSystemInfo = callable<[], { cpu: string; mem: string }>(
  'my_plugin_method_name'
);

const MyPlugin: VFC = () => {
  const [info, setInfo] = useState(null);

  useEffect(() => {
    (async () => {
      const result = await getSystemInfo();
      setInfo(result);
    })();
  }, []);

  return (
    <div>
      <p>CPU: {info?.cpu}</p>
      <p>Memory: {info?.mem}</p>
    </div>
  );
};

export default MyPlugin;
```

**Note:** The method name must match the method in your Python `Plugin` class.

## Backend Development

### Creating main.py

Create `main.py` in your plugin root:

```python
import os
import decky

class Plugin:
    async def get_system_info(self):
        """Called from frontend via callable"""
        cpu = os.popen("cat /proc/cpuinfo | grep 'model name' | head -1").read()
        mem = os.popen("free -h | grep Mem | awk '{print $2}'").read()

        return {
            "cpu": cpu.strip(),
            "mem": mem.strip()
        }

    async def _main(self):
        """Called when plugin starts"""
        decky.logger.info("Plugin starting...")

    async def _unload(self):
        """Called when plugin unloads"""
        decky.logger.info("Plugin unloading...")
```

### Backend Lifecycle Methods

| Method | When Called | Purpose |
|--------|-------------|---------|
| `async def _main(self)` | Plugin startup | Initialize resources |
| `async def _unload(self)` | Plugin shutdown | Cleanup |
| `async def _migration(self)` | After update | Migrate settings/data |
| `async def _uninstall(self)` | Before uninstall | Final cleanup |

All methods are **optional** and **async**.

### Using the Decky Module

The `decky` module provides utilities for plugins:

```python
import decky

# Logging
decky.logger.info("Info message")
decky.logger.warning("Warning message")
decky.logger.error("Error message")
decky.logger.debug("Debug message")

# Environment variables
decky.DECKY_HOME                # /home/deck/homebrew
decky.DECKY_USER                # deck
decky.DECKY_VERSION             # 3.0.0
decky.DECKY_PLUGIN_NAME         # my-plugin
decky.DECKY_PLUGIN_DIR          # /home/deck/homebrew/plugins/my-plugin
decky.DECKY_PLUGIN_SETTINGS_DIR # /home/deck/homebrew/settings/my-plugin
decky.DECKY_PLUGIN_RUNTIME_DIR  # /home/deck/homebrew/data/my-plugin
decky.DECKY_PLUGIN_LOG_DIR      # /home/deck/homebrew/logs/my-plugin

# Emit events to frontend
await decky.emit("my_event", {"status": "success"})

# Run shell commands (use with caution)
result = await decky.run_command(["ls", "-la"])
```

### Emitting Events to Frontend

Send events from backend to frontend:

**Backend:**
```python
import decky

class Plugin:
    async def start_monitoring(self):
        while True:
            temp = self.read_temperature()
            await decky.emit("temperature_update", {"temp": temp})
            await asyncio.sleep(1)
```

**Frontend:**
```tsx
import { useEffect, useState } from 'react';
import { addEventListener } from '@decky/api';

const MyPlugin: VFC = () => {
  const [temp, setTemp] = useState(0);

  useEffect(() => {
    const unregister = addEventListener<{ temp: number }>(
      'temperature_update',
      (data) => setTemp(data.temp)
    );

    return () => unregister();
  }, []);

  return <div>Temperature: {temp}°C</div>;
};

export default MyPlugin;
```

### Persistent Settings

Use the settings API to store data:

**Frontend:**
```tsx
import { useSetting } from '@decky/api';

const MyPlugin: VFC = () => {
  const [enabled, setEnabled] = useSetting<boolean>('feature_enabled', false);

  return (
    <ToggleField
      label="Enable Feature"
      checked={enabled}
      onChange={setEnabled}
    />
  );
};
```

Settings are stored in: `~/homebrew/settings/my-plugin/settings.json`

**Backend:**
```python
# No built-in settings API in backend; use file I/O:
import os
import json
import decky

class Plugin:
    def get_settings_path(self):
        return os.path.join(decky.DECKY_PLUGIN_SETTINGS_DIR, "settings.json")

    async def load_setting(self, key, default=None):
        path = self.get_settings_path()
        if os.path.exists(path):
            with open(path) as f:
                data = json.load(f)
                return data.get(key, default)
        return default

    async def save_setting(self, key, value):
        path = self.get_settings_path()
        data = {}
        if os.path.exists(path):
            with open(path) as f:
                data = json.load(f)

        data[key] = value

        with open(path, 'w') as f:
            json.dump(data, f)
```

## Plugin APIs

### Frontend APIs (`@decky/api`)

```typescript
import {
  callable,            // Create typed backend method caller
  addEventListener,    // Listen to backend events
  removeEventListener, // Remove listener
  useSetting,         // React hook for persistent settings
  ToastNotification,  // Show toast notifications
} from '@decky/api';

// Example: callable
const myMethod = callable<[arg: string], number>('backend_method_name');
const result = await myMethod("test");

// Example: events
const unregister = addEventListener<{ data: string }>('my_event', (payload) => {
  console.log(payload.data);
});

// Example: settings hook
const [value, setValue] = useSetting<string>('my_key', 'default');
```

### Backend APIs (DeckyBackend)

Available to plugins through method calls:

```typescript
// Call from frontend (not in plugin code):
import { DeckyBackend } from '@decky/api';

// Install plugin
await DeckyBackend.call('utilities/install_plugin', url, name, version);

// Execute code in Steam tab
await DeckyBackend.call('utilities/execute_in_tab', 'console.log("Hi")');

// Inject CSS
await DeckyBackend.call('utilities/inject_css_into_tab', '.my-class { color: red; }');

// Get user info
const userInfo = await DeckyBackend.call('utilities/get_user_info');
```

See [Backend Integration](backend_integration.md) for complete API reference.

## Testing and Debugging

### Local Development

1. **Build your plugin:**
   ```bash
   pnpm run build
   ```

2. **Copy to Steam Deck:**
   ```bash
   rsync -av --exclude node_modules . deck@steamdeck:~/homebrew/plugins/my-plugin/
   ```

3. **Reload plugin:**
   - Open Quick Access menu
   - Navigate to Decky settings
   - Find your plugin and click "Reload"

### Hot Reload (Development Mode)

Decky supports hot reload for rapid development:

1. **Enable live reload** in Decky settings (Developer section)

2. **Watch mode** on your dev machine:
   ```bash
   pnpm run watch
   ```

3. **Sync changes** automatically:
   ```bash
   while inotifywait -r -e modify,create,delete src/; do
     rsync -av dist/ deck@steamdeck:~/homebrew/plugins/my-plugin/dist/
   done
   ```

Decky will automatically reload your plugin when `dist/index.js` changes.

### Debugging Frontend

**Browser DevTools:**

1. Enable CEF remote debugging in Decky settings
2. Open Chrome/Edge and navigate to `chrome://inspect`
3. Click "Configure" and add `localhost:8080`
4. Find "GamepadUI" in the list and click "inspect"

**Console logging:**
```tsx
console.log('[MyPlugin] Debug info:', data);
```

### Debugging Backend

**Python logging:**
```python
import decky

decky.logger.info("Info message")
decky.logger.error("Error occurred", exc_info=True)
```

**View logs:**
```bash
# On Steam Deck
tail -f ~/homebrew/logs/my-plugin/plugin.log
```

## Best Practices

### Code Organization

```
my-plugin/
├── src/
│   ├── index.tsx           # Entry point
│   ├── components/
│   │   ├── Settings.tsx
│   │   └── Status.tsx
│   ├── hooks/
│   │   └── useMyData.ts
│   └── utils/
│       └── helpers.ts
├── main.py
└── plugin.json
```

### Performance Tips

1. **Lazy load components:**
   ```tsx
   import { lazy, Suspense } from 'react';

   const Settings = lazy(() => import('./components/Settings'));

   const MyPlugin = () => (
     <Suspense fallback={<div>Loading...</div>}>
       <Settings />
     </Suspense>
   );
   ```

2. **Memoize expensive computations:**
   ```tsx
   import { useMemo } from 'react';

   const data = useMemo(() => expensiveOperation(), [deps]);
   ```

3. **Debounce frequent updates:**
   ```tsx
   import { useEffect, useState } from 'react';

   const [value, setValue] = useState('');
   const [debouncedValue, setDebouncedValue] = useState('');

   useEffect(() => {
     const timer = setTimeout(() => setDebouncedValue(value), 500);
     return () => clearTimeout(timer);
   }, [value]);
   ```

### Error Handling

**Frontend:**
```tsx
const MyPlugin: VFC = () => {
  const [error, setError] = useState<string | null>(null);

  const handleAction = async () => {
    try {
      await someAsyncAction();
    } catch (e) {
      setError(e instanceof Error ? e.message : 'Unknown error');
      console.error('[MyPlugin] Error:', e);
    }
  };

  return (
    <div>
      {error && <div style={{ color: 'red' }}>{error}</div>}
      <ButtonItem onClick={handleAction}>Do Something</ButtonItem>
    </div>
  );
};
```

**Backend:**
```python
import decky

class Plugin:
    async def risky_operation(self):
        try:
            result = await some_async_operation()
            return {"success": True, "data": result}
        except Exception as e:
            decky.logger.error(f"Operation failed: {e}", exc_info=True)
            return {"success": False, "error": str(e)}
```

### Security Considerations

1. **Validate user input:**
   ```python
   async def set_config(self, key: str, value: str):
       # Validate key
       if not key.isalnum():
           raise ValueError("Invalid key")

       # Sanitize value
       safe_value = value.strip()[:100]  # Limit length

       # Save
       await self.save_setting(key, safe_value)
   ```

2. **Avoid shell injection:**
   ```python
   # BAD
   os.system(f"echo {user_input}")

   # GOOD
   subprocess.run(["echo", user_input], check=True)
   ```

3. **Use least privilege:**
   - Don't request `"root"` flag unless absolutely necessary
   - Run operations with minimal permissions

### Version Management

**Semantic Versioning:**

Update `package.json` version following semver:

```json
{
  "version": "1.2.3"
  //         │ │ │
  //         │ │ └─ Patch: Bug fixes
  //         │ └─── Minor: New features (backward compatible)
  //         └───── Major: Breaking changes
}
```

**Changelog:**

Maintain a `CHANGELOG.md`:

```markdown
# Changelog

## [1.2.0] - 2024-01-15
### Added
- New feature X

### Fixed
- Bug in Y

## [1.1.0] - 2024-01-01
### Added
- Initial release
```

## Next Steps

- **[UI Guide](ui_guide.md)**: Learn about Decky's UI components
- **[Backend Integration](backend_integration.md)**: Deep dive into Python backend development
- **[Example Plugins](example_plugins.md)**: See complete plugin examples
- **[Build & Distribution](build_and_distribution.md)**: Package and publish your plugin
