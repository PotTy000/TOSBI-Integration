# TOSBI — PerpDEX Testnet Integration Guide

## 1. Introduction

**Draft for Stellar Testnet.** Traders can buy capped protection against a price drop on a LONG position or a price rise on a SHORT position. The trader pays a premium and fee up front. The Protection Vault reserves the maximum payout and transfers any amount due in Testnet tUSDC at settlement.

A PerpDEX can offer this flow alongside an open position. Trading stays on the PerpDEX. TOSBI reads the position, prices the cover and settles it using oracle and position data. Protection does not prevent liquidation or guarantee recovery of trading losses.

Use the Mock PerpDEX to exercise the flow. You can also check your own position data against Section 4. Keep purchases against real partner positions disabled until the settlement and deployment checks in Sections 6 and 7 pass.

## 2. Integration Architecture

```mermaid
flowchart TD
  UI["PerpDEX trading UI"] <-->|"Quote, transaction and status"| W["Worker API"]
  UI <-->|"Review and sign"| A["Trader wallet"]
  W --> P["Pricer"]
  W -->|"Read position"| D["PerpDEX or adapter"]
  W -->|"Relay signed purchase"| V["Protection Vault"]
  K["Keeper"] -->|"Request settlement"| V
  V -->|"Position Interface"| D
  V -->|"Read prices"| O["Reflector"]
  V -->|"Pay trader"| T["tUSDC token"]
```

**Worker API.** TOSBI runs the off-chain Worker, Pricer and Keeper. The Pricer signs the terms. The vault requires trader authorization. The PerpDEX UI must check the transaction before asking the wallet to sign. Keep signing keys out of API requests.

**Position Interface.** The PerpDEX owns the on-chain position records and any adapter. The Protection Vault reads the allowlisted contract directly on Soroban. It checks the signed terms and position at purchase, controls reserves and pays the trader. Anyone, including the Keeper, can trigger settlement but cannot set the payout.

**Shared responsibility.** Both teams must agree on the position source and verify that the Worker and vault use the same contract. The Worker uses one configured `PERPDEX_ID`. A position ID alone cannot select another venue.

## 3. Integration Requirements

Before connecting the trading UI, agree on a Testnet environment and record the following checks.

| Owner | Ready when |
| --- | --- |
| PerpDEX | Choose Native if the trading contract can expose Section 4 directly. Otherwise supply a partner-owned adapter that reads authoritative state, keeps a stable ID mapping and exposes terminal data. Include its mapping logic in review. |
| PerpDEX | Provide a technical contact, contract ID, asset mapping and reproducible LONG and SHORT fixtures. Confirm how to reduce, close and liquidate them in a test environment. |
| TOSBI | Confirm the Section 7 connection details, configure the Worker for that source, allowlist it in the vault and verify the asset, price feed, Pricer key and duration buckets. |
| Both teams | Identify who supplies protection capital. Check that the vault has room for the intended payout under its available balance, reservations, pending withdrawals and risk limits. Confirm who monitors Keeper failures. |
| Trading UI | Use a funded Stellar Testnet account with XLM for fees and reserves, a wallet that signs transaction XDR for that network, and a trustline to the confirmed tUSDC issuer. Connect the position owner’s account. It needs enough tUSDC for premium and fee. |

Test connectivity from the actual UI origin. The Worker returns JSON without explicit CORS headers. Use a same-origin route or a reviewed server relay if direct browser requests fail.
