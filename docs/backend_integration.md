# Backend Integration Guide

This guide covers creating Python backends for Decky plugins, including the plugin API, communication patterns, and utility functions.

## Table of Contents

1. [Backend Basics](#backend-basics)
2. [Plugin Class Structure](#plugin-class-structure)
3. [Lifecycle Methods](#lifecycle-methods)
4. [Calling Backend Methods](#calling-backend-methods)
5. [Events and Communication](#events-and-communication)
6. [Environment Variables](#environment-variables)
7. [File System Operations](#file-system-operations)
8. [Running Shell Commands](#running-shell-commands)
9. [Async Programming](#async-programming)
10. [Error Handling](#error-handling)
11. [Advanced Patterns](#advanced-patterns)

## Backend Basics

### When to Use a Backend

Create a Python backend (`main.py`) when you need to:

- Execute shell commands
- Access the file system
- Make HTTP requests (bypassing CORS)
- Run background tasks
- Perform CPU-intensive operations
- Interact with system services
- Store/process data server-side

### Backend Structure

**Minimal `main.py`:**

```python
class Plugin:
    async def hello(self) -> str:
        return "Hello from Python!"
```

That's it! Decky handles:
- Process creation and management
- Socket communication setup
- Method routing
- Error handling and cleanup

## Plugin Class Structure

### Complete Plugin Example

```python
import os
import asyncio
import decky

class Plugin:
    """
    Main plugin class. Decky will instantiate this automatically.
    """

    def __init__(self):
        """Optional: Initialize instance variables"""
        self.counter = 0
        self.background_task = None

    async def _main(self):
        """Called when plugin starts"""
        decky.logger.info("Plugin initialized")
        self.background_task = asyncio.create_task(self.background_loop())

    async def _unload(self):
        """Called when plugin stops"""
        decky.logger.info("Plugin shutting down")
        if self.background_task:
            self.background_task.cancel()

    async def _migration(self):
        """Called after plugin update"""
        decky.logger.info("Migrating plugin data")
        # Migrate settings, convert data formats, etc.

    async def _uninstall(self):
        """Called before plugin uninstall"""
        decky.logger.info("Cleaning up before uninstall")
        # Remove files, cleanup resources

    # Public methods (callable from frontend)

    async def increment(self) -> int:
        """Increment and return counter"""
        self.counter += 1
        return self.counter

    async def get_system_info(self) -> dict:
        """Get system information"""
        return {
            "platform": os.uname().sysname,
            "hostname": os.uname().nodename,
            "release": os.uname().release,
        }

    async def background_loop(self):
        """Background task example"""
        while True:
            await asyncio.sleep(5)
            await decky.emit("heartbeat", {"time": asyncio.get_event_loop().time()})
```

### Method Visibility

**Public methods** (callable from frontend):
- Any method NOT starting with `_`
- Must be `async def`

**Private methods** (internal only):
- Start with `_` (e.g., `_helper_method`)
- Not accessible from frontend
- Can be sync or async

```python
class Plugin:
    # Public - can be called from frontend
    async def public_method(self):
        return self._private_method()

    # Private - internal only
    def _private_method(self):
        return "internal"
```

## Lifecycle Methods

### `async def _main(self)`

Called when the plugin starts.

**Use for:**
- Initializing resources
- Starting background tasks
- Loading configuration
- Setting up connections

```python
async def _main(self):
    decky.logger.info("Starting plugin")

    # Load config
    self.config = await self._load_config()

    # Start background task
    self.task = asyncio.create_task(self._monitor_system())

    # Initialize connection
    self.db = await self._connect_database()
```

### `async def _unload(self)`

Called when the plugin stops (reload, uninstall, or Decky shutdown).

**Use for:**
- Closing connections
- Stopping background tasks
- Saving state
- Cleaning up resources

```python
async def _unload(self):
    decky.logger.info("Stopping plugin")

    # Cancel background tasks
    if hasattr(self, 'task'):
        self.task.cancel()
        try:
            await self.task
        except asyncio.CancelledError:
            pass

    # Close connections
    if hasattr(self, 'db'):
        await self.db.close()

    # Save state
    await self._save_state()
```

### `async def _migration(self)`

Called after the plugin is updated to a new version.

**Use for:**
- Migrating data formats
- Updating configuration
- Database schema changes

```python
async def _migration(self):
    decky.logger.info("Running migration")

    # Check if migration needed
    current_version = await self._get_stored_version()
    if current_version < "2.0.0":
        # Migrate from v1 to v2
        await self._migrate_v1_to_v2()

    # Update version
    await self._save_version("2.0.0")
```

### `async def _uninstall(self)`

Called before the plugin is completely uninstalled.

**Use for:**
- Removing configuration files
- Cleaning up data directories
- Final cleanup

```python
async def _uninstall(self):
    decky.logger.info("Uninstalling plugin")

    # Remove data directory
    import shutil
    data_dir = os.path.join(decky.DECKY_PLUGIN_RUNTIME_DIR)
    if os.path.exists(data_dir):
        shutil.rmtree(data_dir)

    # Remove settings
    settings_file = os.path.join(decky.DECKY_PLUGIN_SETTINGS_DIR, "config.json")
    if os.path.exists(settings_file):
        os.remove(settings_file)
```

## Calling Backend Methods

### From Frontend

Use the `callable` API from `@decky/api`:

**Frontend:**
```tsx
import { callable } from '@decky/api';

// Define typed callable
const increment = callable<[], number>('increment');
const getSystemInfo = callable<[], { platform: string; hostname: string }>('get_system_info');

// Call methods
const MyPlugin = () => {
  const handleClick = async () => {
    const count = await increment();
    console.log('Count:', count);

    const info = await getSystemInfo();
    console.log('System:', info);
  };

  return <button onClick={handleClick}>Call Backend</button>;
};
```

**Backend:**
```python
class Plugin:
    async def increment(self) -> int:
        self.counter += 1
        return self.counter

    async def get_system_info(self) -> dict:
        return {
            "platform": os.uname().sysname,
            "hostname": os.uname().nodename,
        }
```

### Type Hints

Use Python type hints for better IDE support and documentation:

```python
from typing import List, Dict, Optional, Union

class Plugin:
    async def process_data(
        self,
        items: List[str],
        options: Optional[Dict[str, any]] = None
    ) -> Dict[str, Union[str, int]]:
        """
        Process a list of items with optional options.

        Args:
            items: List of items to process
            options: Optional processing options

        Returns:
            Dictionary with processing results
        """
        return {
            "processed": len(items),
            "status": "success"
        }
```

## Events and Communication

### Emitting Events to Frontend

Send data from backend to frontend:

**Backend:**
```python
import decky

class Plugin:
    async def start_monitoring(self):
        """Start monitoring and emit updates"""
        while True:
            data = await self._read_sensor()

            # Emit event to frontend
            await decky.emit("sensor_update", {
                "temperature": data["temp"],
                "timestamp": time.time()
            })

            await asyncio.sleep(1)
```

**Frontend:**
```tsx
import { useEffect, useState } from 'react';
import { addEventListener } from '@decky/api';

const MyPlugin = () => {
  const [temp, setTemp] = useState(0);

  useEffect(() => {
    // Listen for events
    const unregister = addEventListener<{ temperature: number }>(
      'sensor_update',
      (data) => setTemp(data.temperature)
    );

    // Cleanup
    return () => unregister();
  }, []);

  return <div>Temperature: {temp}°C</div>;
};
```

### Event Best Practices

1. **Don't spam events**: Throttle or debounce rapid updates
2. **Include metadata**: Add timestamps, IDs, etc.
3. **Handle errors**: Catch exceptions in event handlers
4. **Cleanup**: Cancel background tasks on unload

```python
class Plugin:
    async def _main(self):
        self.should_run = True
        self.monitor_task = asyncio.create_task(self._monitor())

    async def _unload(self):
        self.should_run = False
        if hasattr(self, 'monitor_task'):
            self.monitor_task.cancel()

    async def _monitor(self):
        """Emit updates every 5 seconds"""
        while self.should_run:
            try:
                data = await self._get_data()
                await decky.emit("update", data)
            except Exception as e:
                decky.logger.error(f"Monitor error: {e}")

            await asyncio.sleep(5)
```

## Environment Variables

### Available Variables

Decky sets these environment variables in plugin processes:

```python
import decky

# Directories
decky.DECKY_HOME                # /home/deck/homebrew
decky.DECKY_PLUGIN_DIR          # /home/deck/homebrew/plugins/my-plugin
decky.DECKY_PLUGIN_SETTINGS_DIR # /home/deck/homebrew/settings/my-plugin
decky.DECKY_PLUGIN_RUNTIME_DIR  # /home/deck/homebrew/data/my-plugin
decky.DECKY_PLUGIN_LOG_DIR      # /home/deck/homebrew/logs/my-plugin

# Plugin Info
decky.DECKY_PLUGIN_NAME         # my-plugin
decky.DECKY_VERSION             # 3.0.0 (Decky version)

# User Info
decky.DECKY_USER                # deck
decky.HOME                      # /home/deck
decky.USER                      # deck
```

### Using Environment Variables

```python
import os
import decky

class Plugin:
    def get_config_path(self) -> str:
        """Get path to config file"""
        return os.path.join(
            decky.DECKY_PLUGIN_SETTINGS_DIR,
            "config.json"
        )

    def get_cache_path(self) -> str:
        """Get path to cache directory"""
        cache_dir = os.path.join(
            decky.DECKY_PLUGIN_RUNTIME_DIR,
            "cache"
        )
        os.makedirs(cache_dir, exist_ok=True)
        return cache_dir

    def get_log_file(self) -> str:
        """Get path to custom log file"""
        return os.path.join(
            decky.DECKY_PLUGIN_LOG_DIR,
            "custom.log"
        )
```

## File System Operations

### Reading Files

```python
import os
import json
import decky

class Plugin:
    async def load_config(self) -> dict:
        """Load configuration from file"""
        config_path = os.path.join(
            decky.DECKY_PLUGIN_SETTINGS_DIR,
            "config.json"
        )

        if not os.path.exists(config_path):
            return {}

        with open(config_path, 'r') as f:
            return json.load(f)

    async def read_file(self, path: str) -> str:
        """Read file contents"""
        # Security: Validate path is safe
        if not self._is_safe_path(path):
            raise ValueError("Invalid path")

        with open(path, 'r') as f:
            return f.read()

    def _is_safe_path(self, path: str) -> bool:
        """Validate path is within allowed directories"""
        safe_dirs = [
            decky.DECKY_PLUGIN_DIR,
            decky.DECKY_PLUGIN_SETTINGS_DIR,
            decky.DECKY_PLUGIN_RUNTIME_DIR,
        ]
        abs_path = os.path.abspath(path)
        return any(abs_path.startswith(d) for d in safe_dirs)
```

### Writing Files

```python
import os
import json
import decky

class Plugin:
    async def save_config(self, config: dict) -> bool:
        """Save configuration to file"""
        config_path = os.path.join(
            decky.DECKY_PLUGIN_SETTINGS_DIR,
            "config.json"
        )

        # Ensure directory exists
        os.makedirs(os.path.dirname(config_path), exist_ok=True)

        # Write atomically (write to temp, then rename)
        temp_path = config_path + ".tmp"
        with open(temp_path, 'w') as f:
            json.dump(config, f, indent=2)

        os.replace(temp_path, config_path)
        return True

    async def write_cache(self, key: str, data: any) -> None:
        """Write data to cache"""
        cache_dir = os.path.join(decky.DECKY_PLUGIN_RUNTIME_DIR, "cache")
        os.makedirs(cache_dir, exist_ok=True)

        cache_file = os.path.join(cache_dir, f"{key}.json")
        with open(cache_file, 'w') as f:
            json.dump(data, f)
```

### File Utilities

```python
import os
import shutil
import decky

class Plugin:
    async def list_files(self, directory: str) -> list:
        """List files in directory"""
        if not os.path.isdir(directory):
            return []

        return [
            {
                "name": f,
                "path": os.path.join(directory, f),
                "is_dir": os.path.isdir(os.path.join(directory, f)),
                "size": os.path.getsize(os.path.join(directory, f))
            }
            for f in os.listdir(directory)
        ]

    async def delete_file(self, path: str) -> bool:
        """Delete file or directory"""
        if not self._is_safe_path(path):
            raise ValueError("Invalid path")

        if os.path.isfile(path):
            os.remove(path)
        elif os.path.isdir(path):
            shutil.rmtree(path)
        else:
            return False

        return True
```

## Running Shell Commands

### Using subprocess

```python
import subprocess
import decky

class Plugin:
    async def run_command(self, cmd: list[str]) -> dict:
        """
        Run shell command safely.

        Args:
            cmd: List of command and arguments

        Returns:
            Dictionary with stdout, stderr, and return code
        """
        try:
            result = subprocess.run(
                cmd,
                capture_output=True,
                text=True,
                timeout=10,  # Prevent hanging
                check=False   # Don't raise on non-zero exit
            )

            return {
                "stdout": result.stdout,
                "stderr": result.stderr,
                "returncode": result.returncode,
                "success": result.returncode == 0
            }
        except subprocess.TimeoutExpired:
            return {
                "stdout": "",
                "stderr": "Command timed out",
                "returncode": -1,
                "success": False
            }
        except Exception as e:
            decky.logger.error(f"Command failed: {e}")
            return {
                "stdout": "",
                "stderr": str(e),
                "returncode": -1,
                "success": False
            }

    async def get_system_info(self) -> str:
        """Get system info using shell command"""
        result = await self.run_command(["uname", "-a"])
        return result["stdout"].strip()
```

### Security Warning

**NEVER** use string-based commands with user input:

```python
# BAD - Vulnerable to command injection
os.system(f"echo {user_input}")

# GOOD - Use list-based commands
subprocess.run(["echo", user_input])
```

## Async Programming

### Background Tasks

```python
import asyncio
import decky

class Plugin:
    def __init__(self):
        self.tasks = []

    async def _main(self):
        """Start background tasks"""
        self.tasks.append(asyncio.create_task(self._task1()))
        self.tasks.append(asyncio.create_task(self._task2()))

    async def _unload(self):
        """Cancel all background tasks"""
        for task in self.tasks:
            task.cancel()

        # Wait for cancellation
        await asyncio.gather(*self.tasks, return_exceptions=True)

    async def _task1(self):
        """Background task 1"""
        while True:
            decky.logger.info("Task 1 running")
            await asyncio.sleep(5)

    async def _task2(self):
        """Background task 2"""
        while True:
            decky.logger.info("Task 2 running")
            await asyncio.sleep(10)
```

### Async HTTP Requests

```python
import aiohttp
import decky

class Plugin:
    async def fetch_data(self, url: str) -> dict:
        """Fetch data from URL"""
        async with aiohttp.ClientSession() as session:
            try:
                async with session.get(url, timeout=10) as response:
                    if response.status == 200:
                        return await response.json()
                    else:
                        decky.logger.error(f"HTTP {response.status}")
                        return None
            except asyncio.TimeoutError:
                decky.logger.error("Request timed out")
                return None
            except Exception as e:
                decky.logger.error(f"Request failed: {e}")
                return None
```

### Async File I/O

```python
import aiofiles
import decky

class Plugin:
    async def read_large_file(self, path: str) -> str:
        """Read file asynchronously"""
        async with aiofiles.open(path, 'r') as f:
            return await f.read()

    async def write_large_file(self, path: str, data: str) -> None:
        """Write file asynchronously"""
        async with aiofiles.open(path, 'w') as f:
            await f.write(data)
```

## Error Handling

### Try-Except Patterns

```python
import decky

class Plugin:
    async def safe_operation(self, param: str) -> dict:
        """Safely perform operation with error handling"""
        try:
            result = await self._risky_operation(param)
            return {"success": True, "data": result}

        except ValueError as e:
            # Expected error - user input validation
            decky.logger.warning(f"Invalid input: {e}")
            return {"success": False, "error": str(e)}

        except FileNotFoundError as e:
            # Expected error - file doesn't exist
            decky.logger.info(f"File not found: {e}")
            return {"success": False, "error": "File not found"}

        except Exception as e:
            # Unexpected error - log full traceback
            decky.logger.error(f"Unexpected error: {e}", exc_info=True)
            return {"success": False, "error": "Internal error"}

    async def _risky_operation(self, param: str):
        """Operation that might fail"""
        if not param:
            raise ValueError("Parameter required")

        # Do something risky
        return result
```

### Logging Errors

```python
import decky

class Plugin:
    async def example_logging(self):
        """Demonstrate logging levels"""

        # Debug - verbose information
        decky.logger.debug("Debug message")

        # Info - general information
        decky.logger.info("Operation completed")

        # Warning - something unexpected but not critical
        decky.logger.warning("Using fallback value")

        # Error - operation failed
        decky.logger.error("Failed to connect")

        # Error with traceback
        try:
            risky_operation()
        except Exception as e:
            decky.logger.error("Operation failed", exc_info=True)
```

## Advanced Patterns

### Singleton Pattern

```python
class Plugin:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self):
        if not hasattr(self, 'initialized'):
            self.initialized = True
            self.data = {}
```

### Dependency Injection

```python
class DatabaseService:
    async def query(self, sql: str):
        # Database operations
        pass

class CacheService:
    async def get(self, key: str):
        # Cache operations
        pass

class Plugin:
    def __init__(self):
        self.db = DatabaseService()
        self.cache = CacheService()

    async def get_user(self, user_id: int):
        # Try cache first
        cached = await self.cache.get(f"user:{user_id}")
        if cached:
            return cached

        # Fall back to database
        user = await self.db.query(f"SELECT * FROM users WHERE id = {user_id}")
        await self.cache.set(f"user:{user_id}", user)
        return user
```

### Rate Limiting

```python
import time
from collections import defaultdict

class Plugin:
    def __init__(self):
        self.rate_limits = defaultdict(list)

    async def rate_limited_operation(self, user_id: str) -> dict:
        """Allow max 10 requests per minute per user"""
        now = time.time()
        minute_ago = now - 60

        # Remove old entries
        self.rate_limits[user_id] = [
            t for t in self.rate_limits[user_id]
            if t > minute_ago
        ]

        # Check limit
        if len(self.rate_limits[user_id]) >= 10:
            return {"success": False, "error": "Rate limit exceeded"}

        # Add request
        self.rate_limits[user_id].append(now)

        # Perform operation
        result = await self._perform_operation()
        return {"success": True, "data": result}
```

## Summary

Backend development in Decky allows you to:

1. **Run Python code** in an isolated subprocess
2. **Expose methods** to the frontend via async functions
3. **Emit events** to update the UI in real-time
4. **Access the file system** safely within plugin directories
5. **Execute shell commands** with proper security
6. **Manage background tasks** using asyncio

For complete examples, see [Example Plugins](example_plugins.md).
