# GitHub Issues — TOSBI Integration Reference

Nguồn duy nhất của bản ghi này: 16 ảnh GitHub Issues do người dùng cung cấp ngày 2026-12-15 (IMG_0231.png–IMG_0246.png). Đây là requirements ghi nhận từ ảnh, không phải xác nhận implementation, deployment hoặc trạng thái live. Các issue hiển thị Backlog, Draft và milestone Sprint 3 (SOW 3); phạm vi cần được xác nhận trước khi áp dụng.

## Issue #22 — Decision: launch partner and how it exposes positions (D-7)

- Nguồn: IMG_0231.png, IMG_0232.png.
- Labels: contract, decision, draft.
- Week: 1 of Sprint 3. Depends on: none.
- TDD: `smart-contract.md#perpdex-interface-position-adapter`, `sow3-mainnet.md#partner-conformance-suite-24`.

TOSBI chỉ đọc position qua `get_position(position_id) -> Position`. Chọn launch partner và phương án tích hợp.

- Native: partner thêm `get_position` với đúng field names và enum numbers; audit surface nhỏ nhất.
- Adapter: contract nhỏ do partner sở hữu đọc state của PerpDEX và ánh xạ sang `Position`; audit surface lớn hơn; phải bảo đảm `close_price` và `close_ts` đúng khi position kết thúc.
- Cả hai phương án: asset symbols khớp assets được enable trong vault; sizes và prices có 7 decimals; có `open_ts`; partial close làm giảm `size`.
- Ghi quyết định D-7: partner, phương án, testnet contract ID và integration contact.

## Issue #23 — Contract: pre-mainnet hardening review and tagged release

- Nguồn: IMG_0233.png, IMG_0234.png.
- Labels: contract, draft.
- Week: 1 of Sprint 3. Depends on: none.
- TDD: `smart-contract.md`, `testing.md`.

Review Protection Vault theo checklist trước mainnet; freeze tagged release và ghi WASM hash. Internal review cho đến Build Award, chuẩn bị package cho auditor.

- Review authorization của mọi entry point (`require_auth` đúng address); integer overflow trong qty × gap và capacity sums với mainnet values (BTC prices, 50k USDC amounts); rounding (payout down, premium up); TTL cho mọi persistent key mà protection 7 ngày phụ thuộc; reentrancy qua token và PerpDEX calls; oracle/PerpDEX call failures; pause scope và upgrade path.
- Mỗi finding có failing test trước khi sửa.
- Mở rộng c5 (random sequences keep full backing) với mainnet-sized amounts.
- Tag v1.0.0 trong tosbi; ghi WASM hash từ `stellar contract build` vào README và `docs/sow3-mainnet.md`.
- Viết threat model và invariants list ngắn tại `tosbi/docs/` cho audit.

## Issue #24 — Partner kit: conformance test suite for get_position

- Nguồn: IMG_0235.png, IMG_0236.png.
- Labels: contract, docs, draft.
- Week: 1 of Sprint 3. Depends on: #22.
- TDD: `sow3-mainnet.md#partner-conformance-suite-24`, `smart-contract.md#perpdex-interface-position-adapter`.

Cung cấp test suite để partner kiểm tra TOSBI đọc đúng contract hoặc adapter trước mainnet; dùng làm reference cho các PerpDEX khác.

- Crate `contracts/conformance` (tests only); nhận partner contract WASM, register trong Soroban test env; partner implement trait nhỏ cho open/reduce/close/liquidate.
- Kiểm tra field names và enum numbers decode đúng; owner/asset/direction khớp opened position; size/prices có 7 decimals; mark_price cập nhật theo oracle; open_ts được set; close_price và close_ts được set trong cùng transaction kết thúc position; partial close giảm size; unknown id thất bại (không trả position hợp lệ).
- Chạy với `contracts/mock-perpdex` trước (phải pass); giao cho partner với README một trang.

## Issue #25 — SDK: TypeScript client for quotes, purchases and protections

- Nguồn: IMG_0237.png, IMG_0238.png.
- Labels: api, draft.
- Week: 1 to 2 of Sprint 3. Depends on: none (theo issue).
- TDD: `sow3-mainnet.md#typescript-sdk-25`, `api.md`, `smart-contract.md#errors`.

SDK TypeScript nhỏ cho quote, purchase và tracking, không cần partner tự triển khai Worker API hoặc contract encoding.

- Package tại `tosbi/sdk`, tên cần thống nhất (ví dụ `@tosbi/sdk`), ESM, browser và Node.
- Functions theo bảng TDD: `getQuote()` và `submit()` dùng Worker API; `getProtection()` và `vaultState()` dùng generated Stellar contract bindings; `listProtections()` dùng Indexer API #26.
- Typed error class cho mỗi contract error name, từ cùng `ERRORS` list trong `pricer/src/chain.ts`.
- SDK không giữ keys; trả unsigned transactions để trader ký bằng wallet.
- Tests first với fake fetch, một E2E run trên testnet, README có ví dụ 20 dòng thêm Protect button.

