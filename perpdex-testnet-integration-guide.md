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
