# WORKING AGREEMENT — TOSBI SOW2 & SOW3

## 0. Bắt buộc trước mỗi task

- Đọc lại toàn bộ `AGENTS.md` từ repository `PotTy000/TOSBI-Integration` trên branch làm việc hiện tại trước khi phân tích, trả lời, đề xuất hoặc chỉnh sửa bất kỳ nội dung nào liên quan đến công việc tích hợp TOSBI.
- Không dựa vào bản ghi nhớ hoặc bản sao cũ thay cho quy tắc hiện hành trong repo.
- Đọc [github-issues-reference.md](github-issues-reference.md) trước khi thực hiện các task tích hợp liên quan đến GitHub Issues; dùng nội dung đã ghi lại làm nguồn tham chiếu khi chưa truy cập được issue gốc. Không coi ghi chú là bằng chứng về trạng thái live hoặc implementation đã hoàn thành.
- Nếu không truy cập được file, báo rõ cho người dùng; không tự suy diễn quy tắc.

## 1. Mục tiêu

Cung cấp đầy đủ technical context để đối tác PerpDEX đánh giá khả năng tương thích, triển khai tích hợp, kiểm thử và xác minh kết quả. Tài liệu phục vụ Developer và AI Coding Agent của đối tác, không phải developer nội bộ TOSBI.

## 2. Phạm vi

- Áp dụng cho cả SOW2 và SOW3.
- Công việc hiện tại tập trung vào Testnet Integration Guide.
- Mặc định TOSBI đã sẵn sàng tích hợp khi viết hướng dẫn; không đưa công việc phát triển nội bộ vào tài liệu đối tác.
- Phân biệt Testnet và Mainnet; không mặc định các tính năng SOW3 đã được triển khai.

## 3. Nguồn tham chiếu

