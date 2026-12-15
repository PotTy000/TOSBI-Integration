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

## 4. Position Interface

Native contracts and adapters must expose the same read-only Soroban interface. The caller supplies one argument. Soroban supplies `Env`.

```rust
fn get_position(env: Env, position_id: BytesN<32>) -> Position;
```

Use a stable 32-byte ID unique within the contract. Preserve leading zeros. Send 64 lowercase hexadecimal characters over HTTP without a prefix. Do not reuse an ID when a trader reopens a position.

| Position field | Soroban type | Meaning |
| --- | --- | --- |
| `owner` | Address | Trader account that authorizes the purchase |
| `asset` | Symbol | Exact enabled symbol, including case |
| `direction` | Direction (u32) | Long = 0, Short = 1 |
| `size` | i128 | Remaining open quantity in asset units |
| `entry_price` | i128 | Trade entry price |
| `mark_price` | i128 | Current positive mark while open |
| `status` | PositionStatus (u32) | Open = 0, Closed = 1, Liquidated = 2 |
| `open_ts` | u64 | Opening time |
| `close_price` | `Option<i128>` | Execution price at close or liquidation |
| `close_ts` | `Option<u64>` | Time of close or liquidation |

Use exact field names and numeric enum values. Times are Unix seconds. Scale quantities and tUSDC prices per asset unit by 10,000,000. For example, 1.25 XLM at 0.12 tUSDC gives `size = 12500000` and `mark_price = 1200000`. Use integer arithmetic.

- On open, set a positive size and both close fields to `None`. Refresh the mark from the price feed on reads.
- On partial reduction, keep Open and report the smaller positive remaining size. Preserve the original owner, asset, direction and opening time.
- On close or liquidation, write the terminal status and both `Some` values atomically. Keep the record readable through settlement.
- Fail for unknown IDs. The vault maps a failed read to `PositionUnavailable` at purchase and `NotClosed` during early settlement.

At purchase the vault requires Open, matching owner, asset and direction, `size >= qty` and ledger time at least `open_ts + min_position_age`. The absolute mark change times 10,000 must be at most `p_start × mark_tol_bps`. Here `p_start` is the partner mark at quote time. See Section 5 for the consequences of reducing below `qty`. The vault does not independently validate the starting mark against Reflector.
