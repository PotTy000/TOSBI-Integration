# TOSBI — PerpDEX Testnet Integration Guide

## 1. Introduction

**Draft for Stellar Testnet.** Traders can buy capped protection against a price drop on a LONG position or a price rise on a SHORT position. The trader pays the premium and fee at purchase. The Protection Vault reserves the maximum payout and transfers any amount due in Testnet tUSDC at settlement.

Offer protection from the open position in your trading UI. Trading stays on the PerpDEX. TOSBI reads the position, prices the cover and settles it using oracle and position data. Protection does not prevent liquidation or guarantee recovery of trading losses.

PerpDEX partners can begin technical integration and compatibility testing on Stellar Testnet using the current TOSBI implementation. Use the Mock PerpDEX to test the protection flow and verify the partner Position Interface in an isolated environment. See Sections 6 and 7 for the conditions for enabling purchases on partner positions outside controlled tests.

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

This guide applies to any compatible PerpDEX. Before connecting a partner trading UI, agree on an isolated Testnet environment and record the following checks with that partner.

| Owner | Ready when |
| --- | --- |
| PerpDEX | Choose Native if the trading contract can expose the interface in Section 4 directly. Otherwise supply a partner-owned adapter that reads authoritative state, keeps a stable ID mapping and exposes terminal data. Include its mapping logic in review. |
| PerpDEX | Provide a technical contact, contract ID, asset mapping and reproducible LONG and SHORT fixtures. Confirm how to reduce, close and liquidate them in a test environment. |
| TOSBI | Confirm the Section 7 connection details, configure the Worker for that source, verify allowlisting in the isolated environment and check the asset, price feed, Pricer key and duration buckets. |
| Both teams | Identify who supplies protection capital. Check that the vault has room for the intended payout under its available balance, reservations, pending withdrawals and risk limits. Confirm who monitors Keeper failures. |
| Trading UI | Use a funded Stellar Testnet account with XLM for fees and reserves, a wallet that signs transaction XDR for that network, and a trustline to the confirmed tUSDC issuer. Connect the position owner’s account. It needs enough tUSDC for premium and fee. |

Test connectivity from the actual UI origin. The Worker returns JSON without explicit CORS headers. Use a same-origin route or a reviewed server relay if direct browser requests fail.

## 4. Position Interface

Native contracts and adapters must expose the same read-only Soroban interface. The caller supplies one argument. Soroban supplies `Env`.

```rust
fn get_position(env: Env, position_id: BytesN<32>) -> Position;
```

Both the Worker and vault must be able to read without a trader signature. Use a stable 32-byte ID unique within the contract. Preserve leading zeros. Send 64 lowercase hexadecimal characters over HTTP without a prefix. Do not reuse an ID when a trader reopens a position.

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

At purchase the vault requires Open, matching owner, asset and direction, `size >= qty` and ledger time at least `open_ts + min_position_age`. The absolute change from the quoted mark times 10,000 must be at most `p_start × mark_tol_bps`. Here `p_start` is the partner mark at quote time. See Section 5 for the consequences of reducing below `qty`. The vault does not independently validate the starting mark against Reflector.

## 5. Protection Integration

Use JSON objects for POST requests. Preserve decimal strings for large integers and lowercase hex for bytes. Apply the Section 4 scale to raw token amounts, quantities and prices. Keep IDs and Unix times unscaled.

### Select an open position

Call `GET /api/state?addr=<G-account>`. Match `network`, `vault`, `perpdex` and `asset` (code, issuer, contract) to the agreed environment. If `paused` is true, disable purchases. Check `config.params`, pool `state`, `exposure` and `wallet` (balance, reserved). Stop on a mismatch.

Read `GET /api/position?id=<hex>` and check the fields in Section 4 and match the owner to the connected account. Use the partner's trading actions to manage positions. The Worker’s `/api/tx` actions `open`, `reduce`, `close` and `liquidate` assume the mock contract.

### Request and display a quote

Send `POST /api/quote`. This example assumes a matching open position and a published one-day bucket.

```json
{
  "positionId": "0000000000000000000000000000000000000000000000000000000000000001",
  "amount": "500",
  "duration": 86400,
  "rangeBps": 2500
}
```

