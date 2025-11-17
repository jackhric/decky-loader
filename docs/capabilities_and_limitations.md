# Capabilities and Limitations

This document clearly outlines what Decky plugins can and cannot do, helping you understand the boundaries of the platform.

## Table of Contents

1. [What Plugins CAN Do](#what-plugins-can-do)
2. [What Plugins CANNOT Do](#what-plugins-cannot-do)
3. [Security Boundaries](#security-boundaries)
4. [Performance Considerations](#performance-considerations)
5. [Platform Differences](#platform-differences)

## What Plugins CAN Do

### UI Capabilities

✅ **Extend Quick Access Menu**
- Add custom tabs to Quick Access
- Display Steam-styled UI components
- Show real-time data and controls

✅ **Create Full-Page Interfaces**
- Register custom routes (e.g., `/decky/my-plugin/settings`)
- Navigate between pages
- Deep link to specific plugin pages

✅ **Use Steam's UI Components**
- Buttons, toggles, sliders, dropdowns
- Panels and sections
- Modals and dialogs

✅ **Inject Custom CSS**
- Modify Steam's UI appearance
- Add custom styling to your components
- Override Steam's default styles (with care)

✅ **Display Notifications**
- Show toast notifications
- Display badges on Quick Access tabs
- Alert users to events

✅ **React to User Input**
- Handle button clicks
- Process form inputs
- Respond to gamepad navigation

### Backend Capabilities

✅ **Execute Shell Commands**
```python
# Run system commands safely
result = subprocess.run(["ls", "-la"], capture_output=True)
```

✅ **Access File System**
```python
# Read/write files in plugin directories
with open(f"{decky.DECKY_PLUGIN_SETTINGS_DIR}/config.json") as f:
    config = json.load(f)
```

✅ **Make HTTP Requests**
```python
# Bypass CORS restrictions
async with aiohttp.ClientSession() as session:
    async with session.get("https://api.example.com/data") as response:
        data = await response.json()
```

✅ **Run Background Tasks**
```python
# Continuous monitoring, periodic updates, etc.
async def monitor_system(self):
    while True:
        await asyncio.sleep(5)
        await decky.emit("update", await self.get_data())
```

✅ **Store Persistent Data**
```python
# Settings, cache, user data
await self.save_to_settings_dir("data.json", data)
```

✅ **Emit Real-Time Events**
```python
# Push updates to frontend
await decky.emit("sensor_update", {"temp": temperature})
```

✅ **Interact with System Services**
```python
# Control systemd services (with root flag)
subprocess.run(["systemctl", "restart", "service-name"])
```

✅ **Create Network Servers**
```python
# Listen on localhost for external tools
server = await asyncio.start_server(handler, '127.0.0.1', 8888)
```

### Data and State

✅ **Persistent Settings**
- Store user preferences
- Sync settings across frontend/backend
- Automatic JSON serialization

✅ **Runtime Data Storage**
- Cache API responses
- Store temporary files
- Manage plugin state

✅ **Logging**
- Automatic log file creation
- Multiple log levels
- Viewable from Decky UI

### Integration

✅ **Call Other Plugins**
```typescript
// Plugins can communicate via events
DeckyBackend.addEventListener('other_plugin_event', handler);
```

✅ **Access Steam Client Info**
```python
# Via environment variables or by executing Steam commands
user = decky.DECKY_USER
home = decky.HOME
```

✅ **Execute JavaScript in Steam Context**
```python
# Via utilities API
await DeckyBackend.call('utilities/execute_in_tab', 'console.log("Hi")')
```

## What Plugins CANNOT Do

### Hard Limitations

❌ **Modify Steam Client Directly**
- Cannot patch Steam binaries
- Cannot modify Steam's game files
- Cannot hook into Steam's internal APIs directly

Reason: Security and stability. Decky operates via UI injection only.

**Workaround:** Use CSS injection and JavaScript execution for UI modifications.

❌ **Access Steam's Internal State Directly**
- Cannot read Steam's memory
- Cannot intercept Steam's network traffic
- Cannot access private Steam APIs

Reason: Process isolation, no direct memory access.

**Workaround:** Use SteamClient APIs exposed to the browser context.

❌ **Run with Full System Privileges (by default)**
- Standard plugins run as the user (deck)
- No root access unless explicitly flagged

Reason: Security. Plugins must request root via `"flags": ["root"]`.

**Workaround:** Request root flag if absolutely necessary.

❌ **Persist Across Steam Restarts (without services)**
- Plugins unload when Steam/Decky stops
- No automatic startup

Reason: Plugins are loaded by Decky, which runs within Steam.

**Workaround:** Create systemd service or use Steam's startup hooks.

❌ **Modify Game Files or Saves**
- Cannot directly patch games
- Cannot modify save files (unless they're accessible)

Reason: Permission boundaries, varies by game.

**Workaround:** Access files if they're in user directories with proper permissions.

### Security Limitations

❌ **Bypass CORS from Frontend**
- Frontend cannot make arbitrary HTTP requests
- Bound by browser's same-origin policy

Reason: Browser security model.

**Workaround:** Make requests from backend instead.

❌ **Access External Network (from frontend)**
- Frontend can only communicate with Decky backend
- No external WebSocket/HTTP from UI code

Reason: Steam's security policies.

**Workaround:** Proxy requests through backend.

❌ **Execute Arbitrary Native Code (without flag)**
- Cannot load .so/.dll libraries
- Cannot run compiled executables

Reason: Security.

**Workaround:** Request `"flags": ["native"]` if needed.

### UI Limitations

❌ **Render Outside Steam's UI**
- Cannot create system tray icons
- Cannot create desktop windows
- Cannot display notifications outside Steam

Reason: Renders inside Steam's Chromium browser only.

**Workaround:** Use Steam's notification system or create external processes.

❌ **Access Hardware Directly**
- Cannot access GPU/input devices directly
- Cannot control backlight, buttons, etc. without system calls

Reason: Must go through OS/drivers.

**Workaround:** Use system commands or libraries.

❌ **Override Steam's Keyboard Shortcuts**
- Cannot intercept Steam's built-in shortcuts
- Cannot prevent Steam from handling inputs

Reason: Steam handles input before plugins.

**Workaround:** Request users to change Steam settings.

### Performance Limitations

❌ **CPU-Intensive Operations (on main thread)**
- Frontend blocks UI if CPU-heavy
- Backend subprocess shares CPU with Steam

Reason: Single-threaded UI, limited CPU on Steam Deck.

**Workaround:** Use async/await, offload to backend, use Web Workers.

❌ **Large Memory Usage**
- Frontend shares memory with Steam
- Backend subprocess limited by system

Reason: Steam Deck has limited RAM (16GB).

**Workaround:** Optimize memory usage, use streaming, clean up resources.

❌ **Real-Time Performance (<1ms latency)**
- WebSocket communication has overhead
- Python not suitable for hard real-time

Reason: Async I/O, process boundaries.

**Workaround:** Use native code or accept latency.

## Security Boundaries

### Plugin Isolation

Each plugin runs in an **isolated subprocess**:

```
┌────────────────────────────────┐
│  Plugin A (Process 1234)       │  ← Cannot access Plugin B
│  - Own memory space            │
│  - Own file descriptors        │
│  - Own environment variables   │
└────────────────────────────────┘

┌────────────────────────────────┐
│  Plugin B (Process 5678)       │  ← Cannot access Plugin A
│  - Own memory space            │
│  - Own file descriptors        │
│  - Own environment variables   │
└────────────────────────────────┘
```

**Implications:**
- Plugins cannot crash each other
- Plugins cannot read each other's memory
- Plugins cannot interfere with each other's state

### Permission Model

**Default (no flags):**
- Run as user `deck`
- Access to user's home directory
- No root privileges
- No native code execution

**With `"native"` flag:**
- Can execute native binaries
- Can load shared libraries (.so, .dll)
- Still runs as user `deck`

**With `"root"` flag:**
- Runs with root privileges
- Can modify system files
- Can control system services
- **Use with extreme caution**

**Example plugin.json:**
```json
{
  "name": "System Monitor",
  "author": "Developer",
  "flags": ["root"],  // Request root access
  "api_version": 1
}
```

### Network Restrictions

**Frontend:**
- Can only connect to `http://127.0.0.1:1337` (Decky backend)
- Cannot make external HTTP/WebSocket requests
- Bound by CORS policies

**Backend:**
- Can make any HTTP/WebSocket requests
- Not bound by CORS
- Can listen on localhost (or external if firewall allows)

### File System Access

**Allowed:**
```
~/homebrew/plugins/my-plugin/        # Plugin files (read-only at runtime)
~/homebrew/settings/my-plugin/       # Settings (read-write)
~/homebrew/data/my-plugin/           # Runtime data (read-write)
~/homebrew/logs/my-plugin/           # Logs (read-write)
~/                                   # User home (if permissions allow)
```

**Restricted:**
```
/etc/                                # System config (requires root)
/sys/                                # Kernel interfaces (requires root)
/proc/                               # Process info (read-only, some requires root)
/boot/                               # Boot files (requires root)
```

## Performance Considerations

### CPU Usage

**Steam Deck CPU:** AMD Zen 2, 4 cores, 8 threads

**Impact of plugins:**
- Frontend runs in Steam's browser (shares CPU)
- Backend subprocess gets its own CPU time
- Heavy computation can slow down Steam UI

**Best practices:**
1. **Use async/await** to avoid blocking
2. **Throttle updates** (don't emit events every millisecond)
3. **Optimize loops** (avoid O(n²) algorithms)
4. **Cache results** (don't recompute unnecessarily)

### Memory Usage

**Steam Deck RAM:** 16GB total

**Memory allocation:**
- Steam client: ~1-2GB
- Game: 4-8GB (varies)
- Decky: ~100MB
- Each plugin: 10-100MB (varies)

**Best practices:**
1. **Clean up resources** in `_unload()`
2. **Avoid memory leaks** (cancel timers, close connections)
3. **Use generators** for large datasets
4. **Stream large files** instead of loading entirely

### Network Bandwidth

**Steam Deck Wi-Fi:** 802.11ac (up to 866 Mbps)

**Plugin network usage:**
- WebSocket: Low overhead (~1KB/message)
- HTTP requests: Depends on response size
- Streaming: Can be significant

**Best practices:**
1. **Compress data** before sending
2. **Batch requests** instead of many small ones
3. **Cache responses** when possible
4. **Debounce updates** to reduce traffic

### Battery Life

**Impact factors:**
- CPU usage (computation)
- Network activity (downloads)
- Screen updates (UI rendering)
- Disk I/O (file operations)

**Best practices:**
1. **Reduce polling** (use longer intervals)
2. **Pause when inactive** (detect when game is running)
3. **Optimize rendering** (avoid unnecessary re-renders)

## Platform Differences

### Steam Deck (Linux)

**Advantages:**
- Native platform for Decky
- Full access to SteamOS features
- Can use Linux-specific APIs

**Limitations:**
- Read-only root filesystem (without disabling)
- Systemd for services
- Different file paths

### Windows

**Differences:**
- Different file paths (`C:\Users\...` instead of `/home/...`)
- Different system commands (`dir` instead of `ls`)
- Different service management (Windows Services)

**Compatibility:**
```python
import os
from decky.localplatform import ON_WINDOWS, ON_LINUX

if ON_WINDOWS:
    # Windows-specific code
    subprocess.run(["dir"], shell=True)
elif ON_LINUX:
    # Linux-specific code
    subprocess.run(["ls", "-la"])
```

### Desktop Linux

**Differences:**
- May not have gamepad input
- Different Steam client version
- Different system configuration

**Compatibility:**
- Test on multiple platforms
- Use cross-platform libraries
- Avoid hardcoded paths

## Summary

### Can Do
✅ Extend Steam UI with React components
✅ Run Python backend services
✅ Execute shell commands
✅ Access file system (within boundaries)
✅ Make HTTP requests (from backend)
✅ Inject CSS into Steam
✅ Store persistent settings
✅ Emit real-time events

### Cannot Do
❌ Modify Steam binaries
❌ Access Steam's internal state directly
❌ Run with root by default
❌ Persist without Decky running
❌ Make external requests from frontend
❌ Render outside Steam UI
❌ Override Steam's input handling

### Guidelines
- **Request minimal permissions** (avoid `root` unless necessary)
- **Handle errors gracefully** (users shouldn't see crashes)
- **Optimize performance** (respect limited resources)
- **Test on target platform** (Steam Deck differs from desktop)
- **Document limitations** (be clear about what your plugin can do)

Understanding these capabilities and limitations helps you design plugins that work within Decky's architecture while providing valuable functionality to users.
