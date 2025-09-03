# Installer Configuration Guide

## Overview

This document explains the installer configurations for the MCP Chat Client across all supported platforms. The configurations are defined in `src-tauri/tauri.conf.json` and produce one-click installers for each platform.

## Platform-Specific Installers

### macOS Installers

#### DMG (Disk Image) - Primary Distribution Method
```json
{
  "bundle": {
    "macOS": {
      "minimumSystemVersion": "10.15"
    }
  }
}
```

**Features:**
- Drag-and-drop installation to Applications folder
- Custom DMG background and layout (configurable)
- Works on macOS 10.15 (Catalina) and later
- Universal binary support (Intel + Apple Silicon)

**Installation Flow:**
1. User downloads `.dmg` file
2. Double-clicks to mount disk image  
3. Drags app to Applications folder
4. Ejects disk image
5. Launches app from Applications

**File Output:** `src-tauri/target/[arch]/release/bundle/dmg/MCP Chat Client_0.1.0_[arch].dmg`

### Windows Installers

#### MSI (Microsoft Installer) - Primary Distribution Method
```json
{
  "bundle": {
    "windows": {
      "certificateThumbprint": null,
      "digestAlgorithm": "sha256", 
      "timestampUrl": "",
      "webviewInstallMode": {
        "type": "downloadBootstrapper"
      }
    }
  }
}
```

**Features:**
- Standard Windows installer experience
- Registry integration for uninstall
- Start menu shortcuts
- System-wide or per-user installation options
- WebView2 runtime auto-download if needed

**Installation Flow:**
1. User downloads `.msi` file
2. Double-clicks to start installer wizard
3. Follows installation prompts
4. App installs to Program Files or user directory
5. Creates desktop/start menu shortcuts

**File Output:** `src-tauri/target/release/bundle/msi/MCP Chat Client_0.1.0_x64_en-US.msi`

#### NSIS Installer - Alternative Option
**Features:**
- Smaller installer size
- More customizable installation UI
- Custom installation pages possible

**File Output:** `src-tauri/target/release/bundle/nsis/MCP Chat Client_0.1.0_x64-setup.exe`

### Linux Installers

#### AppImage - Universal Linux Distribution
```json
{
  "bundle": {
    "linux": {
      "deb": {
        "depends": [
          "libwebkit2gtk-4.0-37",
          "libgtk-3-0", 
          "libayatana-appindicator3-1"
        ]
      }
    }
  }
}
```

**Features:**
- Runs on any Linux distribution
- No installation required - just make executable and run
- Self-contained with all dependencies
- Desktop integration available but optional

**Installation Flow:**
1. User downloads `.AppImage` file
2. Makes file executable: `chmod +x MCP_Chat_Client-0.1.0-x86_64.AppImage`
3. Double-clicks to run immediately
4. Optional: Integrates with desktop via AppImageLauncher

**File Output:** `src-tauri/target/release/bundle/appimage/mcp-chat-client_0.1.0_amd64.AppImage`

#### DEB Package - Debian/Ubuntu
**Features:**
- Native package management integration
- Automatic dependency resolution
- System-wide installation with proper permissions
- Easy updates through package manager

**Installation Flow:**
1. User downloads `.deb` file
2. Double-clicks to open Software Center, or
3. Command line: `sudo dpkg -i mcp-chat-client_0.1.0_amd64.deb`
4. Dependencies auto-installed if available
5. App available in applications menu

**File Output:** `src-tauri/target/release/bundle/deb/mcp-chat-client_0.1.0_amd64.deb`

#### RPM Package - Red Hat/Fedora/SUSE
```json
{
  "bundle": {
    "linux": {
      "rpm": {
        "depends": [
          "webkit2gtk3",
          "gtk3",
          "libappindicator-gtk3"
        ]
      }
    }
  }
}
```

**Features:**
- Native RPM package management
- Automatic dependency resolution
- System integration and file associations

**Installation Flow:**
1. User downloads `.rpm` file
2. Command line: `sudo rpm -i mcp-chat-client_0.1.0_x86_64.rpm`
3. Or via package manager GUI
4. App available in applications menu

**File Output:** `src-tauri/target/release/bundle/rpm/mcp-chat-client-0.1.0-1.x86_64.rpm`

## One-Click Installation Features

### Security and Trust

#### macOS
- **Gatekeeper Integration**: Code-signed apps bypass security warnings
- **Notarization**: Apple's malware scanning ensures safety
- **Quarantine Handling**: Proper attributes set for smooth first launch

#### Windows  
- **SmartScreen Integration**: Code signing prevents "Unknown Publisher" warnings
- **UAC Handling**: MSI installers handle elevation properly
- **Windows Defender**: Code signing establishes trust with antivirus

#### Linux
- **Package Signatures**: GPG-signed packages for repository trust
- **Dependency Management**: Automatic resolution of system dependencies
- **Desktop Standards**: Proper .desktop file integration

### Installation Experience