- `amount` is tUSDC notional in human units. Use 1–9 whole digits and optionally 1–7 fractional digits. Stay above zero, at or below 50,000 and within remaining size times mark. Vault limits can be tighter.
- `duration` is an integer in seconds. Select an asset bucket from `GET /api/vol-tables`. Check vault limits separately.
- `rangeBps` is an integer from 500 to 5000. At 2500 the example caps payout at 125 tUSDC.

A priced response includes `quote`, pricing `breakdown` and the Pricer’s 128-hex-character `signature`. Check for `rejected` before using `tx`. Only a successful simulation returns unsigned base64 transaction XDR in `tx`.

Match `quote.vault`, `perpdex`, `position_id`, `trader`, `asset` and `direction` (`long` or `short`). Display `amount`, protected `qty`, start and boundary prices (`p_start`, `p_end`), `duration`, `premium`, `fee` and `max_payout`. Show a countdown to `expires_at`, 30 seconds after `quoted_at`. Discard expired offers. In the quote, `vol_bps` is numeric. The u64 `nonce`, duration and timestamps are decimal strings, as are i128 amounts and prices.

### Sign and submit

Decode the envelope for the agreed network. Check the owner as source, fee, authorization entries and single vault invocation `buy_protection(quote, sig)` against the displayed terms and signature. Reject unexpected operations or transfers. The Pricer signs the quote. The wallet signs the transaction. If the trader cancels, stop.

Compute and retain the transaction hash before sending. Submit the signed envelope via `POST /api/submit` with `{"xdr":"<signed base64 transaction>"}`. The Worker polls up to 20 times for PENDING or DUPLICATE. A receipt contains `hash`, `status` and, when available, `ledger`, `createdAt` and `result`.

For a purchase, require SUCCESS and confirm the vault record. Store the returned `result` as the decimal u64 protection ID alongside network, vault, PerpDEX, position ID, trader and purchase hash. Never infer it from `nextId`. On FAILED inspect the ledger failure. On NOT_FOUND, timeout, missing result or any uncertain status, reconcile by transaction hash through RPC before trying again.

### Handle failures

| Response | UI action |
| --- | --- |
| HTTP 200 with `rejected.name` and `rejected.needs` (additional signer addresses) | Stop. For AuthRequired check the source and required signers. Quote rejections omit the optional diagnostic `detail`. |
| PositionTooNew, MarkMoved, QuoteExpired | Wait for minimum age or refresh the mark, then request fresh terms. |
| AlreadyCovered, NonceUsed | Reconcile the previous purchase first. One active protection per PerpDEX and position ID. |
| PositionUnavailable, PositionNotOpen or owner, asset, direction or size mismatch | Reload the position and check the mapping. |
| InsufficientCapital, WalletCapExceeded, UtilizationCap, ConcentrationCap | Explain which limit blocked the purchase. Reduce requested cover or wait for capacity. |
| Paused, AssetDisabled, PerpdexNotAllowed | Disable purchase and confirm configuration with TOSBI. |
| HTTP 400 with `error` | Check inputs, account funding, open status, notional and liquidity limits. |
| HTTP 503 with `error` | Position, price or risk data may be unavailable. Respect any volatility pause and retry later. |
| HTTP 500, unknown rejection or network error | Preserve diagnostics and reconcile any submitted transaction. Never show a purchase on HTTP status alone. |

### Track and settle

Read `GET /api/protection?id=<decimal>` with 1–19 digits. The vault returns an optional record. Treat a missing record as unconfirmed. Show Active (0) with `max_payout` and `t_expire`. Coverage starts at `t_active = t_mint + activation_delay`. Expiry is `t_mint + duration`. Active can include the activation delay or a pending settlement after expiry.

The reference configuration schedules the Keeper every minute to check for due protections. A funded caller can also request `POST /api/tx` with `{"source":"<G-account>","action":"settle","id":"42"}`, sign the returned `tx` and submit as above. For eligible early settlement use `settle_early`. On successful settlement, `result` is the raw payout, not a new protection ID.

