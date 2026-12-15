# GitHub Issues — PerpDEX Integration Reference

> Ghi chú nội bộ cho các session làm việc về TOSBI SOW2/SOW3. Không phải tài liệu hướng dẫn tích hợp dành cho partner, không thay thế issue gốc và không xác nhận implementation đã hoàn thành.

## 1. Nguồn và cách sử dụng

- Nguồn: 10 ảnh chụp GitHub Issues do người dùng cung cấp ngày 2026-12-15: `IMG_0218.png` (Issue #37), `IMG_0219.png` và `IMG_0220.png` (Issue #38), `IMG_0221.png` (Issue #22), `IMG_0222.png` (Issue #23), `IMG_0224.png` (Issue #24), `IMG_0226.png` (Issue #32), `IMG_0227.png` (Issue #25), `IMG_0228.png` (Issue #26), `IMG_0229.png` (Issue #21).
- Bổ sung 8 ảnh do người dùng cung cấp ngày 2026-12-15: `IMG_0231.png`–`IMG_0232.png` (#22), `IMG_0233.png`–`IMG_0234.png` (#23), `IMG_0235.png`–`IMG_0236.png` (#24), `IMG_0237.png`–`IMG_0238.png` (#25). Các ảnh mới hiển thị đầy đủ Description và Guideline của bốn issue này, đồng thời xác nhận ghi chú Draft.
- Bổ sung 8 ảnh do người dùng cung cấp ngày 2026-12-15: `IMG_0239.png`–`IMG_0240.png` (#26), `IMG_0241.png`–`IMG_0242.png` (#31), `IMG_0243.png`–`IMG_0244.png` (#32), `IMG_0245.png`–`IMG_0246.png` (#37). Các ảnh này hiển thị Description và Guideline của bốn issue; #37 hiển thị toàn bộ checklist.
- Cả mười issue hiển thị trạng thái Backlog trong ảnh. Issue #22, #23, #24, #25, #26, #31, #32, #37 và #38 có ghi chú Draft trước khi tài liệu SOW3 được chốt. #37 chỉ hiển thị câu đầu của ghi chú; các issue #22–#26, #31 và #32 yêu cầu xác nhận scope trước khi bắt đầu.
- Chưa xác minh trực tiếp URL/repository chứa issue gốc, comments, lịch sử thay đổi hoặc trạng thái hiện tại qua GitHub.
- Khi làm việc với PerpDEX Integration, đọc file này cùng [AGENTS.md](AGENTS.md), [perpdex-integration-plan.md](perpdex-integration-plan.md), [perpdex-testnet-integration-guide.md](perpdex-testnet-integration-guide.md), TDD, SOW chính thức và live source code.
- Nội dung dưới đây ghi lại requirements từ ảnh; không phải bằng chứng đã merge, test, deploy hoặc freeze interface. Nếu issue gốc thay đổi hoặc nguồn mâu thuẫn, xác minh lại và hỏi người dùng.

## 2. Issue #37 — Plan: partner PerpDEX technical integration, review and own

### Description

Review, complete và chịu trách nhiệm về technical plan tích hợp một partner PerpDEX với TOSBI trên Stellar Mainnet. Plan bao gồm:

- Who builds what: phân định công việc giữa hai bên.
- Interface v1.
- Những settlement rules phải thay đổi trước khi tích hợp.
- Các phase và điều kiện hoàn thành từng phase.
- End-to-end scenarios.
- Các câu hỏi cần trao đổi với partner.

### References và dependencies

- Nguồn: `IMG_0218.png`; bổ sung `IMG_0245.png` và `IMG_0246.png`.
- Status: Backlog (theo ảnh); labels: `decision`, `draft`; milestone: Sprint 3 (SOW 3).
- Draft: written before the SOW 3 document is final.
- Plan gốc: `docs/perpdex-integration-plan.md`. Bản tham chiếu trong repository này: [perpdex-integration-plan.md](perpdex-integration-plan.md).
- Owners to confirm: `marcgessies`, `kent872` (chat handles); bổ sung GitHub logins vào plan khi họ gia nhập organization.
- Issue #22 — Decision: launch partner and how it exposes positions (D-7): lựa chọn partner và integration option.
- Issue #38 — Contract: settlement rules for real partner positions (review H-1, M-1, M-2): settlement rules.

### Guideline / checklist

- [ ] Đối chiếu interface v1 và settlement rules với code trên branch `sow2-implementation`; sửa những nội dung sai trong plan.
- [ ] Sau discovery call, bổ sung câu trả lời của partner vào phần "Questions for the partner".
- [ ] Bổ sung ngày cụ thể cho các phase khi biết ngày bắt đầu Sprint 3.
- [ ] Xác nhận owners và technical contact của partner trong header của plan.
- [ ] Sign off bằng comment tại Issue #37, sau đó freeze interface v1: không thay đổi field hoặc rule nếu không tạo version mới.

Các checkbox trong ảnh chưa được đánh dấu. Không suy ra trạng thái thực tế hiện tại từ bản ghi này.

## 3. Issue #38 — Contract: settlement rules for real partner positions (review H-1, M-1, M-2)

### Description

December security review phát hiện Early Settlement và close handling có thể cho phép trader hoặc partner contract chọn mức giá có lợi khi tích hợp real positions. Các rules này định nghĩa cách TOSBI hiểu position của partner, nên phải được sửa và test trước khi freeze interface v1 và trước khi partner triển khai dựa trên interface đó.

- Status: Backlog (theo ảnh); Draft trước khi SOW3 document được chốt.
- Proofs of concept: P1–P3 và P8 từ security review.
- Week: trước Sprint 3 phase 2.
- Depends on: none.
- TDD references: `perpdex-integration-plan.md` (settlement rules), `smart-contract.md` (early settlement).

### Guideline — tests first

Viết failing test cho từng rule trong `contracts/protection/src/test/early.rs` hoặc `contracts/protection/src/test/settle.rs` trước, sau đó sửa `contracts/protection/src/lib.rs`.

### Rule 1 — Partial reduce

- Vị trí liên quan: `lib.rs`, `settle_early`, nhánh `reduced`.
- Một lần `reduce` chỉ 1 stroop không được dẫn đến payout toàn bộ cover theo spot price.
- Issue yêu cầu chọn một phương án cùng lead:
  - Bỏ qua reductions khi `size >= qty`.
  - Hoặc settle phần `qty - size` theo tỷ lệ (pro rata) và giữ phần còn lại active.
- Test: reduce 1 stroop tại thời điểm giá giảm (dip); assert không có full payout.

**Chưa có quyết định lựa chọn phương án trong ảnh.** Điều kiện của phương án thứ nhất được ghi đúng theo issue; không tự sửa thành một threshold khác hoặc suy ra behavior khi `size < qty`. Cần xác nhận với lead cách đáp ứng test 1 stroop nếu chọn phương án này.

### Rule 2 — Closed before expiry, settled after

- `settle` đọc position thông qua `try_get_position`.
- Nếu `close_ts < t_expire`, sử dụng close settlement path.
- Nếu không đọc được position, giữ expiry TWAP để partner contract bị lỗi không thể chặn settlement.

### Rule 3 — Close price

- Sử dụng `oracle::twap(..., end = close_ts, window)`.
- Chỉ chấp nhận `close_price` của PerpDEX khi nằm trong `close_tol_bps` so với TWAP này.
- Không fallback sang `lastprice` trong close price path.

### Rule 4 — Bounds

- Yêu cầu `t_mint < close_ts <= now`.
- Kiểm tra lại owner, asset và direction.
- Bỏ qua close data từ PerpDEX không còn được allowlist.

### Rule 5 — Start price vs oracle

- Trong `buy_protection`, yêu cầu `p_start` nằm trong giới hạn `mark_tol_bps` so với oracle price.
- Đọc record gần nhất của Reflector và kiểm tra timestamp.
- Mục đích: ngăn partner mark cao hơn Reflector tạo instant value cho protection.
- Issue ghi điều kiện: `|p_start - oracle price| <= mark_tol_bps`. Đây là ký hiệu trong issue, không phải công thức implementation đã xác nhận; đơn vị, normalization và timestamp validation cần được xác minh khi thiết kế code.

### Error codes, upgrade và documentation

- Thêm error codes mới sau 34; cập nhật `ERRORS` trong `pricer/src/chain.ts` theo cùng thứ tự.
- Do thay đổi behavior của deployed vault, triển khai thông qua timelocked `Upgrade`; chỉ thêm các field kiểu `Option` vào stored structs, theo upgrade rule của Issue #23 — Contract: pre-mainnet hardening review and tagged release.
- Cập nhật `docs/smart-contract.md` và integration plan trong cùng PR.

### Definition of Done

- New tests pass.
- Full test suite passes in CI.
- Testnet vault chạy WASM mới.

Chưa có bằng chứng trong ảnh rằng các điều kiện này đã đạt.

## 4. Issue #22 — Decision: launch partner and how it exposes positions (D-7)

### Description

TOSBI chỉ đọc positions thông qua `get_position(position_id) -> Position`. Launch partner phải implement interface này trong contract của mình hoặc deploy adapter contract đọc state của PerpDEX và trả về cùng cấu trúc `Position`. Cần chọn partner và phương án tích hợp; phần còn lại của Sprint 3 phụ thuộc vào quyết định này.

- Nguồn: `IMG_0221.png`; bổ sung `IMG_0231.png` và `IMG_0232.png`.
- Status: Backlog (theo ảnh); labels: `contract`, `decision`, `draft`; milestone: Sprint 3 (SOW 3).
- Draft: written before the SOW 3 document is final. Confirm the scope against it before starting.
- Week: 1 of Sprint 3.
- Depends on: none.
- TDD references: `smart-contract.md#perpdex-interface-position-adapter`, `sow3-mainnet.md#partner-conformance-suite-24`.

### Guideline

- Option A (native): partner bổ sung `get_position` với field names và enum numbers chính xác. Phạm vi audit nhỏ nhất.
- Option B (adapter): một contract nhỏ do partner sở hữu ánh xạ storage của PerpDEX sang `Position`. Phạm vi audit lớn hơn; adapter cũng phải thiết lập `close_price` và `close_ts` chính xác khi position kết thúc.

### Requirements chung cho cả hai phương án

- Asset symbols của partner phải khớp với các assets được enable trong vault.
- Sizes và prices sử dụng 7 decimals.
- Có field `open_ts`.
- Partial close làm giảm `size`.

### Thông tin cần ghi nhận tại D-7

- Launch partner.
- Integration option (native hoặc adapter).
- Testnet contract ID của partner.
- Contact phụ trách các câu hỏi về tích hợp.

Ảnh chưa xác nhận partner hoặc phương án nào đã được chọn, chưa cung cấp testnet contract ID hoặc contact, và chưa cho thấy D-7 đã hoàn thành. Không suy ra quyết định hoặc trạng thái implementation từ requirements trong ảnh.

## 5. Lưu ý khi áp dụng vào Testnet Integration Guide

Phần này ghi lại phạm vi làm việc đã được người dùng cung cấp cho session Mục 2, không phải requirements bổ sung của Issue #22/#37/#38.

- SOW2 chính thức loại Early Settlement khỏi scope ban đầu và xếp tính năng này vào Instaward 3. Tuy nhiên, Mục 1 — Overview đã được duyệt trên branch `main` của `PotTy000/TOSBI-Integration` tại commit `75c068a`, trong đó Early Settlement thuộc phạm vi Testnet Integration Guide.
- Issue #37 hướng đến Mainnet integration plan. Không mặc định toàn bộ Mainnet/SOW3 architecture áp dụng cho Testnet.
- Issue #38 là yêu cầu thay đổi settlement rules, không phải mô tả implementation đã hoàn thành. Không suy diễn partial reduce behavior hoặc các chi tiết settlement chưa xác nhận.
- Issue #22 xác nhận hai integration options (native hoặc adapter) cùng các requirements chung. Chưa có bằng chứng về lựa chọn cuối cùng tại D-7. Mô tả Position Interface trung lập trong kiến trúc; không mặc định native interface hoặc separate adapter contract đã được lựa chọn.
- Interface v1 chỉ được coi là frozen khi có bằng chứng sign-off và đáp ứng các điều kiện liên quan của Issue #37/#38.
- Với Mục 2 — Integration Architecture, chỉ trình bày components, integration points, high-level data flow và system boundaries đã được xác minh; không tự chuyển sang mô tả thuật toán, function signatures hay settlement rules chi tiết.

## 6. Trạng thái nguồn của các issue liên quan

| Issue | Nội dung được tham chiếu | Trạng thái xác minh |
| --- | --- | --- |
| #21 | Decision D-6: guarded launch limits | Description và Guideline từ `IMG_0229.png`; chưa xác minh quyết định Mainnet hoặc deployment |
| #22 | Decision D-7: launch partner và phương án expose positions | Description và Guideline đối chiếu thêm `IMG_0231.png`–`IMG_0232.png`; Backlog/Draft theo ảnh; chưa kiểm tra live issue hoặc quyết định D-7 |
| #23 | Pre-mainnet hardening review và tagged release | Description và Guideline đối chiếu thêm `IMG_0233.png`–`IMG_0234.png`; Backlog/Draft theo ảnh; upgrade rule chỉ có tham chiếu trong #38, chưa thấy trong ảnh #23 |
| #24 | Partner conformance test suite for `get_position` | Description và Guideline đối chiếu thêm `IMG_0235.png`–`IMG_0236.png`; Backlog/Draft theo ảnh; chưa xác minh live hoặc implementation |
| #25 | TypeScript SDK | Description và Guideline đối chiếu thêm `IMG_0237.png`–`IMG_0238.png`; Backlog/Draft theo ảnh; chưa xác minh live hoặc implementation |
| #26 | Indexer: protections and settlements in D1, and the metrics API | Description và Guideline đối chiếu thêm `IMG_0239.png`–`IMG_0240.png`; Backlog/Draft theo ảnh; chưa xác minh live hoặc implementation |
| #31 | Keeper: mainnet operations, alerts and runbooks | Description và Guideline từ `IMG_0241.png`–`IMG_0242.png`; Backlog/Draft theo ảnh; chưa xác minh live hoặc implementation |
| #32 | Protection inside partner trading interface | Description và Guideline đối chiếu thêm `IMG_0243.png`–`IMG_0244.png`; Backlog/Draft theo ảnh; chưa xác minh live hoặc implementation |
| #37 | Partner PerpDEX technical integration plan | Description và checklist đối chiếu thêm `IMG_0245.png`–`IMG_0246.png`; Backlog/Draft theo ảnh; chưa kiểm tra live issue hoặc sign-off |
| #38 | Settlement rules for real partner positions | Nội dung trong ảnh đã ghi lại; chưa kiểm tra live issue |

Không sử dụng tên issue tham chiếu để tự đặt ra requirements chưa được cung cấp.


## 7. Issue #23 — Contract: pre-mainnet hardening review and tagged release

### Description

Trước Mainnet, review Protection Vault theo written checklist, freeze contract dưới dạng tagged release và ghi lại WASM hash. Đây là internal review thay cho audit cho đến Build Award, đồng thời chuẩn bị package cho auditor sau này; không phải bằng chứng đã được third-party audit.

- Nguồn: `IMG_0222.png`; bổ sung `IMG_0233.png` và `IMG_0234.png`.
- Status: Backlog (theo ảnh); labels: `contract`, `draft`; milestone: Sprint 3 (SOW 3).
- Draft: written before the SOW 3 document is final. Confirm the scope against it before starting.
- Week: 1 of Sprint 3.
- Depends on: none.
- TDD references: `smart-contract.md`, `testing.md`.

### Guideline

- Kiểm tra authorization của mọi entry point, bao gồm `require_auth` trên đúng address.
- Kiểm tra integer overflow trong `qty × gap` và capacity sums với giá trị Mainnet thực tế (BTC prices, 50,000 USDC amounts).
- Kiểm tra rounding direction: payout down, premium up.
- Kiểm tra TTL extension cho mọi persistent key mà protection 7 ngày phụ thuộc vào.
- Kiểm tra reentrancy qua token contract và PerpDEX call; behavior khi oracle hoặc PerpDEX call thất bại; pause scope và upgrade path.
- Mỗi finding phải có failing test trước khi sửa.
- Mở rộng test `c5` (random sequences keep full backing) với Mainnet-sized amounts.
- Tag `v1.0.0` trong repository tosbi; ghi WASM hash từ `stellar contract build` vào tosbi README và `docs/sow3-mainnet.md`.
- Viết threat model và invariants list ngắn trong `tosbi/docs/` để phục vụ audit.

### Lưu ý xác minh

- Ảnh không hiển thị Definition of Done riêng hoặc bằng chứng các công việc đã hoàn thành.
- Upgrade rule chỉ thêm field kiểu `Option` vào stored structs được #38 dẫn chiếu đến #23; ảnh #23 hiện có không hiển thị rule này. Không coi rule đó đã được kiểm chứng trực tiếp từ #23.

## 8. Issue #24 — Partner kit: conformance test suite for get_position

### Description

Cung cấp test suite cho partner chạy với contract hoặc adapter của họ để chứng minh TOSBI đọc position chính xác trước khi tích hợp Mainnet. Suite cũng làm tài liệu tham chiếu cho các PerpDEX khác.

- Nguồn: `IMG_0224.png`; bổ sung `IMG_0235.png` và `IMG_0236.png`.
- Status: Backlog (theo ảnh); labels: `contract`, `docs`, `draft`; milestone: Sprint 3 (SOW 3).
- Draft: written before the SOW 3 document is final. Confirm the scope against it before starting.
- Week: 1 of Sprint 3.
- Depends on: Issue #22 (D-7).
- TDD references: `sow3-mainnet.md#partner-conformance-suite-24`, `smart-contract.md#perpdex-interface-position-adapter`.

### Guideline

- Tạo crate `contracts/conformance` (tests only). Suite nhận WASM của partner contract, register trong Soroban test environment, sử dụng một trait nhỏ do partner implement cho các calls open, reduce, close và liquidate của họ.
- Kiểm tra field names và enum numbers decode đúng.
- `owner`, `asset` và `direction` khớp với position được mở.
- `size` và prices sử dụng 7 decimals.
- `mark_price` cập nhật theo oracle.
- `open_ts` được thiết lập.
- `close_price` và `close_ts` được thiết lập trong cùng transaction kết thúc position.
- Partial close làm giảm `size`.
- Unknown position ID phải thất bại (không trả về position hợp lệ).
- Chạy suite với `contracts/mock-perpdex` trước (phải pass), sau đó cung cấp cho partner cùng README một trang.

### Lưu ý xác minh

- Đây là requirements của suite dự kiến, không phải bằng chứng suite đã được triển khai, pass hoặc cung cấp cho partner.
- Ảnh không hiển thị Definition of Done riêng.

## 9. Issue #32 — Partner: protection inside the partner's trading interface

### Description

Tích hợp quote, buy và status flow trực tiếp vào trading interface của partner thông qua SDK, trước tiên trên partner Testnet, sau đó trên Mainnet.

- Nguồn: `IMG_0226.png`; bổ sung `IMG_0243.png` và `IMG_0244.png`.
- Status: Backlog (theo ảnh); labels: `draft`, `frontend`; milestone: Sprint 3 (SOW 3).
- Draft: written before the SOW 3 document is final. Confirm the scope against it before starting.
- Week: 2 to 3 of Sprint 3.
- Depends on: Issue #22 (D-7), Issue #24 (conformance suite), Issue #25 (TypeScript client for quotes, purchases and protections).
- TDD references: `sow3-mainnet.md#typescript-sdk-25`, `architecture.md#protection-lifecycle`.

### Guideline

- Có Protect action trên open position: chọn duration và depth → `getQuote` → hiển thị premium, fee, payout cap và countdown 30 giây → trader ký `buy_protection` bằng wallet.
- Có Protected badge trên covered position với expiry, payout cap; sau settlement hiển thị payout và transaction link.
- Hiển thị thông báo riêng cho từng rejection, sử dụng cùng mapping với TOSBI demo.
- Làm việc trong codebase của partner dưới sự review của họ; giữ TOSBI-specific code trong SDK.

### Lưu ý xác minh

- Hai ảnh mới hiển thị đủ bốn mục Guideline; không hiển thị Definition of Done riêng hoặc bằng chứng tích hợp đã hoàn thành.
- SDK là dependency theo #32. Requirements của #25 đã được ghi lại và đối chiếu tại Mục 12; không coi SDK đã được triển khai.

## 10. Lưu ý khi áp dụng Issue #23, #24, #32 vào Testnet Integration Guide

Đây là ghi chú phân loại phạm vi cho session Section 4, không phải requirements bổ sung của issue gốc.

- #23: security checklist và tagged release là công việc nội bộ pre-mainnet của TOSBI, không mặc định là nghĩa vụ của partner trên Testnet.
- #24: dùng các điều kiện tương thích position data để đối chiếu Mục 4.2; schema, units và validation chi tiết thuộc Mục 5; conformance tests thuộc Mục 7 khi suite và scope đã được xác nhận. Không tự đặt ngưỡng oracle drift hoặc diễn giải settlement outcome từ các checks này.
- #32: dùng các khả năng cần thiết của trading interface và wallet để đối chiếu Mục 4.4; chi tiết UI, quote expiration, rejection mapping và integration flow thuộc các mục tương ứng sau đó. Không mặc định SDK hay toàn bộ UI requirements của Sprint 3 đã áp dụng cho Testnet hiện tại.
- Source review ngày 2026-12-15 tại `TOSBI-PROJECT/tosbi`, branch `sow2-implementation`, commit `8329542ff8bd2cf49f702d80b8898d7d407aa7c8`: `contracts/protection/src/position.rs` và `contracts/mock-perpdex/src/lib.rs` cho thấy interface và reference implementation hiện tại; repository tree và `Cargo.toml` chưa cho thấy crate `contracts/conformance` hoặc SDK package riêng; `pricer/public/index.html` có Freighter signing, quote countdown, rejection messages và settlement display. Đây là source review, chưa chạy tests hoặc xác minh runtime; không chứng minh #23, #24 hay #32 đã hoàn thành.

## 11. Issue #21 — Decision: guarded launch limits (D-6)

### Description

Trước khi launch Mainnet trong SOW3, cần thống nhất giới hạn rủi ro để giảm thiểu tổn thất trong giai đoạn chưa có security audit (audit thuộc Build Award).

- Nguồn: `IMG_0229.png`.
- Status: Backlog (theo ảnh).
- Week: 1 of Sprint 3.
- Depends on: none (theo ảnh).
- TDD references: `sow3-mainnet.md#mainnet-readiness-plan-sow-section-8`, `smart-contract.md#parameters`, `decisions-and-risks.md`.

### Guideline

- Thống nhất pool size do partner cấp vốn, `a_max`, `wallet_cap_max` và các giá trị thực tế của `util_cap_bps`, `side_cap_bps`, `asset_cap_bps` (issue ghi Testnet đang dùng 100% cho ba caps này).
- Chọn assets và durations được cung cấp khi launch; ưu tiên phạm vi nhỏ, có thể bắt đầu với một asset.
- Thống nhất `record_cap_bps` và minimum record count cho short cover (D-5).
- Biểu diễn worst case bằng USDC: tổng payout tối đa Vault có thể đồng thời phải trả, theo ký hiệu trong issue là `min(pool, caps)`; ghi nhận giá trị trong quyết định. Đây không phải công thức tính tổng exposure đã được xác minh.
- Thay đổi parameters sau launch thông qua `Change::Params` với timelock 300 giây theo requirement; bắt đầu với giới hạn chặt và mở rộng sau.
- Ghi các giá trị đã thống nhất vào `docs/decisions-and-risks.md` (D-6) và parameter table trong `docs/sow3-mainnet.md`.

### Lưu ý xác minh

- Chưa có bằng chứng D-6 đã được chốt hoặc các giá trị Mainnet đã được triển khai.
- Source review ngày 2026-12-15 tại `TOSBI-PROJECT/tosbi`, branch `sow2-implementation`, commit `8329542ff8bd2cf49f702d80b8898d7d407aa7c8`: `scripts/deploy.sh` khai báo `util_cap_bps`, `side_cap_bps`, `asset_cap_bps` bằng 10000 (100%). Đây là cấu hình trong script, không phải bằng chứng giá trị thực tế của deployed Vault.
- Khi viết Section 5.3, phân biệt ý nghĩa và validation rules của parameters với giá trị cấu hình thực tế. Không mặc định các guarded launch limits của Mainnet áp dụng cho Testnet.

## 12. Issue #25 — SDK: TypeScript client for quotes, purchases and protections

### Description

Cung cấp TypeScript SDK nhỏ cho partner để lấy quote, thực hiện protection purchase và theo dõi protection mà không cần tự triển khai Worker API hoặc contract encoding.

- Nguồn: `IMG_0227.png`; bổ sung `IMG_0237.png` và `IMG_0238.png`.
- Status: Backlog (theo ảnh); labels: `api`, `draft`; milestone: Sprint 3 (SOW 3).
- Draft: written before the SOW 3 document is final. Confirm the scope against it before starting.
- Week: 1 to 2 of Sprint 3.
- Depends on: none (theo ảnh).
- TDD references: `sow3-mainnet.md#typescript-sdk-25`, `api.md`, `smart-contract.md#errors`.

### Guideline

- Package tại `tosbi/sdk`; tên package cần được thống nhất (ví dụ trong issue: `@tosbi/sdk`).
- Sử dụng ESM, hỗ trợ browser và Node.js.
- Các functions theo bảng trong TDD; `getQuote()` và `submit()` sử dụng Worker API.
- `getProtection()` và `vaultState()` sử dụng generated Stellar contract bindings.
- `listProtections()` sử dụng Indexer API của Issue #26.
- Cung cấp một typed error class cho từng contract error name, xây dựng từ cùng danh sách `ERRORS` trong `pricer/src/chain.ts`.
- SDK không giữ private keys; trả về unsigned transactions để trader ký bằng wallet.
- Tests first với fake fetch; một E2E run trên Testnet; README có ví dụ 20 dòng về việc thêm Protect button.

### Lưu ý xác minh

- Mặc dù issue khai báo Depends on: none, `listProtections()` có functional dependency vào Indexer của #26.
- #25 là dependency của #32.
- Chưa xác nhận package, public signatures, tests hoặc implementation đã hoàn thành. Không mô tả SDK như interface đã có sẵn trong Section 5; chỉ bổ sung khi scope và implementation được xác nhận.

## 13. Issue #26 — Indexer: protections and settlements in D1, and the metrics API

### Description

Theo Description, Stellar RPC chỉ giữ events khoảng 7 ngày nên cần kho dữ liệu riêng. Index `Minted` và `Settled` events vào Cloudflare D1 để cung cấp trader protection history và adoption metrics của SOW3: purchases, unique và repeat traders, premiums, payouts, loss ratio.

- Nguồn: `IMG_0228.png`; bổ sung `IMG_0239.png` và `IMG_0240.png`.
- Status: Backlog (theo ảnh); labels: `api`, `database`, `draft`; milestone: Sprint 3 (SOW 3).
- Draft: written before the SOW 3 document is final. Confirm the scope against it before starting.
- Week: 1 to 2 of Sprint 3.
- Depends on: none (theo ảnh).
- TDD references: `sow3-mainnet.md#indexer-tables-d1-26`, `sow3-mainnet.md#metrics-api-26`, `database.md`.

### Guideline

- Tạo migration `pricer/migrations/0002_indexer.sql` với các tables trong TDD. Amounts lưu dưới dạng decimal strings.
- Cron mỗi phút: gọi `getEvents` cho Vault từ ledger cursor đã lưu; upsert `protections` khi nhận `Minted` và đọc thêm các fields từ `protection(id)`; update khi nhận `Settled` (price, payout, `early`, `degraded`, transaction). Chỉ lưu cursor sau cùng để khi crash sẽ đọc lại events thay vì bỏ sót.
- Cung cấp `GET /api/protections?trader=G...` cho trader protection history và `GET /api/metrics?from=&to=` cho adoption metrics.
- Áp dụng cùng conventions với keeper routes: GET only, bound SQL parameters và `limit` qua `parseLimit`.
- Tests first: kiểm thử event-to-row mapping bằng fixtures, kiểm thử metrics trên bảng dữ liệu tạo sẵn. Repeat trader được định nghĩa là trader có hơn một purchase trong khoảng thời gian truy vấn.
- Backfill: lần chạy đầu tiên bắt đầu từ deploy ledger của Vault.

### Lưu ý xác minh

- Thời gian lưu events khoảng 7 ngày là mô tả trong issue; chưa xác minh retention của RPC đang dùng. Cần kiểm tra khả năng backfill nếu deploy ledger đã nằm ngoài retention window.
- Các endpoint trên là requirements, không phải bằng chứng API đã hoạt động hoặc đã được deploy.
- `listProtections()` trong #25 phụ thuộc vào Indexer API của #26.
- Section 5.2.5 chỉ mô tả query interfaces đã được xác minh; không đưa hai endpoint dự kiến vào danh sách API hiện có. Adoption metrics không phải interface bắt buộc cho Testnet partner integration.

## 14. Lưu ý khi áp dụng vào Section 5 — Technical Interfaces

Đây là ghi chú phạm vi làm việc, không phải requirements bổ sung của các issue.

- Theo xác nhận của người dùng ngày 2026-12-15, các issue #1–20 được đối chiếu qua source code, tests và TDD; #7 đang triển khai, #18 không tồn tại.
- Giữ phạm vi Section 5 gồm Position Interface, Worker API và Protection Vault Interface. SDK chỉ bổ sung khi implementation được xác nhận.
- Không coi trạng thái Backlog trong ảnh là trạng thái live đã được xác minh; không coi requirements của #21, #25, #26 là bằng chứng merge, test hoặc deployment.

## 15. Issue #31 — Keeper: mainnet operations, alerts and runbooks

### Description

Trên Mainnet, nếu Keeper ngừng hoạt động thì trader phải chờ payout. Cần cấp vốn cho fee account, giám sát Keeper và bảo đảm mọi thành viên trong team có thể thực hiện settlement thủ công.

- Nguồn: `IMG_0241.png` và `IMG_0242.png`.
- Status: Backlog (theo ảnh); labels: `draft`, `keeper`, `ops`; milestone: Sprint 3 (SOW 3).
- Draft: written before the SOW 3 document is final. Confirm the scope against it before starting.
- Week: 2 of Sprint 3.
- Depends on: các issues Sprint 2 từ #3 (Keeper: record every settlement attempt and every run) đến #5 (API: wire the keeper log into the worker and add `/api/keeper/runs` and `/api/keeper/calls`) — run log. Ảnh hiển thị biểu tượng đã đóng cho #3 và #5; chưa xác minh live hoặc nội dung đầy đủ của các dependency.
- TDD references: `keeper.md`, `sow3-mainnet.md#mainnet-readiness-plan-sow-section-8`.

### Guideline

- Cấp XLM cho Keeper fee account; cảnh báo khi balance thấp hơn một threshold. Dùng cron check để log warning; kết nối Cloudflare notifications hoặc email.
- Cảnh báo khi một run ghi nhận failures trong hơn N phút liên tiếp, hoặc không có run row mới trong 5 phút. Issue không xác định N hoặc ngưỡng XLM cụ thể.
- Tạo script `pricer/scripts/settle-due.ts <rpc> <vault>`: settle mọi active protection đã expiry hoặc có position đã đóng, từ bất kỳ funded key nào, để sử dụng khi Worker ngừng hoạt động.
- Viết runbooks tại `tosbi/docs/runbooks.md`: oracle outage (ý nghĩa `OracleStale` và degraded, khi nào cần pause), pausing sales, key rotation và các payout còn phải trả sau outage.

### Lưu ý xác minh

- Đây là requirements vận hành Mainnet trong issue Draft, không phải bằng chứng alert, script hoặc runbooks đã được triển khai hay kiểm thử.
- Ảnh không hiển thị Definition of Done riêng.
- Không mặc định các yêu cầu vận hành Mainnet là nghĩa vụ của partner trên Testnet; cần xác nhận phạm vi trước khi đưa vào Integration Guide.
