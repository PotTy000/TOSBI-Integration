# PerpDEX Testnet guide review

Documentation review only. No partner sign-off, CI result, deployment attestation or executed integration test. SOW2 completion is owner-reported. Official Instaward_SOW2_TOSBI defines the mock MVP, oracle settlement and Keeper payouts. It does not certify a partner deployment.

## Sources and checkpoints

Docs started at 21352cc7843108a0e44095dbdfa05b27431f197b771ca196aad011ffa652fa84 on docs/update-issues-22-25. Read AGENTS.md, WORK_TASK.md and github-issues-reference.md (draft requirements). Source TOSBI-PROJECT/tosbi sow2-implementation HEAD matched 8329542ff8bd2cf49f702d80b8898d7d407aa7c8. Paths below use V = contracts/protection/src, W = pricer/src, T = docs in tosbi-tdd-main.zip (ba7e8bbf93fe3e7350a0a583646bc9a7b00adec5, AGENTS.md and README.md reviewed). TDD README targets older 13b65c8. Use pinned code for behavior.

Gate order is accuracy, completeness, clarity, consistency, relevance, safety disclosure, source verification. P = PASS for documentation, B = BLOCKED for the named dependency. Each row records the finding and result after revision and second review. All seven sections saved and reviewed through c51a2d4. Final revisions below supersede that checkpoint.

| Section and source map | Gates | Finding and recheck |
| --- | --- | --- |
| 1 · SOW2 deliverables 1–3, T/architecture.md components, V/lib.rs buy and settle, pricer/scripts/e2e.ts, #32/#38 | P P P P P P P | Minor · “independently” obscured price inputs. Named oracle and position data. Checked mock scope and capped payout. |
| 2 · T/architecture.md lifecycle, T/keeper.md loop, W/worker.ts, keeper.ts, V/lib.rs, #22 | P P P P P P P | Major · Keeper arrow could imply privileged settlement. Verified both methods lack caller restriction and made permissionless execution explicit. |
| 3 · W/service.ts, worker.ts state, pricer/scripts/e2e.ts trust, T/deployment.md, #22/#37 | P B P P P P B | Major · Wallet funding alone missed owner binding and locked funds. Rechecked trader = pos.owner and capital minus locked. Partner, funding and environment pending (D2–D3). |
| 4 · V/position.rs, lib.rs, test/binding.rs, test/early.rs, contracts/mock-perpdex/src/lib.rs, T/smart-contract.md PerpDEX interface, #22/#24/#38 | P P P P P P P | Major · Undefined mark reference could imply oracle validation. Named quote mark and checked denominator. Matched all ten fields and types, protected Option syntax from HTML rendering. Partner ABI remains untested. |
| 5 · W/worker.ts routes, service.ts makeQuote, quote.ts, chain.ts submit, keeper.ts, V/lib.rs finish, oracle.rs, pricer/test/service.test.ts, T/api.md, #25/#26/#32/#38 | P P P P P P P | Major · Missing late-call distinction and ambiguous success. Traced settle vs settle_early and receipt branches again. Checked all routes. TDD generic 200 rejection includes detail, quote catch omits it. TDD u64 read is limited to 19 digits by Worker. No SDK or history API assumed. |
| 6 · V/test/{binding,early,settle}.rs, pricer/test/keeper.test.ts, pricer/scripts/e2e.ts, T/testing.md and T/sow3-mainnet.md conformance, #24/#38 | P B P P P B B | Major · Revised the draft one-unit expectation after owner approval of the baseline whole-cover rule. Rechecked strict threshold and scoped debit to tUSDC. D4 blocks acceptance, no suite execution claimed. |
| 7 · README.md deployment, pricer/wrangler.jsonc, W/service.ts, V/lib.rs Params and window_for, T/deployment.md, #21/#23/#31 | P B P P P P B | Major · “demo uses” implied live confirmation. Matched mock, issuer and vault to configuration and explicitly qualified runtime. No launch caps inferred. Demo snapshot verified in the follow-up below. D3–D4 remain open for partner acceptance. |

## Final Cross-section Review

