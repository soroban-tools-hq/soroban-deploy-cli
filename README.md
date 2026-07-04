# 🚀 soroban-deploy-cli

> A powerful CLI tool for automating Soroban smart contract deployment, upgrades, and management on the Stellar blockchain.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://www.typescriptlang.org/)
[![Stellar](https://img.shields.io/badge/Stellar-Soroban-black)](https://stellar.org/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## What is soroban-deploy-cli?

`soroban-deploy-cli` is an open-source command-line tool that automates the full lifecycle of Soroban smart contract development on Stellar. Instead of manually running complex Stellar CLI commands for every deployment, upgrade, and invocation, developers use simple, memorable commands that handle everything automatically.

It supports project scaffolding, contract compilation, testnet and mainnet deployment, contract upgrades, function invocation, event streaming, and multi-environment configuration — all from a single CLI tool.

---

## Why soroban-deploy-cli?

Soroban developers currently face these pain points:

- ❌ Long, complex Stellar CLI commands with many flags
- ❌ No standard project structure for Soroban contracts
- ❌ Manual WASM compilation and optimization steps
- ❌ No easy way to manage multiple environments (testnet/mainnet)
- ❌ No built-in deployment history or rollback support
- ❌ Repetitive boilerplate for every new contract project

`soroban-deploy-cli` solves all of these with a simple, memorable command interface.

---

## Commands

```bash
# Scaffold a new Soroban contract project
soroban-deploy init my-contract

# Build and optimize WASM
soroban-deploy build

# Deploy to testnet
soroban-deploy push --network testnet

# Deploy to mainnet
soroban-deploy push --network mainnet

# Invoke a contract function
soroban-deploy invoke --fn transfer --args '["GABC...", "GXYZ...", "1000"]'

# Upgrade an existing contract
soroban-deploy upgrade --contract-id CXYZ...

# Stream contract events in real time
soroban-deploy logs --contract-id CXYZ...

# Show deployment history
soroban-deploy history

# Rollback to previous contract version
soroban-deploy rollback --version 2
```

---

## Features

- 🏗️ **Project scaffolding** — Generate a complete Soroban project structure with one command
- 🔨 **Build automation** — Compile and optimize WASM with cargo build flags handled automatically
- 🚀 **One-command deployment** — Deploy contracts to testnet or mainnet with a single command
- ⬆️ **Contract upgrades** — Upgrade existing deployed contracts to new WASM versions
- 📞 **Function invocation** — Call contract functions directly from CLI with JSON argument support
- 📡 **Event streaming** — Stream real-time contract events to your terminal
- 📜 **Deployment history** — Track all deployments with timestamps, contract IDs, and WASM hashes
- ⏪ **Rollback support** — Roll back to any previous contract version
- 🌍 **Multi-environment** — Manage testnet, mainnet, and custom network configurations
- 🔐 **Key management** — Securely manage multiple Stellar keypairs for different environments
- 📋 **Config files** — Project-level `soroban.config.json` for reproducible deployments
- 🧪 **Dry run mode** — Simulate deployments without submitting to the network

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | TypeScript 5 |
| Runtime | Node.js v18+ |
| CLI Framework | Commander.js |
| Blockchain | Stellar SDK + Soroban RPC |
| Config | JSON + dotenv |
| Testing | Jest |
| Build | esbuild |

---

## Project Structure

```
soroban-deploy-cli/
├── src/
│   ├── commands/
│   │   ├── init.ts          # Project scaffolding
│   │   ├── build.ts         # WASM compilation
│   │   ├── push.ts          # Contract deployment
│   │   ├── invoke.ts        # Function invocation
│   │   ├── upgrade.ts       # Contract upgrades
│   │   ├── logs.ts          # Event streaming
│   │   ├── history.ts       # Deployment history
│   │   └── rollback.ts      # Version rollback
│   ├── lib/
│   │   ├── soroban.ts       # Soroban RPC client
│   │   ├── keystore.ts      # Keypair management
│   │   ├── config.ts        # Config file handler
│   │   └── logger.ts        # CLI output formatter
│   ├── templates/           # Project scaffolding templates
│   └── index.ts             # CLI entry point
├── test/
├── CONTRIBUTING.md
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js v18+
- Rust (for building Soroban contracts)
- A Stellar testnet account

### Installation

```bash
npm install -g soroban-deploy-cli
```

### Quick Start

```bash
# Create a new project
soroban-deploy init my-token-contract
cd my-token-contract

# Build the contract
soroban-deploy build

# Deploy to testnet
soroban-deploy push --network testnet
```

### Configuration

Create a `soroban.config.json` in your project root:

```json
{
  "networks": {
    "testnet": {
      "rpcUrl": "https://soroban-testnet.stellar.org",
      "passphrase": "Test SDF Network ; September 2015"
    },
    "mainnet": {
      "rpcUrl": "https://soroban-mainnet.stellar.org",
      "passphrase": "Public Global Stellar Network ; September 2015"
    }
  },
  "defaultNetwork": "testnet",
  "contractName": "my-token-contract"
}
```

---

## Roadmap

### v0.1.0 — Core CLI
- [x] Project setup and CLI framework
- [ ] `init` command — project scaffolding
- [ ] `build` command — WASM compilation
- [ ] `push` command — contract deployment

### v0.2.0 — Contract Management
- [ ] `invoke` command — function invocation
- [ ] `upgrade` command — contract upgrades
- [ ] `history` command — deployment history

### v0.3.0 — Developer Experience
- [ ] `logs` command — event streaming
- [ ] `rollback` command — version rollback
- [ ] `dry-run` mode — simulate deployments

### v0.4.0 — Advanced Features
- [ ] Multi-contract project support
- [ ] CI/CD integration guide
- [ ] GitHub Actions workflow templates
- [ ] Key management improvements

---

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

Look for issues tagged [`good first issue`](https://github.com/soroban-tools-hq/soroban-deploy-cli/issues?q=label%3A%22good+first+issue%22) to get started.

---

## Community

- 💬 [GitHub Discussions](https://github.com/soroban-tools-hq/soroban-deploy-cli/discussions)
- 🐛 [Issues](https://github.com/soroban-tools-hq/soroban-deploy-cli/issues)
- 🐦 [Twitter](https://twitter.com/Engrukayat)

---

## License

MIT © [soroban-tools-hq](https://github.com/soroban-tools-hq)

---

<p align="center">Built with ❤️ for the Soroban and Stellar ecosystem</p>