#### Minimal User Interaction
- **macOS**: Single drag-and-drop operation
- **Windows**: Standard installer wizard with sensible defaults
- **Linux**: 
  - AppImage: Make executable and run
  - Packages: Single command or double-click installation

#### Automatic Configuration
- Desktop shortcuts created automatically
- File associations registered
- System integration (taskbar, dock, menu)
- Proper permissions and security contexts

### Post-Installation

#### Auto-Updates (Future Enhancement)
```json
{
  "plugins": {
    "updater": {
      "active": true,
      "endpoints": [
        "https://releases.myapp.com/{{target}}/{{current_version}}"
      ],
      "dialog": true,
      "pubkey": "your-public-key-here"
    }
  }
}
```

## Build Outputs

### Directory Structure
```
src-tauri/target/
├── release/bundle/
│   ├── dmg/              # macOS disk images
│   ├── msi/              # Windows MSI installers  
│   ├── nsis/             # Windows NSIS installers
│   ├── deb/              # Debian packages
│   ├── rpm/              # RPM packages
│   └── appimage/         # AppImage binaries
└── [arch]/release/bundle/ # Architecture-specific builds
```

### File Naming Convention
- **macOS**: `MCP Chat Client_0.1.0_universal.dmg`
- **Windows**: `MCP Chat Client_0.1.0_x64_en-US.msi`
- **Linux DEB**: `mcp-chat-client_0.1.0_amd64.deb`
- **Linux RPM**: `mcp-chat-client-0.1.0-1.x86_64.rpm` 
- **AppImage**: `mcp-chat-client_0.1.0_amd64.AppImage`

## Customization Options

### App Metadata
- Product name, version, and description
- Publisher information and copyright
- Category and classification
- Icon sets for all resolutions

### Installer Behavior
- Installation directory preferences
- Shortcut creation options
- File association registration
- Service installation (if needed)

### Platform-Specific Customizations

#### macOS DMG Customization
- Custom background image
- Window size and position
- Icon positioning and aliases
- License agreement display

#### Windows MSI Customization
- Installation dialogs and flow
- Feature selection options
- Registry entries and file associations
- Service installation and configuration

#### Linux Package Customization
- Desktop file entries and categories
- MIME type associations
- System service integration
- Package dependencies and conflicts

## Testing Installation

### Pre-Release Testing
1. **Build all platform installers**: `npm run tauri build`
2. **Test on clean VMs**: Verify installation on fresh systems
3. **Check signatures**: Ensure code signing works correctly
4. **Validate shortcuts**: Confirm desktop/menu integration
5. **Test uninstallation**: Ensure clean removal process

### Automated Testing (CI/CD)
```yaml
- name: Test Installation (macOS)
  run: |
    hdiutil attach target/release/bundle/dmg/*.dmg
    cp -r "/Volumes/MCP Chat Client/MCP Chat Client.app" /Applications/
    hdiutil detach "/Volumes/MCP Chat Client"
    /Applications/MCP\ Chat\ Client.app/Contents/MacOS/mcp-chat-client --version

- name: Test Installation (Windows)  
  run: |
    msiexec /i target/release/bundle/msi/*.msi /quiet
    & "C:\Program Files\MCP Chat Client\mcp-chat-client.exe" --version
```

## Distribution Strategy

### Release Process
1. **Build signed installers** for all platforms
2. **Upload to GitHub Releases** with automated workflow
3. **Generate checksums** for integrity verification
4. **Update documentation** with download links
5. **Announce release** through appropriate channels

### Download Page Setup
- Platform detection and automatic recommendations
- Clear installation instructions for each platform
- System requirements and compatibility information
- Troubleshooting guides and FAQ section

### Future Enhancements
- **Package repositories**: Submit to official Linux repos
- **App stores**: Consider Mac App Store and Microsoft Store
- **Homebrew cask**: macOS package manager integration
- **Chocolatey**: Windows package manager support
- **Snap packages**: Universal Linux package format

## Troubleshooting Common Issues

### macOS
- **"Cannot be opened"**: Code signing or notarization issue
- **Gatekeeper blocked**: Right-click → Open for first launch
- **Permissions errors**: Check system security settings

### Windows
- **SmartScreen warning**: Code signing certificate needed
- **Installation fails**: Run as administrator or check Windows version
- **WebView2 errors**: Internet required for runtime download

### Linux
- **Missing dependencies**: Install webkit2gtk and gtk3 development packages
- **AppImage won't run**: Check executable permissions and fuse support
- **Package conflicts**: Resolve with package manager dependency tools

## Maintenance and Updates

### Regular Tasks
- **Monitor installer success rates** through analytics
- **Update code signing certificates** before expiration
- **Test installations** on new OS versions
- **Gather user feedback** on installation experience
- **Update dependency requirements** as needed

### Version Management
- **Semantic versioning**: Major.Minor.Patch format
- **Release notes**: Clear changelog for each version
- **Deprecation notices**: Advance warning for breaking changes
- **Rollback procedures**: Quick reversion for problematic releases