Technical pass · PASS for the documented baseline. Major finding in §§4–6 resolved. The read parser allows uppercase hex, makeQuote requires lowercase and the test incorrectly called the field a quote ID. Rechecked positionId, position_id and the decimal receipt ID. Qualified the Keeper schedule against wrangler.jsonc. Rechecked early fallback (degraded remains false), activation, expiry and reserve release against V/lib.rs and V/test/early.rs. SOW2 describes a two-hour fallback and five-minute target. The code reads stale_max and still requires a last price. The target is no guarantee.

Partner walkthrough · PASS with external dependencies. Traced discovery, isolated source selection, account and trustline, ABI, terms, signer, receipt, settlement and ledger evidence. Major finding in §5 resolved by retaining the hash before submit so a timeout can be reconciled. Distinguished payout result from purchase ID and nested rejected.needs. Checked diagram edges against calls and kept mock actions separate. Draft #24–26 capabilities are unnecessary for this HTTP flow.

Runtime acceptance · BLOCKED for partner positions. Initial web retrieval yielded no usable payload. See the follow-up below for subsequent read-only demo observations. No transactions, faucet calls, test runs or deployment changes. Static test inspection cannot establish deployed behavior. See [open items](unresolved-decisions.md).

## Final Editorial Review

PASS for English documentation. Replaced “expose Section 4 directly” with “expose the interface in Section 4 directly” and “Show the binding limit” with “Explain which limit blocked the purchase.” Rechecked the revised paragraphs against the technical pass. Preserved code spans, signatures, numeric thresholds, error semantics and the real-position restriction. Checked seven headings in order, table widths, JSON parsing, 64-character ID, 125 tUSDC example, API paths and pinned source paths. No new runtime claims. Awaiting owner review.

## Decision and runtime follow-up · 15 December 2026

- **D1 closed.** The owner chose the SOW2 partial reduction rule over the draft #38 reduction requirement. Checked the strict `size < qty` threshold and whole-protection settlement at the pinned baseline. The close-time, identity and oracle requirements in draft #38 remain separate. Original issue reference preserved.
- **D2 discovery.** The owner confirmed the guide should assume no specific partner. Partner-specific information belongs in the integration checklist.
- **D3 partially verified.** Public GET state and vol-tables returned JSON for the demo. Vault, mock PerpDEX, token and oracle matched the repository references. GET keeper/runs returned a run starting at 2026-12-15T10:23:48.000Z with zero settled and zero failures, which establishes one logged run. The reference RPC returned the Testnet passphrase. Partner configuration, direct comparison with chain state and deployed WASM identity remain to be verified.
- **Re-review.** Section 5 states the consequence of a reduction and Section 6 expects the same behavior in the isolated fixture. Section 7 labels the demo values with the observation date. Confirmed the seven-section structure and retained the D4 real-position gate. No test or transaction was executed.

## Independent review follow-up

- **R1 resolved (owner approved, Option A).** Sections 1, 5, 6 and 7 and D4 distinguish technical integration and isolated controlled Testnet tests from acceptance and enablement for partner traders outside controlled tests. Preserved the existing settlement limitations, regression requirements, deployment verification and D1 whole-cover rule. No change to source code or settlement policy. No new runtime or test claims. Basis: SOW2 scope, pinned baseline `8329542ff8bd2cf49f702d80b8898d7d407aa7c8` (`contracts/protection/src/lib.rs`, `pricer/src/worker.ts`, `pricer/src/keeper.ts`) and draft issue #38. R2–R8 remain open for independent review.
- **R2 resolved (owner approved, Option A).** Section 5 now documents core partner-facing request/response schemas, grouped fields, JSON encodings, transaction outcomes and optional supporting actions. Administrative, mock-management and Keeper monitoring APIs are not expanded. Compared `pricer/src/worker.ts`, `quote.ts`, `service.ts`, `pricing.ts`, `chain.ts`, `risk.ts`, `contracts/protection/src/lib.rs`, `position.rs`, `pricer/vol-tables/XLM.json`, `pricer/test/service.test.ts` and `pricer/scripts/e2e.ts` at baseline `8329542`; TDD `AGENTS.md` and `docs/api.md` at `ba7e8bb`. Noted quote-specific rejection shape and vol-table fallback mismatch. R3, R5–R6 and R8 remain for review; R4 and R7 overlap with additions here and will be checked before closure. No runtime or test execution claims.
