# TOSBI — PerpDEX Testnet Integration Guide

## 1. Introduction

**Draft for Stellar Testnet.** Traders can buy capped protection against a price drop on a LONG position or a price rise on a SHORT position. The trader pays a premium and fee up front. The Protection Vault reserves the maximum payout and transfers any amount due in Testnet tUSDC at settlement.

A PerpDEX can offer this flow alongside an open position. Trading stays on the PerpDEX. TOSBI reads the position, prices the cover and settles it using oracle and position data. Protection does not prevent liquidation or guarantee recovery of trading losses.

Use the Mock PerpDEX to exercise the flow. You can also check your own position data against Section 4. Keep purchases against real partner positions disabled until the settlement and deployment checks in Sections 6 and 7 pass.
