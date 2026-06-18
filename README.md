# Exavolt Chain ⚡

> The DePIN Layer-1 Blockchain | Chain ID 188188

[![Chain Status](https://img.shields.io/badge/Status-Live-brightgreen)](https://explorer.exavolt.io)
[![Chain ID](https://img.shields.io/badge/Chain%20ID-188188-blue)](https://exavolt.io)
[![Token](https://img.shields.io/badge/Token-EXVT-cyan)](https://exavolt.io)
[![License](https://img.shields.io/badge/License-BSL%201.1-orange)](LICENSE)

## Overview

Exavolt is a high-performance Layer-1 blockchain engineered for **Decentralized Physical Infrastructure Networks (DePIN)**. Built on Tendermint BFT consensus with full EVM compatibility — engineered for machines that earn.

## Network Information

| Parameter | Value |
|-----------|-------|
| Network Name | Exavolt |
| Chain ID | 188188 |
| Hex Chain ID | 0x2DF1C |
| Native Token | EXVT |
| Decimals | 18 |
| Block Time | ~3 seconds |
| Finality | Sub-3s (Tendermint BFT) |
| Gas Price | < 0.1 Gwei |
| EVM Compatible | Yes |

## Endpoints

| Service | URL |
|---------|-----|
| RPC | https://rpc.exavolt.io |
| Explorer | https://explorer.exavolt.io |
| Stats | https://stats.exavolt.io |
| Website | https://exavolt.io |

## Add to MetaMask

| Field | Value |
|-------|-------|
| Network Name | Exavolt |
| RPC URL | https://rpc.exavolt.io |
| Chain ID | 188188 |
| Currency Symbol | EXVT |
| Block Explorer | https://explorer.exavolt.io |

Or visit [exavolt.io](https://exavolt.io) and click **"Add to MetaMask"**.

## Tokenomics

| Allocation | Amount | Percentage |
|-----------|--------|------------|
| Ecosystem | 300,000,000 EXVT | 30% |
| Block Rewards | 250,000,000 EXVT | 25% |
| Development | 200,000,000 EXVT | 20% |
| Team | 150,000,000 EXVT | 15% |
| Reserve | 100,000,000 EXVT | 10% |
| **Total Supply** | **1,000,000,000 EXVT** | **100%** |

## Official Smart Contracts

| Contract | Address |
|----------|---------|
| ExavoltRegistry v1.1.0 | [0x64f4F2448446037C6e6a43bD80765b5A3ceFD97c](https://explorer.exavolt.io/address/0x64f4F2448446037C6e6a43bD80765b5A3ceFD97c) |

## Architecture

```
┌─────────────────────────────────────────┐
│           Exavolt Chain                 │
│                                         │
│  ┌──────────┐    ┌──────────────────┐   │
│  │Validator │◄──►│  Sentry Node 1   │   │
│  │ (Hidden) │    │  (78.141.210.93) │   │
│  │VPS 1     │    └──────────────────┘   │
│  └──────────┘                           │
│       │           ┌──────────────────┐  │
│       └──────────►│  Sentry Node 2   │  │
│                   │  (66.42.59.207)  │  │
│                   └──────────────────┘  │
│                                         │
│                   ┌──────────────────┐  │
│                   │   Public RPC     │  │
│                   │  (45.77.250.5)   │  │
│                   └──────────────────┘  │
└─────────────────────────────────────────┘
```

## Key Features

- **Sub-3s Finality** — Tendermint BFT consensus
- **EVM Native** — Full Ethereum compatibility
- **DePIN Primitives** — Built for physical infrastructure
- **Fractional-cent Gas** — < 0.1 Gwei
- **Sentry Security** — Hidden validator architecture
- **Anti-rugpull** — Transparent tokenomics on-chain

## Community

| Platform | Link |
|----------|------|
| Twitter/X | [@exavoltchain](https://x.com/exavoltchain) |
| Discord | [exavoltchain](https://discord.gg/exavoltchain) |
| GitHub | [exavoltchain](https://github.com/exavoltchain) |

## License

Business Source License 1.1 — See [LICENSE](LICENSE)

© 2026 Exavolt Foundation
