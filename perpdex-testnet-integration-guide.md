# TOSBI — PerpDEX Testnet Integration Guide

## 1. Introduction

**Draft for Stellar Testnet.** Traders can buy capped protection against a price drop on a LONG position or a price rise on a SHORT position. The trader pays the premium and fee at purchase. The Protection Vault reserves the maximum payout and transfers any amount due in Testnet tUSDC at settlement.

Offer protection from the open position in your trading UI. Trading stays on the PerpDEX. TOSBI reads the position, prices the cover and settles it using oracle and position data. Protection does not prevent liquidation or guarantee recovery of trading losses.

PerpDEX partners can begin technical integration and compatibility testing on Stellar Testnet using the current TOSBI implementation. Use the Mock PerpDEX to test the protection flow and verify the partner Position Interface in an isolated environment. See Sections 6 and 7 for the conditions for enabling purchases on partner positions outside controlled tests.

## 2. Integration Architecture

```mermaid
flowchart TB
  subgraph OFF["Off-chain"]
    UI["PerpDEX Trading UI"]
    A["Trader Wallet"]
    subgraph W["TOSBI Worker"]
      API["HTTP API"]
      P["Pricer"]
      K["Keeper"]
    end
    RPC["Stellar RPC"]
    UI <-->|"Review and sign transaction"| A
    UI <-->|"Quote, signed transaction and status"| API
    API <-->|"Request pricing / signed quote"| P
    API <-->|"Read, simulate and submit"| RPC
    K <-->|"Read and submit settlement"| RPC
  end
  subgraph ON["On-chain: Stellar Testnet"]
    D["PerpDEX Position Interface (Native or Adapter)"]
    V["Protection Vault"]
    O["Reflector Oracle"]
    T["tUSDC Token"]
    V -->|"get_position"| D
    V -->|"Read settlement prices"| O
    V -->|"Premium, fee and payout transfers"| T
  end
  RPC -->|"Read position"| D
  RPC -->|"Read / invoke"| V
```

**Worker API.** TOSBI runs the HTTP API, Pricer and Keeper within the off-chain Worker. The API supplies the Pricer with position and vault data read through Stellar RPC. The Pricer signs the protection terms. The trading UI checks the unsigned transaction and obtains trader authorization from the wallet before submitting the signed transaction through the API. Keep private signing keys out of API requests.

**Position Interface.** The PerpDEX is responsible for the on-chain position records and any adapter. The Protection Vault verifies that the PerpDEX contract is allowlisted at purchase. During early settlement, it reads the position from the PerpDEX contract recorded in the protection. The vault verifies signed terms, controls reserves and transfers tUSDC for premiums, fees and payouts through the token contract.

**Settlement.** The Keeper reads protection records and, before expiry, position data through Stellar RPC to decide whether to submit a settlement transaction. The Protection Vault calculates the payout. Anyone can submit an eligible settlement transaction; the Keeper has no exclusive settlement authority.

**Shared responsibility.** Both teams must agree on the position source and verify that the Worker is configured for the contract allowlisted in the vault. The Worker uses one configured `PERPDEX_ID`. A position ID alone cannot select another venue.

## 3. Integration Requirements

This guide applies to any compatible PerpDEX. Before connecting a partner trading UI, agree on an isolated Testnet environment and record the following checks with that partner.

| Owner | Ready when |
| --- | --- |
| PerpDEX | Choose Native if the trading contract can expose the interface in Section 4 directly. Otherwise supply a partner-owned adapter that reads authoritative state, keeps a stable ID mapping and exposes terminal data. Include its mapping logic in review. |
| PerpDEX | Provide a technical contact, contract ID, asset mapping and reproducible LONG and SHORT fixtures. Confirm how to reduce, close and liquidate them in a test environment. |
| TOSBI | Confirm the Section 7 connection details, configure the Worker for that source, verify allowlisting in the isolated environment and check the asset, price feed, Pricer key and duration buckets. |
| Both teams | Identify who supplies protection capital. Check that the vault has room for the intended payout under its available balance, reservations, pending withdrawals and risk limits. Confirm who monitors Keeper failures. |
| Trading UI | Use a funded Stellar Testnet account with XLM for fees and reserves, a wallet that signs transaction XDR for that network, and a trustline to the confirmed tUSDC issuer. Connect the position owner’s account. It needs enough tUSDC for premium and fee. |

