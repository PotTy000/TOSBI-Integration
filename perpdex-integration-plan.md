# Partner PerpDEX technical integration plan

> **Draft for review.** Owners to confirm: `marcgessies` and `kent872` (chat handles; add their GitHub logins here once they join the org). Sign-off is tracked in issue #37.

**Goal:** one partner PerpDEX offers TOSBI protection to its traders on Stellar mainnet. The partner exposes its positions to the vault and provides the protection capital as vault owner; TOSBI runs the pricer, keeper and indexer; settlement prices come from Reflector. This plan covers the technical work on both sides, in order, with the checks that gate each step. Mainnet design details are in [sow3-mainnet.md](sow3-mainnet.md).

## Who builds what

| Area | Partner PerpDEX | TOSBI |
| --- | --- | --- |
| Position read | Implements `get_position` natively, or deploys an adapter contract (D-7) | Freezes interface v1; ships the conformance suite (#24) |
| Close and liquidation data | Sets `status`, `close_price` and `close_ts` in the same transaction that ends a position; lowers `size` on partial close | Validates close data on settlement (#38) |
| Allowlisting | Holds one of the two admin signer keys (#29) | Proposes `Change::Perpdex(partner, true)`; both sign |
| Capital | Treasury account becomes vault `owner`, deposits the pool, receives `share_pdx_bps` of fees | Sets launch limits (D-6, #21) |
| Trader interface | Adds the Protect action and Protected badge to its UI (#32) | Ships the TypeScript SDK (#25) and the worker API |
| Operations | Notifies TOSBI before any contract upgrade or pause | Runs pricer, keeper, indexer; alerts and runbooks (#31) |

## Interface v1 (what the partner can rely on)

- **Read call:** `get_position(position_id: BytesN<32>) -> Position`, with the field names, types and enum numbers in [smart-contract.md](smart-contract.md#perpdex-interface-position-adapter). Unknown id: panic or error (TOSBI calls it with `try_`).
- **Units:** sizes and prices are `i128` with 7 decimals. Asset symbols must equal the vault's enabled assets (`XLM`, `BTC`, `ETH`).
- **Lifecycle:** `Open` → `Closed` or `Liquidated`, never back. `open_ts` set at open. A partial close lowers `size` and keeps `Open`.
- **Purchase checks** the partner's traders will see as errors: position unavailable, not open, owner, asset, direction, size (codes 29 to 34), mark moved more than 0.5% (19), position younger than 60 s (20), already covered (21).
- **API and SDK** the partner UI calls: `POST /api/quote`, `POST /api/tx`, `POST /api/submit`, protection status and history ([api.md](api.md), SDK in #25).
- **Events** the partner can index: `Minted(id, trader, …)` and `Settled(id, price, payout, early, degraded)`.

### Settlement rules that change before integration (#38)

These come from the December security review and alter what a partner position means to TOSBI. They must land, and be tested, before the conformance suite is frozen:

1. **A partial close no longer settles the whole cover at spot.** Today a 1-stroop `reduce` lets the trader exercise the full cover at the moment of their choosing. Either ignore partial closes until size falls below the covered quantity by a real margin, or settle only `qty − size` pro rata and keep the rest active.
2. **A closed position settles on the close, even after expiry.** `settle` reads the position and takes the close path if `close_ts < t_expire`.
3. **Close prices come from the oracle TWAP ending at `close_ts`**, not from a single record or `lastprice`. The partner's `close_price` is used only within `close_tol_bps` of that TWAP.
4. **Close data is bounded:** `t_mint < close_ts ≤ now`; owner, asset and direction must still match; a delisted PerpDEX's close data is ignored.
5. **The start price is checked against the oracle.** Today `p_start` is the partner's own mark price, while settlement uses Reflector. If the partner's mark sits above Reflector, a LONG cover is worth money the moment it is bought. `buy_protection` must also require `|p_start − Reflector price| ≤ mark_tol_bps`.

## Integration options (decision D-7, #22)

| | A: native `get_position` | B: adapter contract |
| --- | --- | --- |
| Partner effort | Add one read function to their contract | Write and deploy a contract that reads their storage |
| Audit surface | Smallest | Adds a contract both sides must trust and audit |
| Upgrade risk | Partner upgrades change TOSBI behaviour | Adapter can be frozen even if the partner upgrades |
| Choose when | The partner can ship a contract change | The partner's contract is frozen or audited already |

## Phases

| Phase | When | Work | Done when |
| --- | --- | --- | --- |
| 0. Prerequisites | Before partner work | Merge `sow2-implementation` to `main`; settlement rule fixes (#38); vault hardening from the review (#23); decisions D-6, D-7, D-8 | #38 merged with tests; decisions recorded |
| 1. Discovery | Week 1 | Technical call with the partner: position storage, id format, decimals, mark price source, liquidation flow, upgrade and pause powers, admin keys; agree fee share and capital amount | Answers to the questions below written into this page; D-7 decided |
| 2. Build on testnet | Weeks 1 to 2 | Partner implements `get_position` or the adapter on testnet; runs the conformance suite (#24); TOSBI allowlists the partner's testnet contract on the testnet vault; staging worker points at it; SDK wired into the partner UI (#25, #32) | Conformance suite green against the partner's contract |
| 3. End-to-end testnet | Week 2 | Scripted scenarios below on the partner's testnet, both teams watching | Every scenario passes; transactions recorded |
| 4. Mainnet readiness | Week 3 | Signer split (#29), launch limits (#21), oracle check (#27), mainnet worker (#28), deploy dry run (#30), keeper alerts (#31), terms (#33) | Launch checklist in sow3-mainnet.md ticked |
| 5. Launch | Weeks 3 to 4 | Go-live (#34) with guarded limits; first small purchase and settlement; metrics (#26, #35) | First real settlement paid and recorded |

## End-to-end scenarios (phase 3)

| Scenario | Expected |
| --- | --- |
| Open LONG, buy cover, hold to expiry with price below `p_start` | Keeper settles on the expiry TWAP; payout = `min(qty × gap, max_payout)` |
| Same with SHORT and price above `p_start` | Mirror payout |
| Close after `t_active` | Settled early on the TWAP ending at `close_ts`, within 1 minute of the keeper seeing it |
| Close before `t_active` (5 minutes) | Settled with payout 0 |
| Liquidation by the partner (not owner-signed) | Same as close, `Liquidated` status |
| Partial close | Behaviour chosen in #38; no full payout from a dust reduction |
| Buy with each wrong field (owner, asset, direction, size, age, mark) | Errors 29 to 34, 19, 20 |
| Partner contract paused or failing | Expiry settlement still works (`settle` does not need the position to read) |
| Partner mark differs from Reflector by more than 0.5% | Purchase rejected (#38 rule 5) |

## Questions for the partner

1. How are positions stored and identified, and can the id fit `BytesN<32>`?
2. Which price is `mark_price`, and how far can it drift from Reflector's XLM, BTC and ETH feeds?
3. How do liquidations happen, and who signs them?
4. Can the contract be upgraded or paused, by whom, and with what notice?
5. Can you add a read-only `get_position` (option A), or do you prefer an adapter (option B)?
6. How much capital will the treasury provide at launch, and what fee share do you expect?
7. Who holds your admin signer key, and how do you sign multisig transactions?
8. Which testnet contract and UI environment can we integrate against, and from when?

## Risks

| Risk | Mitigation |
| --- | --- |
| Partner upgrades its contract and changes close data | Partner notifies TOSBI; upgrades treated as a governance event; option B freezes the adapter |
| Partner mark price diverges from Reflector | #38 rule 5; launch with one asset where both agree |
| Settlement rules change after the partner builds | Freeze interface v1 after #38 merges, before phase 2 |
| Mainnet before the audit | Guarded launch limits (D-6); pause by owner or operator |
| Keeper capacity (1 settlement a minute on the free plan) | Paid plan and due-first scheduling before launch (review finding, #31) |