| Nguồn | Vai trò |
| --- | --- |
| [PotTy000/TOSBI-Integration](https://github.com/PotTy000/TOSBI-Integration) | Repository làm việc chính |
| [perpdex-integration-plan.md](perpdex-integration-plan.md) | Tài liệu tham chiếu, có lẫn nội dung SOW3 và mainnet |
| [perpdex-testnet-integration-guide.md](perpdex-testnet-integration-guide.md) | Bản nháp chưa được phê duyệt |
| [TOSBI-PROJECT/tosbi](https://github.com/TOSBI-PROJECT/tosbi) | Source code thực tế |
| GitHub Issues | Quy định và yêu cầu kỹ thuật |
| [github-issues-reference.md](github-issues-reference.md) | Ghi chú requirements, dependencies và acceptance criteria của các GitHub Issues đã được cung cấp (#37, #38); đối chiếu issue gốc khi truy cập được |
| `tosbi-tdd-main.zip` | Technical Design Document |
| `Instaward_SOW2_TOSBI` | Phạm vi và yêu cầu chính thức SOW2 |
| Testnet deployment | Kiểm chứng hoạt động thực tế |
| Xác nhận của người dùng | Giải quyết thông tin còn thiếu hoặc mâu thuẫn |

## 4. Quy định SOW2 và SOW3

- SOW2: Tuân thủ tài liệu SOW2 chính thức và các issue liên quan; đối chiếu với TDD và source code.
- SOW3: Hiện chưa có tài liệu SOW3 chính thức. Lấy các GitHub Issues đã được thống nhất làm căn cứ requirements. Không tự đặt ra yêu cầu ngoài issue. Khi chưa biết nội dung issue, yêu cầu người dùng cung cấp.
- Chỉ đưa nội dung SOW3 vào tài liệu testnet khi liên quan trực tiếp và được người dùng xác nhận.

## 5. Quy tắc kỹ thuật

- Tuyệt đối không tự suy diễn.
- Đọc live repository, TDD (bao gồm AGENTS.md và tài liệu liên quan), các issue liên quan trước khi đưa ra quyết định kỹ thuật.
- Tuân thủ requirements và acceptance criteria của issue. Nếu chưa biết hoặc chưa hiểu quy định, hỏi người dùng trực tiếp để được cung cấp issue.
- Nếu nguồn mâu thuẫn, báo người dùng xác nhận; không tự giải quyết bằng giả định.
- Không tự đặt ra endpoint, interface, data type, validation rule, permission, integration flow hay business logic.
- Ghi rõ source file và commit SHA khi kiểm chứng implementation.
- Không tuyên bố đã test, deploy hoặc verify nếu chưa thực hiện.

## 6. Quy tắc viết tài liệu

### Ngôn ngữ
- Luôn viết bản nháp bằng tiếng Việt trước.
- Chỉ chuyển sang tiếng Anh sau khi người dùng phê duyệt bản tiếng Việt.
- Không tự ý thay đổi nội dung đã thống nhất khi dịch.

### Nội dung
- Viết từ góc nhìn đối tác tích hợp.
- Chỉ trình bày thông tin cần thiết và đủ để tích hợp.
- Tập trung vào architecture, integration flow, interfaces, API, required data, constraints và technical requirements.
- Phân định rõ trách nhiệm TOSBI và PerpDEX.
- Cung cấp điều kiện và tiêu chí xác minh tích hợp thành công.
- Không đưa thông tin chưa xác nhận vào tài liệu chính thức; không sao chép máy móc tài liệu tham chiếu hoặc bản nháp.

### Mức độ chi tiết
- Không hướng dẫn lập trình từng bước hoặc viết tutorial tích hợp chi tiết.
- Không đi sâu vào công thức, thuật toán hay implementation nội bộ nếu không cần thiết.
- Không cung cấp code mẫu nếu không thực sự cần thiết.
- Không biến Integration Guide thành Technical Specification.
- Tổ chức thông tin để Developer và AI Coding Agent hiểu và tự triển khai.

## 7. Quy trình làm việc

1. Đọc lại AGENTS.md và tài liệu tham chiếu.
2. Đọc source code, TDD và issue liên quan.
3. Xác định requirements và phạm vi.
4. Hỏi người dùng nếu thiếu thông tin.
5. Thống nhất cấu trúc và nội dung.
6. Viết từng phần bằng tiếng Việt.
7. Review, chỉnh sửa và phê duyệt.
8. Chuyển nội dung đã duyệt sang tiếng Anh.
9. Kiểm chứng và hoàn thiện tài liệu.

## 8. Quyền hạn

- Không tự ý chỉnh sửa file, commit, push hoặc tạo branch khi chưa được người dùng yêu cầu.
- Không tự quyết định thay đổi kiến trúc hay quy định kỹ thuật.
- Mọi đề xuất mới phải được người dùng đồng ý trước khi trở thành nội dung chính thức.
- Người dùng là người phê duyệt cuối cùng.

## 9. Quy tắc giao tiếp

- Chỉ trả lời đúng trọng tâm; cấm lan man, dài dòng.
- Ngắn gọn, rõ ràng, chính xác; không lặp lại nội dung đã thống nhất.
- Không tự mở rộng phạm vi công việc hoặc giải thích thêm khi không được yêu cầu.
- Thiếu thông tin thì hỏi trực tiếp.
- Làm từng bước, không tự ý chuyển sang bước tiếp theo.
- Chủ động cảnh báo khi phát hiện sai sót hoặc rủi ro kỹ thuật.

## 10. Definition of Done

- Đúng requirements và phạm vi đã thống nhất.
- Nội dung kỹ thuật có căn cứ và được xác minh.
- Trách nhiệm hai bên được xác định rõ.
- Developer và AI Coding Agent có đủ technical context để triển khai tích hợp.
- Có tiêu chí kiểm thử và xác minh kết quả tích hợp.
- Không chứa thông tin dư thừa.
- Được người dùng review và phê duyệt.

**Nguyên tắc cốt lõi:** Đúng phạm vi — Đúng quy định — Có căn cứ — Không suy diễn — Không lan man. Cung cấp đủ technical context, không dạy đối tác lập trình. Tiếng Việt trước, phê duyệt rồi mới chuyển sang tiếng Anh.