The current Worker purchase flow requires the position owner to be a Stellar account (G-address) that can authorize the purchase. Contract-based accounts are not supported by this flow.

For a new Testnet account, prepare the wallet in this order: fund it with Testnet XLM, create and sign a trustline transaction for the agreed tUSDC asset, submit it and confirm success, then request tUSDC from the faucet if available and eligible. Check `wallet.balance` through `GET /api/state?addr=<G-account>` before requesting protection. See [Supporting API actions](#supporting-api-actions) in Section 5 for the trustline and faucet requests.

Test connectivity from the actual UI origin. The Worker returns JSON without explicit CORS headers. Use a same-origin route or a reviewed server relay if direct browser requests fail.

## 4. Position Interface

Native contracts and adapters must expose the same read-only Soroban interface. The caller supplies `position_id`; Soroban supplies `Env`.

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

- On open, set a positive size and both close fields to `None`. For an Open position, `mark_price` must reflect the current valid mark price.
- On partial reduction, keep Open and report the smaller positive remaining size. Preserve the original owner, asset, direction and opening time.
- On close or liquidation, write the terminal status and both `Some` values atomically. Keep the record readable through settlement.
- Fail for unknown IDs. The vault maps a failed read to `PositionUnavailable` at purchase and `NotClosed` during early settlement.

At purchase the vault requires Open, matching owner, asset and direction, `size >= qty` and ledger time at least `open_ts + min_position_age`. The absolute difference between the current mark and `p_start`, multiplied by 10,000, must not exceed `p_start × mark_tol_bps`. Here `p_start` is the partner mark at quote time. See Section 5 for the consequences of reducing below `qty`. The vault does not independently validate the starting mark against Reflector.

## 5. Protection Integration

Use JSON objects for POST requests. Preserve decimal strings for large integers and lowercase hex for bytes. Apply the Section 4 scale to raw token amounts, quantities and prices. Keep IDs and Unix times unscaled. The following schemas cover the integration fields in the reviewed revision. Responses may include additional fields. Use the core endpoints for the protection flow; the supporting actions at the end of this section are optional for Testnet setup and manual settlement.

### Select an open position

Call `GET /api/state?addr=<G-account>`. Match `network`, `vault`, `perpdex` and `asset` (code, issuer, contract) to the agreed environment. If `paused` is true, disable purchases. Check `config.params`, pool `state`, `exposure` and `wallet` (balance, reserved). Stop on a mismatch.

**State response**

| Field | JSON type | Use |
| --- | --- | --- |
| `vault`, `perpdex`, `network` | string | Contract IDs and network passphrase |
| `asset` | object | `code`, `issuer`, `contract` (strings) |
| `paused` | boolean | Purchase pause status |
| `nextId` | decimal string | Next ID; not a purchase receipt |
| `state` | object | `capital`, `reserved`, `locked` (raw amount strings); `unlock_at` (Unix seconds string) |
| `wallet` | object or null | `balance` (raw amount string or null), `reserved` (raw amount string); null when `addr` is omitted |
| `exposure` | object | XLM, BTC and ETH keys, each containing `long` and `short` raw amount strings |
| `config` | object | `admin`, `owner`, `operator`, `token`, `treasury`, `oracle` (address strings), `pricer` (32-byte public key in hex), `params` (object) |

For the partner-facing parameters in Section 7, `a_min`, `a_max` and `wallet_cap_max` are raw amount strings; `min_position_age`, `activation_delay` and `stale_max` are seconds strings. Fields ending in `_bps` are numbers. A null wallet balance may indicate a missing trustline or an unavailable balance read.

Read `GET /api/position?id=<hex>` and check the fields in Section 4 and match the owner to the connected account. Use the partner's trading actions to manage positions. The Worker’s `/api/tx` actions `open`, `reduce`, `close` and `liquidate` assume the mock contract.

The position response uses the field names and meanings in Section 4: `owner` and `asset` are strings; `direction` and `status` are numeric enums; `size`, `entry_price`, `mark_price` and `open_ts` are decimal strings; `close_price` and `close_ts` are decimal strings or null. The read endpoint accepts either hex case; use lowercase for compatibility with the quote endpoint. An unknown ID can return a rejection rather than a position.

### Request and display a quote

Send `POST /api/quote`. This example assumes a matching open position and a supported 24-hour duration.

```json
{
  "positionId": "0000000000000000000000000000000000000000000000000000000000000001",
  "amount": "500",
  "duration": 86400,
  "rangeBps": 2500
}
```

- `amount` is tUSDC notional in human units. Use 1–9 whole digits and optionally 1–7 fractional digits. The amount must be greater than zero, no more than 50,000 and no greater than the remaining size multiplied by the mark price. Vault limits can be tighter.
- `duration` is an integer in seconds. Select an asset bucket from `GET /api/vol-tables`. Check vault limits separately.
- `rangeBps` is an integer from 500 to 5000. At 2500 the example caps payout at 125 tUSDC.

All four request fields are required: `positionId` and `amount` are strings; `duration` and `rangeBps` are integers.

**Quote response**

| Field | JSON type | Use |
| --- | --- | --- |
| `quote` | object | Signed terms described below |
| `breakdown` | object | Pricing diagnostics; not the source of payable amounts |
| `signature` | string | 128 hexadecimal characters |
| `tx` | string | Unsigned base64 transaction XDR after successful preparation |
| `rejected` | object | Replaces `tx` when transaction simulation or authorization checks fail; `name` (string), `needs` (address string array) |

Input or upstream errors may instead return an `error` response without a quote. Check for rejection and the presence of `tx` before asking the wallet to sign.

**Signed terms (`quote`)**

| Fields | JSON type | Meaning |
| --- | --- | --- |
| `vault`, `perpdex`, `trader`, `asset` | string | Contract IDs, position owner and asset symbol |
| `position_id` | string | 64-character lowercase hex |
| `direction` | string | `long` or `short`, unlike the numeric position enum |
| `amount`, `qty` | decimal string | Protected notional and asset quantity |
| `p_start`, `p_end` | decimal string | Start and boundary prices |
| `max_payout`, `premium`, `fee` | decimal string | Raw token amounts; the trader pays premium plus fee |
| `duration`, `quoted_at`, `expires_at` | decimal string | Duration in seconds and Unix timestamps |
| `nonce` | decimal string | Single-use unsigned 64-bit value |
| `vol_bps` | number | Quoted volatility in basis points |

The diagnostic `breakdown` contains numeric `fair`, `premium`, `fee`, `mU`, `mC`, `sigma`, `utilization` and `concentration` fields (non-finite values serialize as null). Its monetary values are in human USDC units, not raw integers. Display payable amounts from `quote`, not `breakdown`.

**Duration reference: `GET /api/vol-tables`**

No query parameters are required. The JSON object is keyed by asset symbol. Each asset's `buckets` object maps decimal duration strings to objects with numeric `down` and `up` volatility values; metadata may also be present. The route returns stored KV data, or the bundled tables if the KV key is absent. The Pricer validates its own input tables and may fall back to the bundle, so use the endpoint as a reference, not a guarantee that a quote will be available.

Before requesting a signature, match `quote.vault`, `perpdex`, `position_id`, `trader`, `asset` and `direction` (`long` or `short`) against the agreed deployment, selected position and connected account. Check that the raw `amount` equals the requested human amount scaled by 10,000,000 and that `duration` equals the requested duration in seconds. Using integer arithmetic and the requested `rangeBps`, verify:

- `qty = floor(amount × 10000000 / p_start)`.
- LONG: `p_end = floor(p_start × (10000 − rangeBps) / 10000)`; SHORT: `p_end = floor(p_start × (10000 + rangeBps) / 10000)`.
- `max_payout = floor(amount × rangeBps / 10000)`.

These calculations use raw integers from the quote. Require a positive `p_start` and reject mismatches. Display `amount`, `qty`, `p_start`, `p_end`, `duration`, `premium`, `fee` and `max_payout` from the signed terms. Show a countdown to `expires_at`, 30 seconds after `quoted_at`. Discard expired offers and check expiry again before submission. Never modify the signed terms.

### Sign and submit

Decode the envelope for the agreed network. Check the owner as source, fee, authorization entries and single vault invocation `buy_protection(quote, sig)` against the displayed terms and signature. Reject unexpected operations or transfers. The Pricer signs the quote. The wallet signs the transaction. If the trader cancels, stop.

Compute and persist the transaction hash and its network, vault, PerpDEX, position ID and trader before sending, so an interrupted purchase can be reconciled. Submit the signed envelope via `POST /api/submit` with `{"xdr":"<signed base64 transaction>"}`. The Worker polls up to 20 times for PENDING or DUPLICATE. The receipt has the following fields:

| Field | JSON type | Meaning |
| --- | --- | --- |
| `hash` | string | Transaction hash |
| `status` | string | RPC status |
| `ledger`, `createdAt` | number, optional | Ledger sequence and Unix close time |
| `result` | decoded value, optional | Decimal string for a successful purchase ID or settlement payout; may be absent for other actions |

`SUCCESS` confirms execution; `FAILED` reports ledger execution failure. `ERROR` and `TRY_AGAIN_LATER` may be returned by submission, and `NOT_FOUND` by polling. Treat uncertain outcomes as unconfirmed until reconciled.

For a purchase, require `SUCCESS` and confirm that the vault record matches the signed terms and trader. Store the returned `result` as the decimal u64 protection ID alongside network, vault, PerpDEX, position ID, trader and purchase hash. Never infer it from `nextId`. Handle failures as described below.

### Handle failures

A successful HTTP response does not establish that a purchase succeeded. Distinguish validation and pricing errors, transaction preparation rejections, and execution receipts. HTTP errors can also occur during preparation or submission.

| Stage | Response | UI action |
| --- | --- | --- |
| Pricing and validation | HTTP 400 with `error` | Check inputs, account funding, open status, duration, notional and liquidity limits. Correct the request before retrying. |
| Pricing and validation | HTTP 503 with `error` | Position, vault, price or risk data may be unavailable. Respect any volatility pause and retry later. |
| Transaction simulation | HTTP 200 with `rejected.name` and `rejected.needs` | Do not sign. For AuthRequired check the source and additional signer addresses. Purchase simulation rejections omit the optional diagnostic `detail`. |
| Transaction simulation | PositionTooNew, MarkMoved, QuoteExpired | Wait for minimum age or refresh the mark and request fresh terms. |
| Transaction simulation | AlreadyCovered, NonceUsed | Reconcile the previous purchase first. One active protection per PerpDEX and position ID. |
| Transaction simulation | PositionUnavailable, PositionNotOpen or owner, asset, direction or size mismatch | Reload the position and check the mapping. |
| Transaction simulation | InsufficientCapital, WalletCapExceeded, UtilizationCap, ConcentrationCap, AmountOutOfRange | Explain which limit blocked the purchase. Correct the requested cover or wait for capacity as appropriate. |
| Transaction simulation | Paused, AssetDisabled, PerpdexNotAllowed | Disable purchase and confirm configuration with TOSBI. |
| Transaction execution | `status: SUCCESS` | Verify the returned purchase ID and vault record as described above. |
| Transaction execution | `status: FAILED` | Inspect the failed transaction through RPC. The receipt does not include a decoded contract error name. |
| Transaction execution | `status: ERROR`, `TRY_AGAIN_LATER`, `NOT_FOUND` or an uncertain outcome | Do not mark the purchase successful. Reconcile by transaction hash before retrying as described above. |
| Any stage | HTTP 500, unknown rejection or network error | Preserve diagnostics. Reconcile any submitted transaction before retrying. |

For example, an already closed position can produce HTTP 400 during pricing, `PositionNotOpen` during purchase simulation, or a failed execution receipt if the position changes after simulation. A failed position read during pricing can produce HTTP 503; the vault maps a failed position read during purchase to `PositionUnavailable`. Direct read endpoints can also return a `rejected` object. See the receipt and response schemas above; do not assume every error carries a contract error name.

### Track and settle

Read `GET /api/protection?id=<decimal>` with 1–19 digits. The vault returns a protection record or null. Treat a missing record as unconfirmed.

Persist the position-to-protection association in storage that survives a page reload. Scope it by network, vault, PerpDEX and trader; retain previous protection IDs when the same position receives new cover after settlement. On return, reload the stored protection IDs through `/api/protection` and verify the record identity and status before displaying cover or enabling another purchase. Reconcile pending purchase hashes through RPC if the ID was not recorded. The current Worker has no endpoint to list all protections by trader or position; do not assume that an absent local mapping means the position is unprotected. Agree on a recovery process with TOSBI for missing history. No specific database or new indexer is required by this guide.

| Fields | JSON type | Meaning |
| --- | --- | --- |
| `id` | decimal string | Protection ID |
| `trader`, `perpdex`, `asset` | string | Owner, position source and asset |
| `position_id` | string | Hex position ID |
| `direction` | number | Long = 0, Short = 1 |
| `qty`, `p_start`, `p_end` | decimal string | Raw quantity and prices |
| `max_payout`, `premium`, `fee`, `payout` | decimal string | Raw token amounts |
| `t_mint`, `t_active`, `t_expire`, `window` | decimal string | Unix times and settlement window in seconds |
| `status` | number | Active = 0, Settled = 1 |
| `settle_price` | decimal string | Raw settlement price |

`settle_price` and `payout` are zero before settlement. A protection is created with Active (0) status immediately after a successful purchase. Display `max_payout` and `t_expire`. The activation timestamp is `t_active = t_mint + activation_delay`; expiry is `t_expire = t_mint + duration`. Active includes the activation delay and can persist after expiry while settlement is pending.

The reference configuration schedules the Keeper every minute to check for eligible protections. A funded caller can also prepare and submit a manual settlement using the supporting API actions below. On successful settlement, `result` is the raw payout, not a new protection ID.

- At or after expiry, `settle` uses the oracle average over the stored window ending at expiry. With no valid average, retry on OracleStale. From `t_expire + stale_max` the vault can use the last price and mark settlement degraded. Without that price it still returns OracleStale.
- Before expiry the Keeper requests early settlement for Closed, Liquidated or Open with `size < qty`. The vault uses close time (current time if absent) or current time for reduction. If that timestamp reaches expiry, the vault uses normal settlement. If the reference timestamp is before `t_active`, early settlement ends the protection with zero payout. Otherwise the vault uses the oracle price at that time or the latest price if absent. For a terminal position it accepts a close price within `close_tol_bps` of that reference. Otherwise it uses the reference. A latest-price fallback here does not set `degraded`.
- **Partial reduction.** While the position is Open and before expiry, `size >= qty` does not trigger early settlement. If `size < qty`, a successful `settle_early` executed before expiry settles the entire protected `qty` using the current ledger timestamp as the reference time. If the position remains Open and settlement is executed at or after expiry, normal expiry settlement applies, even if the reduction occurred earlier. The remaining open position loses this cover once settlement succeeds. Explain this consequence before a trader reduces a protected position.
- **Settlement limitations.** Normal expiry ignores a prior close. Early settlement lacks strict close-time bounds, identity and allowlist rechecks and a close-time average. A late `settle_early` call can still use a pre-expiry close while `settle` uses expiry prices. Together with the starting-mark limitation in Section 4, these can change the payout. Follow the testing and enablement conditions in Section 6.

For Settled (1), display `settle_price` and `payout`. The adverse gap is start minus settlement for LONG and settlement minus start for SHORT. A nonpositive gap pays zero. Otherwise payout in raw units is `min(max_payout, floor(qty × gap / 10000000))`. The vault clears the full reservation, deducts only the payout from capital and transfers positive payouts to the trader. A repeat call fails with AlreadySettled.

`GET /api/settled-events` requires no query parameters and returns an array of objects: `protection_id` (decimal string), `early` and `degraded` (booleans), `txHash` (string). Match rows by `protection_id`. Link the settlement transaction and retain the evidence locally. The endpoint only scans available RPC history.

### Supporting API actions

These actions are not required in every trading UI. Use them for Testnet preparation or manual settlement when needed.

| Request | Purpose |
| --- | --- |
| `POST /api/tx` with `action: "trust"`, `source: "<G-account>"` | Prepare a tUSDC trustline transaction |
| `POST /api/tx` with `action: "settle"` or `"settle_early"`, `source: "<G-account>"`, `id: "<decimal>"` | Prepare an unsigned settlement transaction; use `settle_early` for an eligible early settlement |
| `POST /api/faucet` with `addr: "<G-account>"` | Request 1,000 tUSDC in the demo environment; requires an existing trustline and balance below 1,000 tUSDC |

`/api/tx` returns `tx` (unsigned base64 XDR) or `rejected`; sign and submit the transaction using the same flow above. The faucet returns a payment receipt; confirm `status` before assuming the balance has changed. The recipient does not sign the faucet payment. Confirm availability of the faucet in the agreed Testnet environment.

## 6. Integration Testing

The table lists expected results for the reference implementation, not completed test runs. Use a controlled environment with isolated fixtures and a mock oracle to test specific prices, timestamps, missing records and outliers. On Public Testnet, use the agreed deployment, isolated test accounts and positions, and actual oracle data to verify the integration, wallet signing, settlement and payout. Do not require partners to induce market price movements or oracle failures on Public Testnet. Run controlled cases first. An existing suitable test environment is sufficient; no separate partner mock oracle deployment is required.

| Case | Expected result | Test environment |
| --- | --- | --- |
| Read known and unknown IDs | Compare every Section 4 field with the source trade. Check leading zeros, updated marks, reduced size and atomic close and liquidation records. An unknown ID fails. | Both |
| Buy separately for LONG and SHORT | Use eligible positions and available capacity. Verify lower LONG and higher SHORT boundaries, request-to-quote checks, signed terms, premium plus fee debit, Minted event, Active record and reservation increase by the cap. Reload the UI and recover the same protection ID and status. | Both; wallet signing on Public Testnet |
| Settle each direction | Test a price decrease for LONG and a price increase for SHORT. Check Section 5 arithmetic against the settlement price, trader credit and reserve release. Repeat with favorable, flat and beyond-cap prices for zero, zero and capped payouts. | Both; controlled prices in fixtures only |
| Invalid input or state | Uppercase hex letters in `positionId` on `/api/quote`, excess precision and excess notional give 400. A too-young position fails simulation with PositionTooNew. A changed owner or insufficient size after quoting must prevent purchase. Reject mismatched quote terms before signing and reconcile an interrupted submission before retrying. | Both; controlled fixtures for changes between quote and purchase |
| Authorization and limits | Reject unsigned purchases, expired quotes, duplicate cover and excess wallet or pool exposure. Verify no new record or tUSDC debit. | Both, with isolated accounts and capacity |
| Timing and recovery | Expect NotExpired before expiry and NotClosed for early settlement of an unchanged open position. Test stale retries and degraded fallback. A second settlement cannot pay twice. | Both; stale and degraded scenarios in controlled fixtures |
| Close or liquidate | For a close timestamp before `t_active`, expect Settled (1) with zero payout when processed through `settle_early`. At or after `t_active` but before expiry, test a close price within tolerance and an outlier against the reference. Verify the Keeper transaction and early flag. | Both; controlled prices and exact timing in fixtures |
| Reduce after activation | Before expiry, expect NotClosed when an Open position has `size >= qty`. When `size < qty`, execute early settlement before expiry and verify settlement of the entire protected quantity using the execution timestamp. Repeat in a separate fixture where the position remains Open but settlement executes at or after expiry: expect normal expiry settlement even though the reduction occurred before expiry. Verify the settlement price, `early` flag, payout, Settled status and reserve release in both cases. | Both; delayed execution scenario in controlled fixtures |

### Integration acceptance

**Phase 1: Technical integration and preliminary E2E testing.** Connect the Position Interface, Worker API, trading UI and wallet. Verify the intended Testnet environment before running transactions. Run preliminary end-to-end tests with isolated test accounts and positions using the current implementation. This phase does not require completion of the entire SOW3 scope.

**Phase 2: Final acceptance.** TOSBI must verify the settlement safeguards below, including regression coverage for the agreed partial reduction behavior, passing regression and full CI evidence, and the deployed WASM hash matching the tested build. The test matrix above describes baseline behavior. Before final E2E, both teams must update the affected expected results to match the reviewed settlement rules in the tested revision and rerun the relevant cases, including the new safeguards. Baseline results are not evidence that the updated implementation passes. Run final partner E2E tests against the verified deployment. Keep purchases on partner positions outside controlled tests disabled until these acceptance checks pass.

Required settlement safeguards:

- A pre-expiry close must follow the close path even if processed after expiry. A failed position read must leave expiry settlement available.
- Validate close prices against a close-time average without a latest-price fallback. Require `t_mint < close_ts <= now`, unchanged owner, asset and direction, and an eligible source.
- Require the starting mark to fall within the agreed `mark_tol_bps` of a timestamp-validated Reflector record. Confirm freshness and rounding rules with TOSBI.

For expiry runs, measure settlement time from expiry. Target settlement within five minutes of expiry. Oracle delays and the Keeper processing limits in Section 7 can extend the wait. For each run, record the network, contract IDs, build, ledger, position and protection IDs, transaction hashes, events and before/after balances. Accept a scenario only when ledger evidence matches the expected state and amount.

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

Read the current `config.params` and `/api/vol-tables` before testing. The settlement window spans 300–1800 seconds in the reference source.

The reference Keeper configuration scans up to 10 protection records and attempts at most one settlement per scheduled run. Settlement may take longer when many protections become eligible at the same time.

Before preliminary E2E transactions, obtain the partner Worker URL and Position Interface contract ID. Compare Section 5 state with direct vault reads, verify the deployed WASM hash against the reviewed baseline build and confirm Keeper activity for settlement tests. Before final acceptance E2E, verify that the deployed WASM matches the tested build with the required settlement safeguards. Follow the enablement conditions in Section 6.

Source references at the reviewed revision (repository access may be required) include the [Position Interface](https://github.com/TOSBI-PROJECT/tosbi/blob/8329542ff8bd2cf49f702d80b8898d7d407aa7c8/contracts/protection/src/position.rs), [mock contract](https://github.com/TOSBI-PROJECT/tosbi/blob/8329542ff8bd2cf49f702d80b8898d7d407aa7c8/contracts/mock-perpdex/src/lib.rs), [vault](https://github.com/TOSBI-PROJECT/tosbi/blob/8329542ff8bd2cf49f702d80b8898d7d407aa7c8/contracts/protection/src/lib.rs), [Worker routes](https://github.com/TOSBI-PROJECT/tosbi/blob/8329542ff8bd2cf49f702d80b8898d7d407aa7c8/pricer/src/worker.ts) and [E2E scenarios](https://github.com/TOSBI-PROJECT/tosbi/blob/8329542ff8bd2cf49f702d80b8898d7d407aa7c8/pricer/scripts/e2e.ts).
