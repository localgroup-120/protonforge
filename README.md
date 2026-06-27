[README.md](https://github.com/user-attachments/files/29403748/README.md)
# protonforge
Windows &amp; Android App Manager for Linux
# ProtonForge

A production-ready Linux desktop application for managing Windows and Android applications via Wine, Proton, and Waydroid.

Built with **Electron.js**, **Node.js ES Modules**, **SQLite**, and **CSS3**.

---

## Features

### Windows Support
- Import `.exe` and `.msi` files with drag-and-drop
- Wine and Proton integration with isolated prefixes
- DXVK, VKD3D-Proton, ESync, FSync, Vulkan, OpenGL support
- Prefix backup, restore, and deletion
- Desktop shortcut creation

### Android Support
- Import `.apk` files
- Waydroid container management (start / stop / restart)
- Container backup and restore
- One-click APK install and launch

### Game / App Library
- Unified library for Windows and Android apps
- Cover artwork, favorites, categories
- Compatibility ratings (Platinum / Gold / Silver / Bronze / Borked)
- Launch options and environment variable overrides
- Performance history per app

### System Monitor
- Real-time CPU, RAM, Swap, GPU, VRAM, Temperature
- Disk, Network, and Power / Battery monitoring
- Configurable alert thresholds

### Storage Management
- Cache and temp file cleanup
- Orphaned prefix detection and removal
- Per-disk usage visualization with low-disk warnings

### Dependency Management
- Auto-detects Ubuntu, Debian, Linux Mint, Fedora, Arch, Manjaro
- Checks Wine, Waydroid, Vulkan, Mesa, sensors, aapt, MangoHud
- Generates distro-appropriate install commands

---

## Quick Start

### 1. Install system dependencies
```bash
bash scripts/install-deps.sh
```

### 2. Install Node.js packages
```bash
npm install
```

### 3. Run in development mode
```bash
npm run dev
```

### 4. Run tests
```bash
npm test
```

### 5. Build distributable
```bash
# AppImage (universal)
npm run build:appimage

# Debian/Ubuntu .deb
npm run build:deb

# Fedora/RHEL .rpm
npm run build:rpm

# Or use the build script
bash scripts/build.sh appimage
```

---

## Project Structure

```
protonforge/
├── src/
│   ├── main/                  # Electron main process
│   │   ├── main.mjs           # Entry point, app lifecycle
│   │   ├── database.mjs       # SQLite service (better-sqlite3)
│   │   ├── wine-service.mjs   # Wine/Proton prefix & app management
│   │   ├── waydroid-service.mjs  # Android container management
│   │   ├── system-monitor.mjs # CPU/RAM/GPU/disk/power monitoring
│   │   ├── storage-manager.mjs   # Cache cleanup & disk analysis
│   │   ├── dependency-manager.mjs # Distro detection & dep checking
│   │   ├── library-service.mjs   # Unified app library & metadata
│   │   ├── shortcut-service.mjs  # Desktop shortcut creation
│   │   └── ipc-handlers.mjs      # IPC bridge registration
│   ├── preload/
│   │   └── preload.mjs        # Secure contextBridge API
│   └── renderer/
│       ├── index.html         # Main UI entry point
│       ├── styles/main.css    # Dark theme stylesheet
│       └── scripts/
│           ├── app.mjs        # Renderer bootstrap
│           ├── notifications.mjs  # Toast notifications
│           └── views/         # Per-view UI modules
│               ├── library.mjs
│               ├── prefixes.mjs
│               ├── android.mjs
│               ├── monitor.mjs    # (also contains StorageView, SettingsView)
├── tests/
│   ├── services.test.mjs      # Jest test suite
│   └── __mocks__/electron.mjs # Electron mock for tests
├── scripts/
│   ├── install-deps.sh        # System dependency installer
│   └── build.sh               # Build helper script
├── assets/icons/              # Application icons
├── package.json
└── jest.config.mjs
```

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Desktop framework | Electron 29 |
| Runtime | Node.js 20+ with ES Modules |
| Database | SQLite via better-sqlite3 |
| UI | HTML5 + CSS3 (no framework) |
| Wine layer | Wine / Proton / Proton-GE |
| Android | Waydroid |
| GPU | DXVK, VKD3D-Proton, Vulkan, OpenGL |
| Build | electron-builder |
| Tests | Jest |

---

## Supported Distributions

| Distribution | Package Manager | Status |
|-------------|-----------------|--------|
| Ubuntu 20.04+ | apt | ✅ Supported |
| Debian 11+ | apt | ✅ Supported |
| Linux Mint 20+ | apt | ✅ Supported |
| Fedora 37+ | dnf | ✅ Supported |
| Arch Linux | pacman | ✅ Supported |
| Manjaro | pacman | ✅ Supported |
| openSUSE | zypper | ✅ Supported |

---

## License

GPL-3.0 — see [LICENSE](LICENSE) for details.