- At or after expiry, `settle` uses the oracle average over the stored window ending at expiry. With no valid average, retry on OracleStale. From `t_expire + stale_max` the vault can use the last price and mark settlement degraded. Without that price it still returns OracleStale.
- Before expiry the Keeper requests early settlement for Closed, Liquidated or Open with `size < qty`. The vault uses close time (current time if absent) or current time for reduction. If that timestamp reaches expiry, the vault uses normal settlement. An event before activation pays zero. Otherwise the vault uses the oracle price at that time or the latest price if absent. For a terminal position it accepts a close price within `close_tol_bps` of that reference. Otherwise it uses the reference. A latest-price fallback here does not set `degraded`.
- **Partial reduction.** While the position is Open, `size >= qty` leaves protection unchanged. If `size < qty` before expiry, a successful `settle_early` settles the entire protected `qty` and ends the protection. The remaining open position loses this cover. Show this consequence before a trader reduces a protected position.
- **Settlement limitations.** Normal expiry ignores a prior close. Early settlement lacks strict close-time bounds, identity and allowlist rechecks and a close-time average. A late `settle_early` call can still use a pre-expiry close while `settle` uses expiry prices. Together with the starting-mark limitation in Section 4, these can change the payout. Follow the testing and enablement conditions in Section 6.

For Settled (1), display `settle_price` and `payout`. The adverse gap is start minus settlement for LONG and settlement minus start for SHORT. A nonpositive gap pays zero. Otherwise payout in raw units is `min(max_payout, floor(qty × gap / 10000000))`. The vault clears the full reservation, deducts only the payout from capital and transfers positive payouts to the trader. A repeat call fails with AlreadySettled.

Match `GET /api/settled-events` rows by `protection_id` for `early`, `degraded` and `txHash`. Link the settlement transaction and retain the evidence locally. The endpoint only scans available RPC history.

## 6. Integration Testing

The table lists expected results for the reference implementation. Run controlled cases with the mock first. Test the partner interface separately using isolated fixtures.

| Case | Expected result |
| --- | --- |
| Read known and unknown IDs | Compare every Section 4 field with the source trade. Check leading zeros, updated marks, reduced size and atomic close and liquidation records. An unknown ID fails. |
| Buy separately for LONG and SHORT | Use eligible positions and available capacity. Verify lower LONG and higher SHORT boundaries, signed terms, premium plus fee debit, Minted event, Active record and reservation increase by the cap. |
| Settle each direction | Exercise a fall for LONG and a rise for SHORT. Check Section 5 arithmetic against the settlement price, trader credit and reserve release. Repeat with favorable, flat and beyond-cap prices for zero, zero and capped payouts. |
| Invalid input or state | Uppercase hex letters in `positionId` on `/api/quote`, excess precision and excess notional give 400. A too-young position fails simulation with PositionTooNew. A changed owner or insufficient size after quoting must prevent purchase. |
| Authorization and limits | Reject unsigned purchases, expired quotes, duplicate cover and excess wallet or pool exposure. Verify no new record or tUSDC debit. |
| Timing and recovery | Expect NotExpired before expiry and NotClosed for early settlement of an unchanged open position. Test stale retries and degraded fallback. A second settlement cannot pay twice. |
| Close or liquidate | Before activation expect zero. After activation but before expiry test an in-tolerance price and an outlier against the reference. Verify the Keeper transaction and early flag. |
| Reduce after activation | At `size >= qty` expect NotClosed while open. Below `qty`, expect early settlement of the entire protected quantity in an isolated fixture. Verify that status becomes Settled and the remaining open position has no active cover from that protection. |

### Integration acceptance

Technical integration, interface compatibility checks, UI and API integration, and controlled tests using isolated fixtures can proceed with the current implementation. Configure and verify the intended Testnet environment before running transactions. Keep purchases on partner positions outside controlled tests disabled until the settlement safeguards below are verified. Technical integration does not require completion of the entire SOW3 scope.

Before enabling purchases for partner traders, require regression evidence for the following settlement safeguards:

- A pre-expiry close must follow the close path even if processed after expiry. A failed position read must leave expiry settlement available.
- Validate close prices against a close-time average without a latest-price fallback. Require `t_mint < close_ts <= now`, unchanged owner, asset and direction, and an eligible source.
- Require the starting mark to fall within the agreed `mark_tol_bps` of a timestamp-validated Reflector record. Confirm freshness and rounding rules with TOSBI.

