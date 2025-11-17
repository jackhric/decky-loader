# Example Plugins

This document provides complete, working examples of Decky plugins demonstrating common patterns and use cases.

## Table of Contents

1. [Hello World](#hello-world)
2. [Frontend-Only Plugin](#frontend-only-plugin)
3. [Backend-Only Plugin](#backend-only-plugin)
4. [Full-Stack Plugin with Settings](#full-stack-plugin-with-settings)
5. [Real-Time Monitoring Plugin](#real-time-monitoring-plugin)
6. [System Control Plugin](#system-control-plugin)
7. [API Integration Plugin](#api-integration-plugin)

## Hello World

The simplest possible plugin - just displays text.

### File Structure
```
hello-world/
├── plugin.json
├── package.json
├── src/
│   └── index.tsx
└── dist/
    └── index.js (generated)
```

### plugin.json
```json
{
  "name": "Hello World",
  "author": "Your Name",
  "flags": [],
  "api_version": 1
}
```

### package.json
```json
{
  "name": "hello-world",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "build": "rollup -c",
    "watch": "rollup -c -w"
  },
  "devDependencies": {
    "@rollup/plugin-commonjs": "^25.0.0",
    "@rollup/plugin-node-resolve": "^15.0.0",
    "@rollup/plugin-typescript": "^11.0.0",
    "rollup": "^4.0.0",
    "typescript": "^5.0.0"
  },
  "dependencies": {
    "@decky/ui": "^4.7.2"
  },
  "peerDependencies": {
    "react": "19.x"
  }
}
```

### src/index.tsx
```tsx
import { VFC } from 'react';
import { PanelSection, PanelSectionRow } from '@decky/ui';

const HelloWorld: VFC = () => {
  return (
    <PanelSection title="Hello World">
      <PanelSectionRow>
        Hello from Decky!
      </PanelSectionRow>
    </PanelSection>
  );
};

export default HelloWorld;
```

## Frontend-Only Plugin

A simple counter plugin with state management - no backend needed.

### src/index.tsx
```tsx
import { VFC, useState } from 'react';
import { PanelSection, PanelSectionRow, ButtonItem } from '@decky/ui';
import { useSetting } from '@decky/api';

const Counter: VFC = () => {
  // Persistent counter value
  const [count, setCount] = useSetting<number>('counter', 0);

  const increment = () => setCount(count + 1);
  const decrement = () => setCount(count - 1);
  const reset = () => setCount(0);

  return (
    <PanelSection title="Counter">
      <PanelSectionRow>
        <div style={{ textAlign: 'center', fontSize: '2rem', padding: '1rem' }}>
          {count}
        </div>
      </PanelSectionRow>

      <PanelSectionRow>
        <ButtonItem layout="below" onClick={increment}>
          Increment (+1)
        </ButtonItem>
      </PanelSectionRow>

      <PanelSectionRow>
        <ButtonItem layout="below" onClick={decrement}>
          Decrement (-1)
        </ButtonItem>
      </PanelSectionRow>

      <PanelSectionRow>
        <ButtonItem layout="below" onClick={reset}>
          Reset to 0
        </ButtonItem>
      </PanelSectionRow>
    </PanelSection>
  );
};

export default Counter;
```

## Backend-Only Plugin

A service that runs in the background without any UI (passive plugin).

### plugin.json
```json
{
  "name": "Background Logger",
  "author": "Your Name",
  "flags": [],
  "api_version": 1
}
```

### main.py
```python
import asyncio
import time
import decky

class Plugin:
    def __init__(self):
        self.task = None
        self.running = False

    async def _main(self):
        """Start background logging"""
        decky.logger.info("Background logger started")
        self.running = True
        self.task = asyncio.create_task(self._log_loop())

    async def _unload(self):
        """Stop background logging"""
        decky.logger.info("Background logger stopping")
        self.running = False
        if self.task:
            self.task.cancel()
            try:
                await self.task
            except asyncio.CancelledError:
                pass

    async def _log_loop(self):
        """Log timestamp every minute"""
        while self.running:
            decky.logger.info(f"Heartbeat: {time.strftime('%Y-%m-%d %H:%M:%S')}")
            await asyncio.sleep(60)
```

**Note:** No frontend means no UI in Quick Access. Check logs to verify it's running.

## Full-Stack Plugin with Settings

A complete plugin with frontend UI and backend logic.

### plugin.json
```json
{
  "name": "System Info",
  "author": "Your Name",
  "flags": [],
  "api_version": 1
}
```

### src/index.tsx
```tsx
import { VFC, useState, useEffect } from 'react';
import {
  PanelSection,
  PanelSectionRow,
  ButtonItem,
  ToggleField,
} from '@decky/ui';
import { callable, useSetting } from '@decky/api';

// Define backend method types
const getSystemInfo = callable<[], {
  hostname: string;
  platform: string;
  uptime: number;
}>('get_system_info');

const SystemInfo: VFC = () => {
  const [info, setInfo] = useState<any>(null);
  const [loading, setLoading] = useState(false);
  const [autoRefresh, setAutoRefresh] = useSetting<boolean>('auto_refresh', false);

  const fetchInfo = async () => {
    setLoading(true);
    try {
      const data = await getSystemInfo();
      setInfo(data);
    } catch (error) {
      console.error('Failed to fetch system info:', error);
    } finally {
      setLoading(false);
    }
  };

  // Auto-refresh every 5 seconds if enabled
  useEffect(() => {
    if (!autoRefresh) return;

    const interval = setInterval(fetchInfo, 5000);
    return () => clearInterval(interval);
  }, [autoRefresh]);

  // Initial fetch
  useEffect(() => {
    fetchInfo();
  }, []);

  return (
    <PanelSection title="System Information">
      <PanelSectionRow>
        <ToggleField
          label="Auto-refresh"
          description="Update every 5 seconds"
          checked={autoRefresh}
          onChange={setAutoRefresh}
        />
      </PanelSectionRow>

      {loading && (
        <PanelSectionRow>
          <div>Loading...</div>
        </PanelSectionRow>
      )}

      {info && (
        <>
          <PanelSectionRow>
            <div>
              <strong>Hostname:</strong> {info.hostname}
            </div>
          </PanelSectionRow>

          <PanelSectionRow>
            <div>
              <strong>Platform:</strong> {info.platform}
            </div>
          </PanelSectionRow>

          <PanelSectionRow>
            <div>
              <strong>Uptime:</strong> {Math.floor(info.uptime / 60)} minutes
            </div>
          </PanelSectionRow>
        </>
      )}

      <PanelSectionRow>
        <ButtonItem layout="below" onClick={fetchInfo} disabled={loading}>
          Refresh Now
        </ButtonItem>
      </PanelSectionRow>
    </PanelSection>
  );
};

export default SystemInfo;
```

### main.py
```python
import os
import time
import decky

class Plugin:
    async def get_system_info(self) -> dict:
        """Get system information"""
        uname = os.uname()

        # Read uptime
        with open('/proc/uptime', 'r') as f:
            uptime = float(f.read().split()[0])

        return {
            "hostname": uname.nodename,
            "platform": f"{uname.sysname} {uname.release}",
            "uptime": uptime,
        }
```

## Real-Time Monitoring Plugin

Demonstrates event-driven architecture with backend pushing updates to frontend.

### src/index.tsx
```tsx
import { VFC, useState, useEffect } from 'react';
import {
  PanelSection,
  PanelSectionRow,
  ButtonItem,
  SliderField,
} from '@decky/ui';
import { callable, addEventListener } from '@decky/api';

const startMonitoring = callable<[interval: number], void>('start_monitoring');
const stopMonitoring = callable<[], void>('stop_monitoring');

const CpuMonitor: VFC = () => {
  const [cpuUsage, setCpuUsage] = useState(0);
  const [monitoring, setMonitoring] = useState(false);
  const [interval, setInterval] = useState(1);

  useEffect(() => {
    // Listen for CPU updates from backend
    const unregister = addEventListener<{ cpu: number }>(
      'cpu_update',
      (data) => setCpuUsage(data.cpu)
    );

    return () => unregister();
  }, []);

  const handleStart = async () => {
    await startMonitoring(interval);
    setMonitoring(true);
  };

  const handleStop = async () => {
    await stopMonitoring();
    setMonitoring(false);
    setCpuUsage(0);
  };

  return (
    <PanelSection title="CPU Monitor">
      <PanelSectionRow>
        <div style={{
          fontSize: '3rem',
          textAlign: 'center',
          padding: '2rem',
          background: '#2a2a2a',
          borderRadius: '8px',
        }}>
          {cpuUsage.toFixed(1)}%
        </div>
      </PanelSectionRow>

      <PanelSectionRow>
        <SliderField
          label="Update Interval (seconds)"
          value={interval}
          min={1}
          max={10}
          step={1}
          onChange={setInterval}
          disabled={monitoring}
        />
      </PanelSectionRow>

      <PanelSectionRow>
        {!monitoring ? (
          <ButtonItem layout="below" onClick={handleStart}>
            Start Monitoring
          </ButtonItem>
        ) : (
          <ButtonItem layout="below" onClick={handleStop}>
            Stop Monitoring
          </ButtonItem>
        )}
      </PanelSectionRow>
    </PanelSection>
  );
};

export default CpuMonitor;
```

### main.py
```python
import asyncio
import psutil
import decky

class Plugin:
    def __init__(self):
        self.monitoring = False
        self.task = None

    async def start_monitoring(self, interval: int = 1):
        """Start CPU monitoring"""
        if self.monitoring:
            return

        self.monitoring = True
        self.task = asyncio.create_task(self._monitor_loop(interval))
        decky.logger.info(f"Started monitoring with {interval}s interval")

    async def stop_monitoring(self):
        """Stop CPU monitoring"""
        if not self.monitoring:
            return

        self.monitoring = False
        if self.task:
            self.task.cancel()
            try:
                await self.task
            except asyncio.CancelledError:
                pass

        decky.logger.info("Stopped monitoring")

    async def _monitor_loop(self, interval: int):
        """Monitor CPU and emit updates"""
        while self.monitoring:
            try:
                cpu = psutil.cpu_percent(interval=0.5)
                await decky.emit("cpu_update", {"cpu": cpu})
            except Exception as e:
                decky.logger.error(f"Monitor error: {e}")

            await asyncio.sleep(interval)

    async def _unload(self):
        """Stop monitoring on plugin unload"""
        await self.stop_monitoring()
```

## System Control Plugin

Demonstrates executing system commands (requires root flag).

### plugin.json
```json
{
  "name": "Fan Control",
  "author": "Your Name",
  "flags": ["root"],
  "api_version": 1
}
```

### src/index.tsx
```tsx
import { VFC, useState, useEffect } from 'react';
import {
  PanelSection,
  PanelSectionRow,
  SliderField,
  ButtonItem,
} from '@decky/ui';
import { callable } from '@decky/api';

const setFanSpeed = callable<[speed: number], { success: boolean; error?: string }>(
  'set_fan_speed'
);
const getFanSpeed = callable<[], number>('get_fan_speed');

const FanControl: VFC = () => {
  const [speed, setSpeed] = useState(50);
  const [currentSpeed, setCurrentSpeed] = useState(0);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    (async () => {
      const current = await getFanSpeed();
      setCurrentSpeed(current);
      setSpeed(current);
    })();
  }, []);

  const handleApply = async () => {
    setError(null);
    const result = await setFanSpeed(speed);

    if (result.success) {
      setCurrentSpeed(speed);
    } else {
      setError(result.error || 'Failed to set fan speed');
    }
  };

  return (
    <PanelSection title="Fan Control">
      <PanelSectionRow>
        <div>Current Speed: {currentSpeed}%</div>
      </PanelSectionRow>

      <PanelSectionRow>
        <SliderField
          label="Fan Speed"
          value={speed}
          min={0}
          max={100}
          step={5}
          onChange={setSpeed}
          showValue={true}
        />
      </PanelSectionRow>

      {error && (
        <PanelSectionRow>
          <div style={{ color: 'red' }}>{error}</div>
        </PanelSectionRow>
      )}

      <PanelSectionRow>
        <ButtonItem layout="below" onClick={handleApply}>
          Apply
        </ButtonItem>
      </PanelSectionRow>
    </PanelSection>
  );
};

export default FanControl;
```

### main.py
```python
import subprocess
import decky

class Plugin:
    async def get_fan_speed(self) -> int:
        """Get current fan speed percentage"""
        try:
            # Example: read from sysfs (actual path varies by device)
            with open('/sys/class/hwmon/hwmon5/pwm1', 'r') as f:
                pwm = int(f.read().strip())
            # Convert PWM (0-255) to percentage
            return int((pwm / 255) * 100)
        except Exception as e:
            decky.logger.error(f"Failed to read fan speed: {e}")
            return 0

    async def set_fan_speed(self, speed: int) -> dict:
        """Set fan speed percentage"""
        try:
            # Validate input
            if not 0 <= speed <= 100:
                return {"success": False, "error": "Speed must be 0-100"}

            # Convert percentage to PWM (0-255)
            pwm = int((speed / 100) * 255)

            # Write to sysfs (requires root)
            with open('/sys/class/hwmon/hwmon5/pwm1', 'w') as f:
                f.write(str(pwm))

            decky.logger.info(f"Set fan speed to {speed}% (PWM {pwm})")
            return {"success": True}

        except PermissionError:
            return {"success": False, "error": "Permission denied (needs root)"}
        except Exception as e:
            decky.logger.error(f"Failed to set fan speed: {e}")
            return {"success": False, "error": str(e)}
```

## API Integration Plugin

Demonstrates HTTP requests and data caching.

### src/index.tsx
```tsx
import { VFC, useState, useEffect } from 'react';
import {
  PanelSection,
  PanelSectionRow,
  ButtonItem,
  TextField,
} from '@decky/ui';
import { callable } from '@decky/api';

const getWeather = callable<[city: string], {
  success: boolean;
  temperature?: number;
  description?: string;
  error?: string;
}>('get_weather');

const Weather: VFC = () => {
  const [city, setCity] = useState('Seattle');
  const [weather, setWeather] = useState<any>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const fetchWeather = async () => {
    if (!city) return;

    setLoading(true);
    setError(null);

    const result = await getWeather(city);

    if (result.success) {
      setWeather(result);
    } else {
      setError(result.error || 'Failed to fetch weather');
    }

    setLoading(false);
  };

  return (
    <PanelSection title="Weather">
      <PanelSectionRow>
        <TextField
          label="City"
          value={city}
          onChange={(e) => setCity(e.target.value)}
        />
      </PanelSectionRow>

      <PanelSectionRow>
        <ButtonItem layout="below" onClick={fetchWeather} disabled={loading}>
          {loading ? 'Loading...' : 'Get Weather'}
        </ButtonItem>
      </PanelSectionRow>

      {error && (
        <PanelSectionRow>
          <div style={{ color: 'red' }}>{error}</div>
        </PanelSectionRow>
      )}

      {weather && weather.success && (
        <>
          <PanelSectionRow>
            <div>
              <strong>Temperature:</strong> {weather.temperature}°C
            </div>
          </PanelSectionRow>
          <PanelSectionRow>
            <div>
              <strong>Conditions:</strong> {weather.description}
            </div>
          </PanelSectionRow>
        </>
      )}
    </PanelSection>
  );
};

export default Weather;
```

### main.py
```python
import aiohttp
import json
import os
import time
import decky

class Plugin:
    def __init__(self):
        self.api_key = "YOUR_API_KEY_HERE"  # Get from openweathermap.org
        self.cache = {}
        self.cache_duration = 300  # 5 minutes

    async def get_weather(self, city: str) -> dict:
        """Get weather for a city"""
        try:
            # Check cache
            cache_key = city.lower()
            if cache_key in self.cache:
                cached_data, cached_time = self.cache[cache_key]
                if time.time() - cached_time < self.cache_duration:
                    decky.logger.info(f"Returning cached weather for {city}")
                    return cached_data

            # Fetch from API
            url = f"https://api.openweathermap.org/data/2.5/weather"
            params = {
                "q": city,
                "appid": self.api_key,
                "units": "metric"
            }

            async with aiohttp.ClientSession() as session:
                async with session.get(url, params=params) as response:
                    if response.status == 200:
                        data = await response.json()

                        result = {
                            "success": True,
                            "temperature": data["main"]["temp"],
                            "description": data["weather"][0]["description"],
                        }

                        # Cache result
                        self.cache[cache_key] = (result, time.time())

                        return result
                    elif response.status == 404:
                        return {"success": False, "error": "City not found"}
                    else:
                        return {"success": False, "error": f"API error: {response.status}"}

        except aiohttp.ClientError as e:
            decky.logger.error(f"Network error: {e}")
            return {"success": False, "error": "Network error"}
        except Exception as e:
            decky.logger.error(f"Error fetching weather: {e}")
            return {"success": False, "error": str(e)}
```

## Building and Testing

For all examples:

1. **Install dependencies:**
   ```bash
   pnpm install
   ```

2. **Build:**
   ```bash
   pnpm run build
   ```

3. **Deploy to Steam Deck:**
   ```bash
   rsync -av . deck@steamdeck:~/homebrew/plugins/plugin-name/
   ```

4. **Reload plugin** from Decky settings or restart Decky

## Next Steps

- **Customize** these examples for your needs
- **Combine** patterns from different examples
- **Refer to** other documentation sections for details:
  - [Plugin Development](plugin_development.md)
  - [UI Guide](ui_guide.md)
  - [Backend Integration](backend_integration.md)
- **Explore** the [plugin template](https://github.com/SteamDeckHomebrew/decky-plugin-template)
- **Browse** existing plugins for inspiration
