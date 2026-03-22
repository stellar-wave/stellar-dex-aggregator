# Stellar DEX Aggregator

Best-price swap routing across Stellar's SDEX order books and AMM liquidity pools. Split routes, price impact previews, and a clean swap UI — all in one modular package.

## Features

- Aggregates liquidity from both SDEX order books and Soroban AMM pools
- Split-path routing for optimal swap prices
- Real-time price impact and slippage calculation
- REST API for third-party integrators
- Swap UI with Freighter wallet signing

## Technical Architecture

- Aggregator Engine: Node.js + TypeScript + stellar-sdk. Queries SDEX via Horizon's /order_book endpoint and AMM pool reserves via Soroban RPC. A routing algorithm compares single-hop vs split-path routes and selects the best effective price. Outputs a signed-ready transaction XDR.
- REST API: Express.js. GET /quote?sell=XLM&buy=USDC&amount=100 returns best price, route breakdown, and price impact. POST /swap accepts a quote ID and returns the transaction XDR for client-side signing.
- Frontend: Next.js 14 + Tailwind CSS. Token selector with asset search. Swap card showing output amount, price impact, and route visualization. Freighter signing flow with transaction status tracking.

## Project Structure
stellar-dex-aggregator/
├── aggregator/
│   └── src/
│       ├── index.ts
│       ├── router/
│       ├── sources/
│       └── utils/
├── api/
│   └── src/
│       ├── index.ts
│       ├── routes/
│       └── middleware/
├── frontend/
│   └── src/
│       ├── components/
│       ├── hooks/
│       └── lib/
├── tests/
│   ├── unit/
│   └── integration/
├── scripts/seed_orderbook.ts
└── docs/routing-algorithm.md
## Getting Started

### Prerequisites
- Node.js >= 18
- Freighter browser wallet

### Install & Run

`bash
npm install
npm run aggregator
npm run api

cd frontend && npm install && npm run dev
Drips Wave Program
This repository participates in the Drips Wave Program — an on-chain funding mechanism that routes rewards directly to contributors who solve scoped GitHub issues.
How to Earn Rewards as a Contributor
Create a Drips account — Go to drips.network, connect your wallet (MetaMask or WalletConnect), and complete account setup.
Browse open issues — Check the Issues tab of this repo. Each issue is tagged with a complexity label:
complexity: trivial — Small fixes, docs, new asset pair test (~low reward)
complexity: medium — New liquidity source adapter, slippage UI, quote caching (~mid reward)
complexity: high — Multi-hop routing, MEV protection, Soroban AMM deep integration (~high reward)
Claim your issue — Comment on the issue you want to work on. The maintainer will assign it to you via Drips.
Submit a PR — Fork the repo, create a branch git checkout -b feat/your-feature, and open a PR referencing the issue number.
Get paid — Once the PR is merged and verified, rewards are streamed directly to your wallet via Drips.
Contribution Guide
Fork the repo and create a branch: git checkout -b feat/your-feature
Write tests for any new routing logic
Open a PR with a clear description and link to the claimed issue
License
MIT