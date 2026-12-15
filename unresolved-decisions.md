# Open decisions and verification

## D2 · Partner discovery — sections 2–4 and 7

The guide covers any compatible PerpDEX. Once a partner is identified, both teams confirm the technical contact, Native or adapter choice, source ID, symbols, funding responsibility and capacity. No partner selection is required to review this guide or explore the mock flow.

## D3 · Environment evidence — sections 3, 5 and 7

The demo Worker returned state, volatility buckets and a Keeper run on 15 December 2026. The RPC confirmed the Testnet passphrase. TOSBI operations must still verify the intended partner Worker origin, RPC, account and token settings, vault and source IDs, parameters, buckets, allowlisting and Keeper activity. Repository defaults alone cannot authorize a connection. Supply a dated state comparison with direct chain reads and a reviewed build hash. Continue fixture work independently.

## D4 · Settlement readiness — sections 4–7

Phase 1 (technical integration): compatibility checks, UI and API integration, and preliminary partner E2E tests with isolated accounts and positions can proceed on the current baseline after D3 environment verification. These tests are not final acceptance.

Phase 2 (final acceptance): TOSBI engineering must specify the oracle freshness and tolerance arithmetic left open by #38, verify all Section 6 safety cases including regression coverage for the agreed partial reduction policy, provide passing regression and full CI evidence, and match the Testnet WASM to the tested revision. Before final E2E, both teams must update affected baseline test expectations to match the reviewed settlement rules and rerun the relevant cases and new safeguards. Both teams must then run final partner E2E tests against that verified deployment and check transaction receipts and ledger evidence. Baseline evidence cannot establish that the updated implementation passes. The baseline lacks the remaining safeguards. Enable purchases for partner traders outside controlled tests only after final acceptance. No interface freeze is established by the current evidence.
