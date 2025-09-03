# Development Environment Setup

## Prerequisites

### Required Software
- **Node.js** (v20 or later) - [Download here](https://nodejs.org/)
- **Rust** (latest stable) - [Install via rustup](https://rustup.rs/)
- **Tauri CLI** - Installed automatically via npm

### Platform-Specific Requirements

#### macOS
- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew** (recommended): `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

#### Windows
- **Microsoft Visual Studio C++ Build Tools** or **Visual Studio Community**
- **Git for Windows**
- **Windows 10/11 SDK**

#### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install libwebkit2gtk-4.1-dev \
  build-essential \
  curl \
  wget \
  libssl-dev \
  libgtk-3-dev \
  libayatana-appindicator3-dev \
  librsvg2-dev
```

#### Linux (Fedora/RHEL/CentOS)
```bash
sudo dnf install webkit2gtk3-devel.x86_64 \
  openssl-devel \
  curl \
  wget \
  libappindicator-gtk3 \
  librsvg2-devel
```

## Quick Start

### 1. Clone and Setup
```bash
git clone <repository-url>
cd mcp-client
npm install
```

### 2. Development Server
```bash
npm run dev
# This starts both the Vite dev server and Tauri app
```

### 3. Build for Production
```bash
npm run build
npm run tauri build
```

## Project Structure

```
mcp-client/
├── src/                    # React frontend source
│   ├── components/         # React components
│   ├── hooks/             # Custom React hooks
│   ├── services/          # API and service layers
│   └── types/             # TypeScript type definitions
├── src-tauri/             # Rust backend source
│   ├── src/
│   │   ├── main.rs        # Entry point
│   │   └── lib.rs         # Library code
│   ├── Cargo.toml         # Rust dependencies
│   └── tauri.conf.json    # Tauri configuration
├── public/                # Static assets
└── dist/                  # Built frontend (generated)
```

## Package Versions

**Important**: Keep NPM and Rust package versions synchronized:

### Current Versions (Stable)
- **Tauri Core**: `2.4.1`
- **Tauri Build**: `2.4.1`
- **Tauri Plugins**: `2.4.x`
- **@tauri-apps/api**: `2.4.x`
- **@tauri-apps/cli**: `2.4.x`

### Upgrading Versions
When upgrading Tauri:
1. Update `src-tauri/Cargo.toml` dependencies
2. Update `package.json` Tauri-related packages to matching versions
3. Test development server: `npm run dev`

## Available Scripts

### Frontend (Vite/React)
- `npm run dev` - Start Vite development server
- `npm run build` - Build frontend for production
- `npm run preview` - Preview production build

### Tauri (Desktop App)
- `npm run tauri dev` - Start Tauri development app
- `npm run tauri build` - Build native app for current platform
- `npm run tauri info` - Show environment info

## Development Workflow

### 1. Frontend Development
```bash
npm run dev
# Visit http://localhost:1420 for web-only development
```

### 2. Desktop App Development
```bash
npm run tauri dev
# Opens native desktop window
```

### 3. Building for Distribution
```bash
npm run tauri build
# Creates platform-specific installers in src-tauri/target/release/bundle/
```

## IDE Setup

### Visual Studio Code (Recommended)
Install these extensions:
- **Tauri** - Official Tauri support
- **Rust-Analyzer** - Rust language server
- **ES7+ React/Redux/React-Native snippets** - React development
- **TypeScript Hero** - TypeScript support

### Configuration
The project includes `.vscode/` configuration for:
- Debug configurations
- Recommended extensions
- Workspace settings

## Troubleshooting

### Common Issues

#### Version Mismatch Errors
```
Error: Found version mismatched Tauri packages
```
**Solution**: Ensure NPM and Rust package versions match (major.minor must be identical)

#### Build Failures on macOS
```
Error: failed to bundle project
```
**Solution**: Install Xcode Command Line Tools: `xcode-select --install`

#### Build Failures on Linux
```
Error: Package webkit2gtk-4.0 was not found
```
**Solution**: Install WebKit development packages (see platform-specific requirements above)

#### Rust Compilation Errors
```
Error: could not compile `tauri`
```
**Solution**: 
1. Update Rust: `rustup update`
2. Clear cargo cache: `cargo clean`
3. Rebuild: `npm run tauri build`

### Performance Tips

#### Faster Development Builds
- Use `npm run dev` for frontend-only testing when possible
- Enable incremental compilation in `.cargo/config.toml`
- Use `cargo check` for faster syntax checking

#### Reducing Bundle Size
- Enable `"bundle": { "active": true, "targets": ["app"] }` for specific platforms
- Use release mode: `npm run tauri build`
- Optimize dependencies in `Cargo.toml`

## Environment Variables

Create `.env` file for development configuration:
```bash
# API Configuration
VITE_OPENAI_API_URL=https://api.openai.com/v1
VITE_ANTHROPIC_API_URL=https://api.anthropic.com/v1

# Development Settings
VITE_DEV_MODE=true
VITE_LOG_LEVEL=debug
```

## Testing

### Unit Tests (Frontend)
```bash
npm run test
```

### Integration Tests (Tauri)
```bash
cargo test --manifest-path=src-tauri/Cargo.toml
```

## Debugging

### Frontend Debugging
- Use browser DevTools in development
- React DevTools extension
- Console logging with `console.log()`

### Rust/Tauri Debugging
- Add `println!()` statements
- Use `#[cfg(debug_assertions)]` for debug-only code
- Enable debug logs in `tauri.conf.json`

## Next Steps

After successful setup:
1. **Verify installation**: `npm run tauri dev` should open a working desktop app
2. **Explore codebase**: Start with `src/App.tsx` and `src-tauri/src/main.rs`
3. **Read documentation**: [Tauri Documentation](https://tauri.app/)
4. **Join community**: [Tauri Discord](https://discord.com/invite/tauri)