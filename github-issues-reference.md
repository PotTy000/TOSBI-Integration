# GitHub Issues — PerpDEX Integration Reference

> Ghi chú nội bộ cho các session làm việc về TOSBI SOW2/SOW3. Không phải tài liệu hướng dẫn tích hợp dành cho partner, không thay thế issue gốc và không xác nhận implementation đã hoàn thành.

## 1. Nguồn và cách sử dụng

- Nguồn: 3 ảnh chụp GitHub Issues do người dùng cung cấp ngày 2026-12-15: `IMG_0218.png` (Issue #37), `IMG_0219.png` và `IMG_0220.png` (Issue #38).
- Cả hai issue hiển thị trạng thái Backlog trong ảnh. Issue #38 có ghi chú Draft: được viết trước khi tài liệu SOW3 được chốt.
- Chưa xác minh trực tiếp URL/repository chứa issue gốc, comments, lịch sử thay đổi hoặc trạng thái hiện tại qua GitHub.
- Khi làm việc với PerpDEX Integration, đọc file này cùng [AGENTS.md](AGENTS.md), [perpdex-integration-plan.md](perpdex-integration-plan.md), [perpdex-testnet-integration-guide.md](perpdex-testnet-integration-guide.md), TDD, SOW chính thức và live source code.
- Nội dung dưới đây ghi lại requirements từ ảnh; không phải bằng chứng đã merge, test, deploy hoặc freeze interface. Nếu issue gốc thay đổi hoặc nguồn mâu thuẫn, xác minh lại và hỏi người dùng.

## 2. Issue #37 — Plan: partner PerpDEX technical integration

### Description

Review, complete và chịu trách nhiệm về technical plan tích hợp một partner PerpDEX với TOSBI trên Stellar Mainnet. Plan bao gồm:

- Who builds what: phân định công việc giữa hai bên.
- Interface v1.
- Những settlement rules phải thay đổi trước khi tích hợp.
- Các phase và điều kiện hoàn thành từng phase.
- End-to-end scenarios.
- Các câu hỏi cần trao đổi với partner.

### References và dependencies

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

## 4. Lưu ý khi áp dụng vào Testnet Integration Guide

Phần này ghi lại phạm vi làm việc đã được người dùng cung cấp cho session Mục 2, không phải requirements bổ sung của Issue #37/#38.

- SOW2 chính thức loại Early Settlement khỏi scope ban đầu và xếp tính năng này vào Instaward 3. Tuy nhiên, Mục 1 — Overview đã được duyệt trên branch `main` của `PotTy000/TOSBI-Integration` tại commit `75c068a`, trong đó Early Settlement thuộc phạm vi Testnet Integration Guide.
- Issue #37 hướng đến Mainnet integration plan. Không mặc định toàn bộ Mainnet/SOW3 architecture áp dụng cho Testnet.
- Issue #38 là yêu cầu thay đổi settlement rules, không phải mô tả implementation đã hoàn thành. Không suy diễn partial reduce behavior hoặc các chi tiết settlement chưa xác nhận.
- Issue #22 quyết định integration option; nội dung gốc chưa được cung cấp trong các ảnh này. Không mặc định native interface hoặc separate adapter contract đã được lựa chọn.
- Interface v1 chỉ được coi là frozen khi có bằng chứng sign-off và đáp ứng các điều kiện liên quan của Issue #37/#38.
- Với Mục 2 — Integration Architecture, chỉ trình bày components, integration points, high-level data flow và system boundaries đã được xác minh; không tự chuyển sang mô tả thuật toán, function signatures hay settlement rules chi tiết.

## 5. Các issue liên quan cần bổ sung khi có nguồn

| Issue | Nội dung được tham chiếu | Trạng thái xác minh |
| --- | --- | --- |
| #22 | Decision D-7: launch partner và phương án expose positions | Chỉ có tên và dependency trong Issue #37 |
| #23 | Pre-mainnet hardening review và tagged release; upgrade rule | Chỉ có tham chiếu trong Issue #38 |
| #37 | Partner PerpDEX technical integration plan | Nội dung trong ảnh đã ghi lại; chưa kiểm tra live issue |
| #38 | Settlement rules for real partner positions | Nội dung trong ảnh đã ghi lại; chưa kiểm tra live issue |

Không sử dụng tên issue tham chiếu để tự đặt ra requirements chưa được cung cấp.
