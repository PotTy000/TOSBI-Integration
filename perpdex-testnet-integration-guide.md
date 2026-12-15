# TOSBI — Tài liệu tích hợp PerpDEX trên Testnet

> Trạng thái: Bản nháp cấu trúc (tiếng Việt), chờ phê duyệt. Mục tiêu và nội dung chính dưới đây định hướng việc viết từng chương, không phải các thông số hay cam kết kỹ thuật đã được xác minh.

## 1. Overview

### 1.1. Introduction to TOSBI

TOSBI is a position protection layer for PerpDEXs on Stellar. Traders can purchase protection for their long or short positions to reduce losses from adverse price movements within predefined coverage limits.

Integrating TOSBI allows PerpDEXs to offer position protection directly through their trading interfaces without developing their own protection system.

### 1.2. Purpose of This Guide

This guide provides PerpDEX partners with the technical information needed to assess compatibility, integrate TOSBI, and test and verify the integration on Stellar Testnet.

### 1.3. Integration Scope

The integration covers the following capabilities:

- Position verification.
- Protection quotes and purchases for long and short positions.
- Protection status tracking.
- Settlement at expiry.
- Early settlement.
- Automated settlement through the keeper.
- Payouts in tUSDC, subject to maximum payout limits.

This guide covers Stellar Testnet only.

## 2. Kiến trúc tích hợp (Integration Architecture)

**Mục tiêu:** Giúp đối tác hiểu hệ thống của mình kết nối với TOSBI ở đâu và dữ liệu đi qua các thành phần như thế nào.

**Nội dung chính:**
- Sơ đồ kiến trúc tổng thể.
- Các thành phần on-chain và off-chain liên quan trực tiếp đến tích hợp.
- Integration points, data flow tổng quan và ranh giới giữa hai hệ thống.

## 3. Trách nhiệm hai bên (Responsibilities)

**Mục tiêu:** Xác định rõ TOSBI cung cấp những gì và PerpDEX cần thực hiện những gì.

**Nội dung chính:**
- Trách nhiệm và các thành phần do TOSBI cung cấp, vận hành.
- Trách nhiệm của PerpDEX về position data và trading interface.
- Các công việc cần hai bên phối hợp.

## 4. Yêu cầu tích hợp (Integration Requirements)

**Mục tiêu:** Giúp đối tác đánh giá khả năng tương thích và chuẩn bị các điều kiện cần thiết trước khi tích hợp.

**Nội dung chính:**
- Điều kiện về môi trường Stellar Testnet và tài nguyên cần thiết.
- Yêu cầu tương thích của position contract, dữ liệu và tài sản hỗ trợ.
- Các phương án kết nối Position Interface được xác nhận hỗ trợ.
- Thông tin kỹ thuật đối tác cần cung cấp và các điều kiện cấu hình hoặc cấp quyền cần thiết.

## 5. Giao diện kỹ thuật (Technical Interfaces)

**Mục tiêu:** Cung cấp đủ technical context để Developer và AI Coding Agent triển khai kết nối chính xác.

**Nội dung chính:**
- Position Interface: function signatures, required fields, data types, units và validation rules.
- API: endpoints, request/response schemas, authorization và error responses.
- SDK (nếu được xác nhận cung cấp): interface và các chức năng cần thiết.
- Smart contract interfaces, protection state và events cần thiết để tích hợp.

## 6. Quy trình tích hợp (Integration Flow)

**Mục tiêu:** Giúp đối tác hiểu thứ tự phối hợp tích hợp và cách các interfaces được sử dụng trong toàn bộ protection lifecycle.

**Nội dung chính:**
- Các giai đoạn tích hợp: khảo sát tương thích, kết nối position data, cấu hình và tích hợp trading interface, kiểm thử.
- Luồng Quote → Purchase → Tracking → Settlement → Payout (nếu có).
- Trách nhiệm gọi interface, ký giao dịch và xử lý kết quả ở từng luồng.
- Các điều kiện chuyển trạng thái và quy tắc nghiệp vụ ảnh hưởng trực tiếp đến tích hợp.

## 7. Kiểm thử và xác minh (Testing & Verification)

**Mục tiêu:** Giúp hai bên xác định tích hợp đã hoạt động đúng và đáp ứng yêu cầu.

**Nội dung chính:**
- Kiểm thử khả năng tương thích của Position Interface.
- Kịch bản end-to-end cho LONG và SHORT.
- Các trường hợp lỗi và điều kiện từ chối cần kiểm thử.
- Kết quả mong đợi, bằng chứng giao dịch on-chain và tiêu chí nghiệm thu tích hợp.

## 8. Thông tin tham chiếu (References)

**Mục tiêu:** Cung cấp một nơi tra cứu các thông tin và tài nguyên cần thiết trong quá trình tích hợp.

**Nội dung chính:**
- Testnet network configuration, contract addresses và API base URLs đã xác minh.
- Repository, tài liệu kỹ thuật, tài nguyên tích hợp và công cụ kiểm thử liên quan.
- Các giới hạn kỹ thuật hoặc tính năng chưa hỗ trợ cần lưu ý.

---

Ghi chú biên soạn: Tuân thủ [AGENTS.md](AGENTS.md). Chỉ viết chi tiết cần thiết cho tích hợp; không viết tutorial lập trình, công thức hay thuật toán nội bộ không cần thiết. Nội dung SOW3 chỉ được đưa vào khi liên quan trực tiếp và đã được xác nhận. Không coi các đề mục dự kiến là bằng chứng tính năng đã tồn tại.