## Issue #26 — Indexer: protections and settlements in D1, and the metrics API

- Nguồn: IMG_0239.png, IMG_0240.png.
- Labels: api, database, draft.
- Week: 1 to 2 of Sprint 3. Depends on: none.
- TDD: `sow3-mainnet.md#indexer-tables-d1-26`, `sow3-mainnet.md#metrics-api-26`, `database.md`.

Theo issue, Stellar RPC giữ events khoảng 7 ngày. Index Minted và Settled events vào D1 để cung cấp trader protection history và SOW3 adoption metrics (purchases, unique/repeat traders, premiums, payouts, loss ratio).

- Migration `pricer/migrations/0002_indexer.sql` theo tables TDD; amounts lưu decimal strings.
- Cron mỗi phút: `getEvents` cho vault từ saved ledger cursor; upsert protections khi Minted và đọc remaining fields từ `protection(id)`; update khi Settled (price, payout, early, degraded, tx). Lưu cursor sau cùng để crash dẫn đến replay thay vì mất events.
- `GET /api/protections?trader=G...` và `GET /api/metrics?from=&to=`.
- Cùng conventions với keeper routes: GET only, bound SQL params, limit qua parseLimit.
- Tests first: event-to-row mapping với fixtures; metrics với seeded table; repeat trader là trader có hơn một purchase trong query window.
- Backfill: first run bắt đầu từ deploy ledger của vault.

## Issue #31 — Keeper: mainnet operations, alerts and runbooks

- Nguồn: IMG_0241.png, IMG_0242.png.
- Labels: draft, keeper, ops.
- Week: 2 of Sprint 3.
- Depends on: các sprint-2 issues từ #3 (Keeper run/settlement logs) đến #5 (Worker keeper log API) — run log.
- TDD: `keeper.md`, `sow3-mainnet.md#mainnet-readiness-plan-sow-section-8`.

Keeper ngừng hoạt động trên mainnet khiến trader phải chờ payout. Cấp vốn fee account, monitor và bảo đảm team có thể settle thủ công.

- Cấp XLM cho keeper fee account; alert dưới threshold (cron check logs warning, Cloudflare notifications hoặc email).
- Alert nếu run có failures trong hơn N phút liên tiếp hoặc không có run row trong 5 phút.
- Script `pricer/scripts/settle-due.ts <rpc> <vault>` settle mọi active protection đã expired hoặc position đã đóng, từ bất kỳ funded key nào, để dùng khi worker down.
- Runbooks `tosbi/docs/runbooks.md`: oracle outage (OracleStale/degraded, khi nào pause), pausing sales, key rotation, payouts sau outage.

## Issue #32 — Partner: protection inside the partner's trading interface

- Nguồn: IMG_0243.png, IMG_0244.png.
- Labels: draft, frontend.
- Week: 2 to 3 of Sprint 3. Depends on: #22, #24, #25.
- TDD: `sow3-mainnet.md#typescript-sdk-25`, `architecture.md#protection-lifecycle`.

Tích hợp quote/buy/status flow qua SDK trong trading interface của partner, testnet trước rồi mainnet.

- Protect action trên open position: duration và depth → getQuote → premium, fee, payout cap, countdown 30s → wallet ký buy_protection.
- Protected badge trên covered positions với expiry và payout cap; sau settlement hiển thị payout và tx link.
- Message riêng theo rejection, cùng mapping với demo.
- Làm trong partner codebase dưới review của partner; TOSBI-specific code nằm trong SDK.

## Issue #37 — Plan: partner PerpDEX technical integration, review and own

- Nguồn: IMG_0245.png, IMG_0246.png.
- Labels: decision, draft.
- Plan: `docs/perpdex-integration-plan.md`.
- Owners to confirm: marcgessies và kent872 (chat handles); bổ sung GitHub logins khi vào org.
- Dependencies: #22 (partner/integration option) và #38 (settlement rules). Nội dung chi tiết của #38 không nằm trong 16 ảnh của bản ghi này.

Review, complete và own technical plan cho tích hợp một partner PerpDEX trên Stellar mainnet: phân công hai bên, interface v1, settlement rules cần sửa trước tích hợp, phases/exit criteria, E2E scenarios và questions for the partner.

- [ ] Đọc plan, kiểm tra interface v1 và settlement rules với code trên sow2-implementation; sửa nội dung sai.
- [ ] Điền answers vào Questions for the partner sau discovery call.
- [ ] Bổ sung ngày cho phases khi biết Sprint 3 start.
- [ ] Xác nhận owners và partner technical contact trong header.
- [ ] Sign off bằng comment tại issue này, sau đó freeze interface v1 (không thay field/rule nếu không có version mới).

Các checkbox chưa được đánh dấu trong ảnh.
