# MCP Chat Client

A lightweight desktop chat client that connects to multiple LLM providers and supports MCP (Model Context Protocol) servers with OAuth authentication.

## Features

- 🚀 **Cross-platform desktop app** - Windows, macOS, and Linux support
- 🤖 **Multiple LLM providers** - OpenAI, Anthropic, Google, and more
- 🔌 **MCP protocol support** - Connect to MCP servers with OAuth flows
- ⚡ **Lightweight** - Built with Tauri for minimal resource usage
- 🎨 **Modern UI** - React + TypeScript frontend
- 🔒 **Secure** - OS-level credential storage and secure authentication

## Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

For detailed setup instructions, see [DEVELOPMENT_SETUP.md](./DEVELOPMENT_SETUP.md).

## Project Documentation

- **[Implementation Plan](./IMPLEMENTATION_PLAN.md)** - Complete development roadmap and technical specifications
- **[Development Setup](./DEVELOPMENT_SETUP.md)** - Environment setup and development workflow
- **[Architecture Overview](#architecture)** - System design and component structure

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Tauri Core     │    │   External      │
│   (React/TS)    │◄──►│   (Rust)         │◄──►│   Services      │
│                 │    │                  │    │                 │
│ • Chat UI       │    │ • LLM Providers  │    │ • OpenAI API    │
│ • Settings      │    │ • MCP Client     │    │ • Anthropic API │
│ • Auth Flows    │    │ • OAuth Handler  │    │ • MCP Servers   │
│ • File Mgmt     │    │ • Secure Storage │    │ • OAuth Providers│
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## Technology Stack

- **Frontend**: React 19 + TypeScript + Vite
- **Backend**: Rust + Tauri 2.4
- **Desktop**: Native cross-platform applications
- **Build**: Automated CI/CD with code signing

## Development Status

🚧 **Phase 1: Foundation Setup** - ✅ Complete
- [x] Tauri project initialization
- [x] Development environment documentation
- [ ] Cross-platform build configuration
- [ ] Code signing setup
- [ ] Basic installer configuration

📋 **Next Phase**: LLM Provider Infrastructure

## Recommended IDE Setup

- [VS Code](https://code.visualstudio.com/) + [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) + [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)
