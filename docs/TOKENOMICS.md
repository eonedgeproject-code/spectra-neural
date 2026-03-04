# SPEC Tokenomics

## Token Overview

| Property | Value |
|----------|-------|
| Token Name | SPECTRA |
| Symbol | SPEC |
| Network | Solana (SPL Token) |
| Total Supply | 1,000,000,000 SPEC |
| Initial Circulating | 150,000,000 SPEC (15%) |

## Distribution

| Allocation | Percentage | Amount | Vesting |
|-----------|-----------|--------|---------|
| Community & Ecosystem | 40% | 400,000,000 | 4-year linear unlock |
| Liquidity Mining | 20% | 200,000,000 | Emission schedule |
| Team & Contributors | 15% | 150,000,000 | 1-year cliff, 3-year linear |
| Treasury (DAO) | 15% | 150,000,000 | DAO governed |
| Investors | 7% | 70,000,000 | 6-month cliff, 2-year linear |
| IDO / Public Sale | 3% | 30,000,000 | Fully unlocked |

## Utility

### Governance (veSPEC)

SPEC holders can lock tokens to receive veSPEC (vote-escrowed SPEC) for governance participation:

- **1 SPEC locked 4 years** = 1.0 veSPEC
- **1 SPEC locked 2 years** = 0.5 veSPEC
- **1 SPEC locked 1 year** = 0.25 veSPEC
- **1 SPEC locked 6 months** = 0.125 veSPEC

veSPEC holders can vote on:

- Protocol fee structure changes
- New pool incentive allocations
- Treasury spending proposals
- Protocol upgrades and parameter changes

### Fee Sharing

Protocol fees are distributed to veSPEC stakers:

- **Swap fee**: 0.05% of each swap volume → 100% to veSPEC stakers
- Distribution: Weekly epochs, proportional to veSPEC balance

### LP Boost

veSPEC holders receive boosted liquidity mining rewards:

- Base boost: 1.0x
- Max boost: 2.5x (requires top-tier veSPEC holdings relative to LP size)

## Fee Structure

| Action | Fee | Distribution |
|--------|-----|-------------|
| Swap | 0.05% | 100% veSPEC stakers |
| Pool Creation | 0.1 SOL | Treasury |
| Limit Order | 0.03% | 80% stakers / 20% treasury |
| DCA Order | 0.02% | 80% stakers / 20% treasury |

## Emission Schedule

Liquidity mining emissions decrease over 4 years:

| Year | Annual Emission | % of Pool |
|------|----------------|-----------|
| Year 1 | 80,000,000 SPEC | 40% |
| Year 2 | 50,000,000 SPEC | 25% |
| Year 3 | 40,000,000 SPEC | 20% |
| Year 4 | 30,000,000 SPEC | 15% |

After Year 4, governance decides on future emissions.

## Treasury

The DAO treasury is governed by veSPEC holders:

- Current balance: ~$18.4M
- Revenue sources: Protocol fees, strategic reserves
- Spending requires governance proposal + quorum (10% of veSPEC supply)
- Execution timelock: 48 hours after vote passes
