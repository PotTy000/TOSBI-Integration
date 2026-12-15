# Open decisions and verification

## D1 · Partial reduction policy — sections 4–6

TOSBI product and contract leads must decide how much cover remains after reduction. V/lib.rs settle_early and test/early.rs b9 settle the entire protection below qty. Draft #38 leaves two alternatives. Ignore reductions while size remains at least qty and explicitly define the below-qty rule, or settle only the shortfall pro rata and keep the balance active. The first condition alone already holds and cannot resolve the below-qty case. Require an approved rule for both sides of the threshold and a one-unit regression test. Keep partner purchases disabled.

## D2 · Partner and funding — sections 2–4 and 7

Which PerpDEX, position source and capital provider will participate? #22 and #37 contain no confirmed selection. Both teams must confirm the technical contact, Native or adapter choice, source ID, symbols, funding responsibility and available capacity. Use the mock for discovery until then.

## D3 · Environment evidence — sections 3, 5 and 7

TOSBI operations must verify the intended Worker origin, RPC, account and token settings, vault and source IDs, parameters, buckets, allowlisting and Keeper activity. Repository defaults alone cannot authorize a connection. Supply a dated state comparison with direct chain reads and a reviewed build hash. Continue fixture work independently.

## D4 · Settlement readiness — sections 4–7

TOSBI engineering must specify the oracle freshness and tolerance arithmetic left open by #38, verify all Section 6 safety cases including D1, provide passing regression and full CI evidence, and match the upgraded Testnet WASM to the tested revision. Both teams must then verify isolated partner E2E receipts. The baseline lacks these safeguards. No real-position enablement or interface freeze on this evidence.