For expiry runs, measure settlement time from expiry. Use five minutes as a performance target. Oracle delays can extend the wait. For each run, record the network, contract IDs, build, ledger, position and protection IDs, transaction hashes, events and before/after balances. Accept a scenario only when ledger evidence matches the expected state and amount.

## 7. Testnet Configuration & References

The demo Worker returned the network, mock position source, vault, oracle and tUSDC details below on 15 December 2026. The RPC network response matched the passphrase. Confirm the intended environment before signing. The observation does not establish which WASM build is deployed.

| Setting | Reference value |
| --- | --- |
| Demo and Worker base | [https://tosbi-demo.tosbi-protection.workers.dev](https://tosbi-demo.tosbi-protection.workers.dev) |
| RPC | `https://soroban-testnet.stellar.org` |
| Network passphrase | `Test SDF Network ; September 2015` |
| Vault | `CALMXPG35NPERCSU3CAXJXKFC7MRRIRE6DJTKNJFC4ULS3S2QYKCDWGE` |
| Mock PerpDEX | `CDOB3GIL3U76WUWXISDXKD3D5PRZGI5UJW2626UCTW6MJX5REAA5E3UQ` |
| Reflector Oracle | `CCYOZJCOPG34LLQQ7N24YXBM7LL62R7ONMZ3G6WZAAYPB5OYKOMJRN63` |
| Test token | `tUSDC:GDOVFRRYEBASHQ5CU6WL37NJXV7TE2LREGQLN7RMEIIA2R3K7DUAZJNB` |
| Token contract | `CAQ22CN647LQH7HV334WLJBCEJO43C5UJJ3ZBK3UY5WC3EJ3K33Y5F7W` |

The demo’s `/api/vol-tables` returned the same duration buckets for XLM, BTC and ETH. The available durations were 900, 3600, 14400, 43200, 86400, 259200 and 604800 seconds. Confirm vault asset eligibility separately.

| Demo parameter observed on 15 December 2026 | Value |
| --- | --- |
| Quote amount `a_min` / `a_max` | 20 / 50,000 tUSDC |
| `wallet_cap_bps` / `wallet_cap_max` | 200 bps / 25,000 tUSDC |
| `util_cap_bps`, `side_cap_bps`, `asset_cap_bps` | 10,000 bps each |
| `min_position_age` / `activation_delay` | 60 / 300 seconds |
| `mark_tol_bps` / `close_tol_bps` | 50 / 150 bps |
| `stale_max` | 7200 seconds |

Read fresh `config.params` and `/api/vol-tables` before testing. The settlement window spans 300–1800 seconds in the reference source.

Before running partner integration transactions, obtain the partner Worker URL and Position Interface contract ID. Compare Section 5 state with direct vault reads and verify the deployed WASM hash against the reviewed build. Confirm the Keeper is working for settlement tests. Before enabling purchases outside controlled tests, verify the settlement safeguards and acceptance conditions in Section 6.

Source references at the reviewed revision (repository access may be required) include the [Position Interface](https://github.com/TOSBI-PROJECT/tosbi/blob/8329542ff8bd2cf49f702d80b8898d7d407aa7c8/contracts/protection/src/position.rs), [mock contract](https://github.com/TOSBI-PROJECT/tosbi/blob/8329542ff8bd2cf49f702d80b8898d7d407aa7c8/contracts/mock-perpdex/src/lib.rs), [vault](https://github.com/TOSBI-PROJECT/tosbi/blob/8329542ff8bd2cf49f702d80b8898d7d407aa7c8/contracts/protection/src/lib.rs), [Worker routes](https://github.com/TOSBI-PROJECT/tosbi/blob/8329542ff8bd2cf49f702d80b8898d7d407aa7c8/pricer/src/worker.ts) and [E2E scenarios](https://github.com/TOSBI-PROJECT/tosbi/blob/8329542ff8bd2cf49f702d80b8898d7d407aa7c8/pricer/scripts/e2e.ts).
