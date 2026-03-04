# API & SDK Reference

## TypeScript SDK

### Installation

```bash
npm install @spectra/sdk
```

### Quick Start

```typescript
import { SpectraSDK } from '@spectra/sdk';

const spectra = new SpectraSDK({
  network: 'mainnet-beta',
  commitment: 'confirmed',
});

// Get optimized swap quote
const quote = await spectra.getQuote({
  inputMint: 'So11111111111111111111111111111111111111112',  // SOL
  outputMint: 'EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v', // USDC
  amount: 1_000_000_000, // 1 SOL in lamports
  slippage: 0.5,         // 0.5%
});

console.log(quote);
// {
//   inputAmount: 1000000000,
//   outputAmount: 178420000,   // ~178.42 USDC
//   priceImpact: 0.02,
//   route: ['SOL', 'USDC'],
//   dexSplit: [
//     { dex: 'Raydium', percentage: 65 },
//     { dex: 'Orca', percentage: 35 }
//   ],
//   estimatedFee: 5000 // lamports
// }
```

### Execute Swap

```typescript
// Execute with MEV protection
const tx = await spectra.executeSwap(quote, {
  wallet: walletAdapter,       // Solana wallet adapter
  jitoBundle: true,            // Enable Jito MEV protection
  priorityFee: 'dynamic',     // auto | dynamic | custom
});

console.log(`Transaction: ${tx.signature}`);
```

### Get Token List

```typescript
const tokens = await spectra.getTokens({
  sortBy: 'volume',   // volume | price | change
  limit: 50,
});
```

### Get Pool Data

```typescript
const pools = await spectra.getPools({
  sortBy: 'tvl',
  minTvl: 1_000_000,  // $1M minimum TVL
});
```

### Portfolio

```typescript
const portfolio = await spectra.getPortfolio({
  wallet: 'YOUR_WALLET_ADDRESS',
  includeLP: true,
  includePnL: true,
});
```

## REST API

### Base URL

```
https://api.spectraprotocol.com/v1
```

### Endpoints

#### GET /quote

Get an optimized swap quote.

```
GET /v1/quote?inputMint=SOL&outputMint=USDC&amount=1000000000&slippage=50
```

**Parameters:**

| Param | Type | Description |
|-------|------|-------------|
| inputMint | string | Input token mint address or symbol |
| outputMint | string | Output token mint address or symbol |
| amount | number | Input amount in smallest unit (lamports) |
| slippage | number | Slippage tolerance in basis points |

**Response:**

```json
{
  "inputAmount": 1000000000,
  "outputAmount": 178420000,
  "priceImpact": 0.02,
  "route": {
    "hops": ["SOL", "USDC"],
    "dexSplit": [
      { "dex": "raydium", "percentage": 65, "pool": "..." },
      { "dex": "orca", "percentage": 35, "pool": "..." }
    ]
  },
  "fee": {
    "network": 5000,
    "protocol": 0,
    "priority": 50000
  }
}
```

#### GET /tokens

```
GET /v1/tokens?sortBy=volume&limit=50
```

#### GET /pools

```
GET /v1/pools?sortBy=tvl&minTvl=1000000
```

#### GET /portfolio/:wallet

```
GET /v1/portfolio/7xKp...?includeLP=true
```

### WebSocket API

Real-time price and trade streams:

```javascript
const ws = new WebSocket('wss://api.spectraprotocol.com/v1/ws');

// Subscribe to price updates
ws.send(JSON.stringify({
  type: 'subscribe',
  channel: 'prices',
  tokens: ['SOL', 'USDC', 'RAY', 'JUP']
}));

// Subscribe to trade feed
ws.send(JSON.stringify({
  type: 'subscribe',
  channel: 'trades',
  pairs: ['SOL/USDC']
}));

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log(data);
};
```

## Rate Limits

| Tier | Requests/min | WebSocket Streams |
|------|-------------|-------------------|
| Free | 60 | 2 |
| Builder | 300 | 10 |
| Pro | 1000 | Unlimited |

## Error Codes

| Code | Description |
|------|-------------|
| 400 | Invalid parameters |
| 404 | Token or pool not found |
| 429 | Rate limit exceeded |
| 500 | Internal routing error |
| 503 | Network congestion, retry |
