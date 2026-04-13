# sorokit
 

> A modular, open-source React component library for building production-grade
> dApps on the Stellar network — powered by Soroban smart contracts.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Drips Wave Program](https://img.shields.io/badge/Drips-Wave%20Program-blue)](https://drips.network)

---

## 📖 Overview

`stellar-soroban-ui-kit` provides developers with a batteries-included set of
React UI primitives purpose-built for the Stellar/Soroban ecosystem. Instead
of wiring up wallet connections, transaction flows, and contract reads from
scratch in every project, you import battle-tested components and focus on your
product.

The library is intentionally modular — every component is independently
importable, tree-shakeable, and themeable via Tailwind CSS tokens.

---

## 🏗 Technical Architecture

| Layer | Technology |
|---|---|
| Component Library | React 18 + TypeScript |
| Styling | Tailwind CSS + CSS Variables |
| Stellar SDK | @stellar/stellar-sdk, @stellar/freighter-api |
| Contract Interaction | Soroban RPC Client |
| Testing | Vitest + React Testing Library |
| Docs / Playground | Storybook 7 |
| Bundler | Vite (ESM + CJS output) |
| Publishing | Changesets + NPM |

### Core Modules

- **WalletConnector** — Multi-wallet modal (Freighter, LOBSTR, xBull) with
  network detection and auto-reconnect logic.
- **TransactionModal** — Step-by-step transaction signing UI with fee
  estimation, status polling, and error recovery.
- **ContractReader** — Generic hook + display component for reading Soroban
  contract state and rendering typed output.
- **NetworkBadge** — Real-time Stellar network health indicator (Mainnet /
  Testnet / Futurenet) with RPC latency display.
- **TokenDisplay** — Formatted token balance and asset display with XLM/SEP-10
  asset metadata support.

---

## 🌊 Drips Wave Program

This repository is an active participant in the
**[Drips Wave Program](https://drips.network)** — a funding initiative that
rewards open-source contributors with crypto for solving scoped GitHub issues.

### How to Contribute & Earn Rewards

**Step 1 — Register on Drips**
1. Visit [drips.network](https://drips.network) and connect your crypto wallet
   (MetaMask or any EVM-compatible wallet).
2. Complete your contributor profile.

**Step 2 — Browse Open Issues**
1. Go to the [Issues tab](../../issues) of this repository.
2. Every eligible issue is tagged with one of three complexity labels:

| Label | Complexity | Typical Reward |
|---|---|---|
| `drips:trivial` | Docs, typo fixes, minor style | 🟢 Small |
| `drips:medium` | New component, hook, or test suite | 🟡 Medium |
| `drips:high` | Architecture-level work, new integrations | 🔴 Large |

**Step 3 — Claim an Issue**
1. Comment `/claim` on the issue you want to work on.
2. A maintainer will assign it to you within 48 hours.
3. Fork the repo, create a feature branch, and submit a Pull Request.

**Step 4 — Get Paid**
1. Once your PR is merged, a maintainer links the PR to the Drips funding
   stream for this repo.
2. Rewards are streamed directly to your wallet.

> 📌 **Tip:** Start with a `drips:trivial` issue to get familiar with the
> codebase before tackling larger bounties.

---

## 📁 Project Structure
