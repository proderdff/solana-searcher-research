# Solana Searcher Research

**Atomic arbitrage across decentralized exchanges on Solana**

I build and operate a Rust searcher on Solana mainnet. When a swap moves the price on one exchange, I measure how much of the resulting price difference a second transaction can capture after costs.

The system evaluates trades off chain, executes them through a custom Solana program, and checks each outcome against the finalized ledger.

## Architecture

```mermaid
flowchart LR
    A[Market data] --> B[Route evaluation]
    B --> C[Risk checks]
    C --> D[Atomic execution]
    D --> E[Reconciliation]
```

| Stage | Responsibility |
| --- | --- |
| Market data | Track pool state and identify gaps in the available data. |
| Route evaluation | Estimate the return from trading across venues and ending in the starting asset. Account for liquidity, exchange fees and funding costs. |
| Risk checks | Verify that the proposed transaction fits the operator’s execution and spending limits before signing. |
| Atomic execution | Execute the swap legs together. The on-chain program rejects trades outside their permitted window or below the required profit floor. |
| Reconciliation | Match submissions to finalized transactions and account for balance changes and fees, including fees paid on failed attempts. |

## Mainnet case study

In one test, the searcher identified a price difference and its transaction landed in the intended slot. Another trade had already closed the gap earlier in that slot. The executor reverted the swaps, but the network still charged a fee.

I use three checks to distinguish a pricing error from a missed opportunity and measure the financial result.

| Question | Evidence |
| --- | --- |
| Was the quote executable? | Transaction replay against recorded account state in LiteSVM, a local Solana execution environment. |
| Was the opportunity still available when the transaction landed? | Finalized transaction order and intervening changes to the relevant pools. Where state is incomplete, the answer stays unknown. |
| Did the trade earn money? | Reconciled balance changes after execution costs. Failed attempts count toward the overall result. |

## Permissioned order flow

My current research focuses on **user-first backruns**. Searchers bid for the right to trade immediately after a user’s swap. The user’s signed transaction stays unchanged and executes first.

The next experiment is to measure how often an authorized auction can preserve that ordering and leave both a competitive validator payment and a positive net return for the searcher.

## Project scope

This repository documents the architecture and evaluation methods. The trading engine, execution program source, bidding logic and production configuration are private.
