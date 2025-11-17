# Build and Distribution

This guide covers building, packaging, and distributing Decky plugins.

## Table of Contents

1. [Build Process](#build-process)
2. [Local Testing](#local-testing)
3. [Packaging for Distribution](#packaging-for-distribution)
4. [Publishing to Plugin Store](#publishing-to-plugin-store)
5. [Versioning](#versioning)
6. [CI/CD with GitHub Actions](#cicd-with-github-actions)
7. [Distribution Checklist](#distribution-checklist)

## Build Process

### Frontend Build

The frontend build compiles TypeScript/React code into a single JavaScript bundle.

**Build command:**
```bash
pnpm run build
```

**What happens:**

1. **Rollup** reads `src/index.tsx`
2. **TypeScript** compiles .tsx → .js
3. **Dependencies** bundled (except React, which is external)
4. **Output** written to `dist/index.js`

**rollup.config.js:**
```javascript
import commonjs from '@rollup/plugin-commonjs';
import resolve from '@rollup/plugin-node-resolve';
import typescript from '@rollup/plugin-typescript';
import replace from '@rollup/plugin-replace';

export default {
  input: 'src/index.tsx',
  output: {
    file: 'dist/index.js',
    format: 'esm',          // ES module format
    exports: 'default',     // Default export
  },
  external: ['react', 'react-dom'],  // Use Steam's React
  plugins: [
    replace({
      'process.env.NODE_ENV': JSON.stringify('production'),
      preventAssignment: true,
    }),
    resolve({
      browser: true,
    }),
    commonjs(),
    typescript({
      tsconfig: './tsconfig.json',
    }),
  ],
};
```

### Backend (No Build Required)

Python doesn't require compilation:

- **main.py** is executed directly by the plugin subprocess
- **Dependencies** must be installed on the target system or bundled

### Watch Mode

Automatically rebuild on file changes:

```bash
pnpm run watch
```

**Use for:**
- Rapid development
- Testing changes instantly (with hot reload enabled in Decky)

## Local Testing

### On Development Machine

**1. Build plugin:**
```bash
pnpm run build
```

**2. Copy to Steam Deck:**

```bash
# Via rsync (recommended)
rsync -av --exclude node_modules . deck@steamdeck:~/homebrew/plugins/my-plugin/

# Or via scp
scp -r dist/ plugin.json main.py deck@steamdeck:~/homebrew/plugins/my-plugin/
```

**3. Reload plugin:**
- Open Quick Access
- Navigate to Decky settings
- Find your plugin
- Click "Reload"

### SSH Access to Steam Deck

**Enable SSH:**
```bash
# On Steam Deck
passwd  # Set password for 'deck' user
sudo systemctl enable sshd
sudo systemctl start sshd
```

**Connect from dev machine:**
```bash
ssh deck@steamdeck
# Or use IP address
ssh deck@192.168.1.XXX
```

### Automated Deployment Script

**deploy.sh:**
```bash
#!/bin/bash
set -e

PLUGIN_NAME="my-plugin"
DECK_HOST="deck@steamdeck"
DECK_PATH="~/homebrew/plugins/$PLUGIN_NAME"

echo "Building plugin..."
pnpm run build

echo "Deploying to Steam Deck..."
rsync -av --exclude node_modules --exclude .git --exclude src . "$DECK_HOST:$DECK_PATH/"

echo "Reloading plugin..."
ssh "$DECK_HOST" "curl -X POST http://127.0.0.1:1337/reload_plugin?name=$PLUGIN_NAME"

echo "Done!"
```

Make executable:
```bash
chmod +x deploy.sh
./deploy.sh
```

### Testing Checklist

Before distributing:

- [ ] Test all UI components
- [ ] Test all backend methods
- [ ] Test error handling
- [ ] Test on Steam Deck hardware
- [ ] Test with gamepad navigation
- [ ] Test plugin load/unload
- [ ] Test plugin update
- [ ] Check logs for errors
- [ ] Verify settings persistence
- [ ] Test edge cases

## Packaging for Distribution

### Required Files

**Minimal plugin structure:**
```
my-plugin/
├── plugin.json          # REQUIRED
├── package.json         # REQUIRED (if frontend)
├── main.py              # Optional (backend)
├── dist/
│   └── index.js         # Optional (frontend)
├── README.md            # Recommended
├── LICENSE              # Recommended
└── .gitignore           # Recommended
```

### plugin.json

```json
{
  "name": "My Plugin",
  "author": "Your Name",
  "flags": [],
  "api_version": 1
}
```

### package.json

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "type": "module",
  "description": "Brief description of your plugin",
  "author": "Your Name",
  "license": "GPL-2.0-only",
  "repository": {
    "type": "git",
    "url": "https://github.com/yourusername/my-plugin"
  }
}
```

### README.md

Include:

```markdown
# My Plugin

Brief description of what your plugin does.

## Features

- Feature 1
- Feature 2
- Feature 3

## Installation

Install via the Decky Plugin Store:
1. Open Quick Access
2. Navigate to Decky Store
3. Search for "My Plugin"
4. Click Install

## Usage

1. Step 1
2. Step 2

## Configuration

Describe any settings or configuration options.

## Known Issues

- Issue 1
- Issue 2

## Contributing

Link to contribution guidelines.

## License

GPL-2.0
```

### .gitignore

```
node_modules/
dist/
*.log
.DS_Store
*.swp
.vscode/
```

### Creating a Release

**GitHub Release:**

1. **Tag version:**
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

2. **Create release on GitHub:**
   - Go to Releases
   - Click "Draft a new release"
   - Select tag v1.0.0
   - Add release notes
   - Attach files (optional)

3. **Release artifact:**

The plugin store downloads from your repository. Ensure:
- `dist/index.js` is committed (or build in CI)
- All required files are in the repository

## Publishing to Plugin Store

### Decky Plugin Database

**Repository:** [SteamDeckHomebrew/decky-plugin-database](https://github.com/SteamDeckHomebrew/decky-plugin-database)

### Submission Process

**1. Fork the database repository:**
```bash
git clone https://github.com/SteamDeckHomebrew/decky-plugin-database
cd decky-plugin-database
```

**2. Add your plugin:**

Create `plugins/my-plugin.json`:

```json
{
  "name": "My Plugin",
  "author": "Your Name",
  "description": "Brief description of your plugin",
  "tags": [
    "utility",
    "system"
  ],
  "image": "https://example.com/screenshot.png",
  "source": "https://github.com/yourusername/my-plugin",
  "versions": [
    {
      "name": "1.0.0",
      "hash": "sha256:abc123...",
      "artifact": "https://github.com/yourusername/my-plugin/archive/refs/tags/v1.0.0.zip"
    }
  ]
}
```

**3. Generate hash:**

```bash
# Download your release artifact
wget https://github.com/yourusername/my-plugin/archive/refs/tags/v1.0.0.zip

# Generate SHA256 hash
sha256sum v1.0.0.zip
```

**4. Submit pull request:**

```bash
git checkout -b add-my-plugin
git add plugins/my-plugin.json
git commit -m "Add My Plugin v1.0.0"
git push origin add-my-plugin
```

Then create a pull request on GitHub.

**5. Wait for review:**

Maintainers will review your plugin for:
- Code quality
- Security
- Functionality
- Proper metadata

### Plugin Store Guidelines

**Requirements:**
- [ ] Plugin must work on Steam Deck
- [ ] No malicious code
- [ ] Clear description
- [ ] Proper versioning
- [ ] License file
- [ ] README with usage instructions
- [ ] No bundled copyrighted content

**Best Practices:**
- Use semantic versioning (semver)
- Include screenshot or demo
- Document all features
- Test thoroughly
- Respond to user issues

## Versioning

### Semantic Versioning

Use **semver** (MAJOR.MINOR.PATCH):

```
1.2.3
│ │ │
│ │ └─ Patch: Bug fixes
│ └─── Minor: New features (backward compatible)
└───── Major: Breaking changes
```

**Examples:**

- `1.0.0` → `1.0.1`: Bug fix
- `1.0.1` → `1.1.0`: New feature
- `1.1.0` → `2.0.0`: Breaking change

### Updating Version

**package.json:**
```json
{
  "version": "1.2.3"
}
```

**Git tag:**
```bash
git tag v1.2.3
git push origin v1.2.3
```

### Version in Code

Access version at runtime:

**Frontend:**
```tsx
import packageJson from '../package.json';

console.log('Version:', packageJson.version);
```

**Backend:**
```python
import os
import json
import decky

def get_plugin_version():
    package_json = os.path.join(decky.DECKY_PLUGIN_DIR, "package.json")
    with open(package_json) as f:
        data = json.load(f)
        return data.get("version", "unknown")
```

## CI/CD with GitHub Actions

### Automated Build and Release

**.github/workflows/build.yml:**

```yaml
name: Build and Release

on:
  push:
    tags:
      - 'v*'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install pnpm
        run: npm install -g pnpm

      - name: Install dependencies
        run: pnpm install

      - name: Build plugin
        run: pnpm run build

      - name: Create release artifact
        run: |
          mkdir -p release
          cp -r dist plugin.json package.json main.py README.md LICENSE release/
          cd release
          zip -r ../my-plugin-${{ github.ref_name }}.zip .

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v1
        with:
          files: my-plugin-${{ github.ref_name }}.zip
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Automated Testing

**.github/workflows/test.yml:**

```yaml
name: Test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install pnpm
        run: npm install -g pnpm

      - name: Install dependencies
        run: pnpm install

      - name: Type check
        run: pnpm run typecheck

      - name: Lint
        run: pnpm run lint

      - name: Build
        run: pnpm run build
```

## Distribution Checklist

### Pre-Release

- [ ] Increment version in `package.json`
- [ ] Update CHANGELOG.md
- [ ] Test on Steam Deck
- [ ] Test on Desktop Linux (if applicable)
- [ ] Review all documentation
- [ ] Check for security issues
- [ ] Verify all dependencies are listed
- [ ] Test upgrade from previous version
- [ ] Create git tag

### Release

- [ ] Push tag to GitHub
- [ ] Create GitHub release
- [ ] Generate release notes
- [ ] Submit to plugin store (if first release)
- [ ] Update plugin store entry (if update)

### Post-Release

- [ ] Monitor for bug reports
- [ ] Respond to user feedback
- [ ] Update documentation if needed
- [ ] Plan next release

## Common Issues

### Build Fails

**Problem:** TypeScript errors

**Solution:**
```bash
pnpm run typecheck
# Fix errors, then
pnpm run build
```

### Plugin Not Loading

**Problem:** Missing files

**Check:**
```bash
# Verify required files exist
ls -la ~/homebrew/plugins/my-plugin/
# Should have: plugin.json, dist/index.js (if frontend), main.py (if backend)
```

### Version Mismatch

**Problem:** Old version showing in UI

**Solution:**
- Clear browser cache (restart Steam)
- Ensure `package.json` version updated
- Reload plugin from Decky settings

## Summary

Building and distributing a plugin involves:

1. **Build** frontend with Rollup
2. **Test** locally on Steam Deck
3. **Package** with required files
4. **Version** following semver
5. **Release** via GitHub
6. **Submit** to Decky Plugin Store
7. **Maintain** and respond to users

Follow this workflow for a smooth distribution process!
