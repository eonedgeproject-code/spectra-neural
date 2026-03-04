<p align="center">
  <img src="assets/logos/spectra-logo-full.svg" alt="SPECTRA Protocol" width="600"/>
</p>

<p align="center">
  <strong>Neural DEX Protocol on Solana</strong>
</p>

<p align="center">
  AI-optimized routing · MEV protection · Deep liquidity aggregation
</p>

<p align="center">
  <a href="https://twitter.com/specaboraprotocol"><img src="https://img.shields.io/badge/Twitter-Follow-1DA1F2?style=flat-square&logo=twitter&logoColor=white" alt="Twitter"/></a>
  <img src="https://img.shields.io/badge/Solana-Mainnet-9945FF?style=flat-square&logo=solana&logoColor=white" alt="Solana"/>
  <img src="https://img.shields.io/badge/License-MIT-00ff88?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/badge/Status-Live-00ff88?style=flat-square" alt="Status"/>
</p>

---

## Overview

**SPECTRA** is a neural DEX protocol on Solana that combines AI-powered route optimization with deep liquidity aggregation to deliver the most efficient token swaps on the network.

The protocol scans 800+ possible routes across all major Solana DEXs in under 5ms, splitting orders across multiple venues to minimize price impact and maximize output for every trade.

### Key Features

- **Neural Routing Engine** — AI scans 800+ routes across Raydium, Orca, Meteora, Phoenix and more to find optimal swap paths in real-time
- **MEV Shield** — Native Jito bundle integration protects every transaction from sandwich attacks and front-running
- **Deep Liquidity Aggregation** — Unified interface to CLMM, DLMM, and constant-product pools for zero-slippage large trades
- **Live Market Data** — Real-time token prices from CoinGecko API with 30-second auto-refresh
- **Real Wallet Integration** — Native Phantom & Solflare connection with on-chain SOL balance fetching
- **Smart Analytics** — Portfolio tracking, P&L analysis, and token scanner with on-chain intelligence

## Architecture

```
┌─────────────────────────────────────────────────┐
│                  SPECTRA PROTOCOL                │
├──────────┬──────────┬──────────┬────────────────┤
│  Neural  │   MEV    │ Liquidity│   Analytics    │
│  Router  │  Shield  │  Layer   │   Pipeline     │
├──────────┴──────────┴──────────┴────────────────┤
│              Smart Order Router                  │
├──────────┬──────────┬──────────┬────────────────┤
│ Raydium  │   Orca   │ Meteora  │   Phoenix      │
│  CLMM    │Whirlpool │  DLMM   │  Orderbook     │
├──────────┴──────────┴──────────┴────────────────┤
│              SOLANA MAINNET                      │
└─────────────────────────────────────────────────┘
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Frontend | Vanilla HTML/CSS/JS (zero dependencies) |
| Fonts | JetBrains Mono + Outfit (Google Fonts) |
| Prices | CoinGecko API (real-time) |
| Wallet | Phantom + Solflare (native browser extension) |
| Balance | Solana JSON-RPC (`getBalance`) |
| Chain | Solana Mainnet Beta |
| Hosting | Static deployment (Vercel / Netlify / VPS) |

## Project Structure

```
spectra-protocol/
├── src/
│   ├── landing.html        # Landing page (protocol, docs, governance, blog)
│   └── app.html            # Trading dashboard (swap, pools, tokens, portfolio)
├── assets/
│   ├── logos/
│   │   ├── spectra-icon.svg           # Icon only, transparent bg
│   │   ├── spectra-icon-dark.svg      # Icon with dark bg (profile pic)
│   │   ├── spectra-logo-full.svg      # Full logo + text, dark bg
│   │   └── spectra-logo-horizontal.svg # Horizontal layout for navbars
│   └── banners/
├── docs/
│   ├── ARCHITECTURE.md     # Protocol architecture deep-dive
│   ├── API.md              # SDK & API reference
│   └── TOKENOMICS.md       # SPEC token economics
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

### Deploy

Spectra is a fully static site — just drop the files on any hosting:

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/spectra-protocol.git
cd spectra-protocol

# Serve locally
cd src
python3 -m http.server 8080
# Open http://localhost:8080/landing.html
```

### Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy from src/
cd src && vercel --prod
```

### Deploy to VPS (Hostinger/etc)

Upload contents of `src/` to your `public_html` directory. Set `landing.html` as the index or rename to `index.html`.

## Live Data Integration

### Token Prices

All token prices are fetched live from CoinGecko's free API:

```
GET https://api.coingecko.com/api/v3/simple/price
  ?ids=solana,raydium,jupiter-exchange-solana,...
  &vs_currencies=usd
  &include_24hr_change=true
```

Supported tokens: SOL, USDC, RAY, JUP, BONK, WIF, PYTH, ORCA, MNGO, STEP

Auto-refresh interval: **30 seconds**

Fallback: If API fails, cached data is used with an offline indicator.

### Wallet Connection

Real wallet integration via browser extensions:

- **Phantom** — `window.phantom.solana`
- **Solflare** — `window.solflare`

Features:
- Auto-detect installed wallets
- Real Solana address display
- On-chain SOL balance via `getBalance` RPC
- Account change & disconnect event listeners
- Copy address & Solscan explorer link

## Dashboard Pages

| Page | Description |
|------|-------------|
| **Swap** | Token swap with slippage control, route info, live conversion rates, neural engine stats |
| **Pools** | Liquidity pools with TVL, APR, 24h volume, fee tiers, personal liquidity positions |
| **Tokens** | Token scanner with live prices, 24h change, mini charts, search filter |
| **Portfolio** | Holdings valuation, asset allocation donut chart, LP positions, transaction history |

## Landing Sections

| Section | Content |
|---------|---------|
| **Protocol** | Core technology, how it works (3-step), architecture breakdown, integrated protocols |
| **Docs** | Getting started, API reference, SDK, code example, whitepaper/audit/tokenomics links |
| **Governance** | DAO stats, veSPEC staking, active proposals with votes/quorum |
| **Blog** | Protocol updates, partnerships, governance launches, milestones |

## Brand Assets

### Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Neural Green | `#00ff88` | Primary accent, positive values |
| Cyber Cyan | `#00c2ff` | Secondary accent, info |
| Solana Purple | `#9945FF` | Chain identity, tertiary |
| Signal Yellow | `#FFC83D` | Warnings, highlights |
| Error Red | `#ff6b6b` | Negative values, errors |
| Deep Dark | `#060a06` | Background |
| Dim Text | `#5a6a5a` | Secondary text |

### Typography

- **Headlines**: Outfit (800 weight)
- **Monospace / UI**: JetBrains Mono (300-700)

### Logo

The Spectra logo features a hexagonal frame with a neural "S" pathway, representing data flow through the routing engine. Node dots at the endpoints symbolize the input/output of swap transactions, while the center diamond represents the optimization core.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <img src="assets/logos/spectra-icon.svg" alt="Spectra" width="40"/>
  <br/>
  <strong>SPECTRA</strong> — Neural DEX Protocol
  <br/>
  <sub>Built on Solana</sub>
</p>
