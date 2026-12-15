# AGENTS.md — Quy tắc biên soạn TOSBI PerpDEX Testnet Integration Guide

## 1. Mục tiêu và phạm vi đã thống nhất

- Viết mới hoàn toàn tài liệu dành cho PerpDEX partner tích hợp TOSBI trên Stellar Testnet. Đối tượng đọc là Developer và AI Coding Agent của partner.
- Người dùng xác nhận TOSBI đã hoàn thành SOW2. Lấy implementation SOW2 hiện có làm technical baseline; không yêu cầu hoàn thành toàn bộ SOW3 mới bắt đầu tích hợp Testnet.
- Mục tiêu là giúp partner hiểu hệ thống, đánh giá tương thích, chuẩn bị điều kiện, triển khai kết nối và xác minh kết quả.
- Đây là Integration Guide, không phải TDD, Technical Specification đầy đủ, tutorial lập trình, internal development roadmap hay Mainnet launch plan.
- Không sử dụng hoặc sao chép guide cũ từ branch main của repo tài liệu. Review trước đó chỉ dùng để rút kinh nghiệm về cấu trúc, độ chi tiết và góc nhìn partner.

## 2. Nguồn và baseline

| Nguồn | Cách sử dụng |
| --- | --- |
| [Repo tài liệu — docs/update-issues-22-25](https://github.com/PotTy000/TOSBI-Integration/tree/docs/update-issues-22-25) | Nguồn làm việc duy nhất cho bộ tài liệu mới. |
| [Live source — TOSBI-PROJECT/tosbi, sow2-implementation](https://github.com/TOSBI-PROJECT/tosbi/tree/sow2-implementation) | Nguồn chính để xác định implementation thực tế. |
| [Baseline commit 8329542](https://github.com/TOSBI-PROJECT/tosbi/tree/8329542ff8bd2cf49f702d80b8898d7d407aa7c8) | Commit đã thống nhất để nghiên cứu; kiểm tra HEAD mỗi session và báo nếu thay đổi, không tự đổi baseline. |
| `tosbi-tdd-main.zip` (Project Sources) | Đọc AGENTS.md và các TDD files liên quan để hiểu thiết kế, constraints và business logic. |
| `Instaward_SOW2_TOSBI` (Project Sources) | Phạm vi và deliverables chính thức của SOW2; phân biệt scope với implementation. |
| [github-issues-reference.md](github-issues-reference.md) | Requirements từ 10 issues (#21–26, #31, #32, #37, #38). Dùng làm tham chiếu bổ sung, không coi issue Draft là tính năng đã triển khai. |
| Testnet deployment và test evidence | Xác minh cấu hình, địa chỉ, API, behavior runtime và kết quả integration; không suy ra deployment từ code. |
| Xác nhận của người dùng | Chốt phạm vi, quyết định còn mở, xử lý mâu thuẫn và phê duyệt nội dung. |

Mỗi session đọc lại file này, issue reference, phần tài liệu đã được phê duyệt có liên quan, live code và TDD tương ứng. Không cần nạp toàn bộ tài liệu kỹ thuật hoặc chat cũ; chỉ đọc phần cần cho section hiện tại. Khi nguồn mâu thuẫn, ghi rõ khác biệt và hỏi xác nhận trước khi đưa thông tin chưa thống nhất vào guide.

## 3. Table of Contents — cấu trúc chuẩn

| Section | Câu hỏi của partner | Nội dung thuộc section |
| --- | --- | --- |
| 1. Introduction | TOSBI là gì và tôi tích hợp để làm gì? | Giới thiệu, giá trị đối với partner, mục đích, phạm vi Stellar Testnet và capability ở mức tổng quan. |
| 2. Integration Architecture | Hai hệ thống kết nối thế nào? | Một sơ đồ tổng thể nếu cần, hai integration points chính (Worker API và Position Interface), các thành phần liên quan, trust boundaries, phân định trách nhiệm TOSBI / PerpDEX / hai bên. |
| 3. Integration Requirements | Trước khi bắt đầu, hai bên cần chuẩn bị gì? | Điều kiện tương thích, lựa chọn Native/Adapter ở mức quyết định, tài nguyên Testnet, wallet/tUSDC, protection capital, thông tin kết nối và cấu hình cần cung cấp; prerequisites/checklist. Không lặp schema và validation chi tiết ở section 4–5. |
| 4. Position Interface | Partner phải cung cấp interface và dữ liệu gì? | Native/Adapter ở mức technical contract cần thiết, function signature, Position ID, data fields/types, enum, units/encoding, lifecycle (open, reduce, close, liquidate), yêu cầu đọc dữ liệu và lỗi, compatibility constraints. |
| 5. Protection Integration | Trading interface kết nối với protection lifecycle ra sao? | Luồng quote → wallet signing → purchase/submit → tracking → settlement/payout; API request/response, data encoding, authorization, errors và user-facing constraints gắn với từng bước; quản lý position/protection IDs và limitations liên quan. Chỉ trình bày contract functions/events cần cho partner; tham chiếu riêng nếu cần chi tiết sâu. |
| 6. Integration Testing | Làm sao biết hai hệ thống tích hợp đúng? | Compatibility tests, E2E LONG/SHORT, cases thành công và lỗi, expected results, evidence on-chain, acceptance criteria theo phạm vi đã xác nhận. Phân biệt test scenario với test đã thực thi. |
| 7. Testnet Configuration & References | Dùng thông tin kết nối và tài nguyên nào? | API base URL, network/RPC, contract IDs, tUSDC, supported assets và parameter values đã xác minh; source links, demo và testing resources; known limitations/các điều kiện còn cần xác nhận. |

Không tự thêm, đổi tên, sắp xếp lại hoặc mở rộng section nếu chưa được người dùng đồng ý. Technical reference chuyên sâu có thể tách riêng khi thực sự cần và được người dùng phê duyệt.

## 4. Quy tắc lựa chọn và trình bày nội dung

- Viết từ góc nhìn partner. Mỗi nội dung phải giúp hiểu hệ thống, đánh giá tương thích, thực hiện kết nối, xử lý lỗi hoặc xác minh kết quả. Nếu không phục vụ một nhu cầu đó thì bỏ hoặc dẫn link nguồn kỹ thuật.
- Ưu tiên interface contracts, data schema, units/precision, lifecycle, authorization, expected behavior, input/output, lỗi ảnh hưởng tới partner và acceptance criteria. Không cắt bỏ thông tin bắt buộc chỉ để tài liệu ngắn hơn.
- Không diễn giải thuật toán Pricer, canonical quote signing, công thức exposure/TWAP, governance/withdrawal nội bộ, toàn bộ vault parameters hoặc ops details khi partner không cần sử dụng. Chỉ mô tả ràng buộc và kết quả mà partner cần biết; dẫn source/TDD khi cần tra cứu sâu.
- Không biến tài liệu thành hướng dẫn code từng bước. Chỉ dùng signature, schema, JSON hoặc ví dụ nhỏ khi cần làm rõ cách giao tiếp hoặc tránh hiểu sai. Không tự viết SDK/adapter mẫu hoàn chỉnh.
- Một requirement có một nơi định nghĩa chính. Architecture chỉ giải thích quan hệ và trách nhiệm; Requirements chỉ nêu prerequisites; Position Interface giữ schema và lifecycle của position; Protection Integration giữ luồng/API và protection behavior; Testing giữ các case và kết quả mong đợi; References giữ cấu hình. Các section khác dẫn chiếu thay vì lặp lại.
- Ưu tiên một sơ đồ architecture rõ ràng; sơ đồ sequence/data flow chỉ bổ sung nếu giải thích thông tin khác có ích. Tránh diagram, bảng và prose diễn giải lại cùng một nội dung.
- Dùng thuật ngữ nhất quán: PerpDEX, Position Interface, Protection Vault, Worker API, Pricer, Keeper, trader, position, protection, quote, settlement, payout. Phân biệt position status với protection status; Testnet tUSDC với USDC Mainnet.
- Viết draft bằng tiếng Việt, giữ English technical terminology. Chỉ dịch sang tiếng Anh sau khi người dùng phê duyệt; bản dịch không thay đổi technical meaning. Nội dung chính thức không chứa ghi chú biên soạn hoặc tranh luận nội bộ.

## 5. Quy tắc xác minh kỹ thuật và giới hạn SOW3

- Mọi signature, endpoint, request/response, data type, validation, permission, error và state transition phải có căn cứ từ code/TDD/requirement liên quan. Ghi path và commit SHA ở phần source review hoặc handoff, không cần lặp mọi source trong prose dành cho partner.
- Không lấy giá trị mẫu trong deployment script, TDD hoặc repo config làm giá trị runtime đã xác minh; không tự đặt URL/contract ID. Nếu thiếu dữ liệu live thì đánh dấu cần xác nhận.
- Không khẳng định test pass, CI pass, WASM deployed hoặc partner integration thành công khi chưa có bằng chứng.
- Phân biệt: implementation hiện tại, requirement dự kiến, recommendation và quyết định đã được xác nhận.
- #24 (Conformance Suite), #25 (SDK), #26 (Indexer) là references cho SOW3. Không mô tả là đã available nếu chưa có evidence. #21, #23, #31 chủ yếu là Mainnet readiness/operations; chỉ giữ phần ảnh hưởng trực tiếp tới Testnet partner khi được xác nhận.
- #38 liên quan trực tiếp tới safety của real positions: phân biệt behavior SOW2 đang có với settlement rules dự kiến. Không tự chốt partial reduction policy; không coi các rule mới đã được triển khai. Nếu có security gap hoặc prerequisite chưa giải quyết, nêu rõ điều kiện trước khi khuyến nghị bật/use case bị ảnh hưởng. Không biến guide thành internal bug-fix plan và cũng không giấu limitation ảnh hưởng đến partner.
- Nếu chưa có partner-specific information, không tự suy diễn partner, phương án tích hợp đã chọn, capital provider, API deployment hoặc technical contact.

## 6. Workflow cho mỗi session (một section)

1. Đọc lại AGENTS.md và trạng thái/handoff ở cuối file hoặc progress record đã được thống nhất. Kiểm tra branch docs hiện tại và source baseline. Đọc section đã duyệt có liên quan để tránh lặp và mâu thuẫn.
2. Chỉ thu thập technical context cần cho section đang làm: live repo tại commit phù hợp, TDD relevant files, issues liên quan và tests. Báo rõ nguồn nào chưa đọc được.
3. Xác định mục tiêu section, nội dung cần có và nội dung thuộc section khác; trình bày đề xuất nhỏ, nêu blockers/decisions cần user xác nhận.
4. Viết một section tiếng Việt theo yêu cầu, không tự chuyển sang section khác hoặc mở rộng toàn bộ guide. Review cùng người dùng.
5. Chỉ sau khi được người dùng phê duyệt và cho phép cập nhật repo, lưu nội dung vào guide mới `perpdex-testnet-integration-guide.md` trên branch docs. Không ghi đè phần đã phê duyệt. Nếu file chưa có, tạo khi section đầu tiên được yêu cầu lưu; nếu đã có, đọc và cập nhật đúng section.
6. Khi được phép commit, cập nhật trạng thái/handoff cùng nội dung đã duyệt (nếu cần, dùng chung commit). Verify nội dung và commit. Không tuyên bố hoàn tất trước khi có bằng chứng.

Handoff phải ngắn, đủ để session mới tiếp tục mà không cần lịch sử chat: section vừa xử lý và trạng thái (chưa bắt đầu/draft/đã duyệt/đã lưu), file hoặc section đã lưu, source commit SHA và paths liên quan, quyết định đã chốt, câu hỏi/limitation còn mở, section tiếp theo. Không ghi secrets. Không đưa handoff nội bộ vào partner-facing guide. Giữ một bản trạng thái hiện hành, không tích lũy log dài dòng.

Nếu session mới chỉ yêu cầu viết một section, không tự động sửa các section khác. Không chỉnh sửa source repository, infrastructure, branch main của repo tài liệu hoặc bất kỳ file nào ngoài phạm vi được phép.

## 7. Definition of Done

Một section được coi là hoàn thành khi đúng mục tiêu trong Table of Contents, đủ technical context cho partner, không lặp hoặc đi sâu nội bộ không cần thiết, facts có nguồn và các điểm chưa xác minh được đánh dấu đúng, không mâu thuẫn với section đã duyệt, và đã được người dùng phê duyệt. Chỉ ghi trạng thái đã lưu khi xác minh được commit. Toàn bộ guide chỉ hoàn thành khi đủ bảy section, cấu hình/limitations và acceptance criteria phù hợp với phạm vi đã thống nhất.

## 8. Trạng thái và handoff hiện tại

- Cấu trúc 7 section và hướng viết mới: người dùng đã đồng ý lưu làm quy tắc biên soạn.
- Tất cả section 1–7: chưa bắt đầu viết guide mới.
- Source baseline: `sow2-implementation@8329542ff8bd2cf49f702d80b8898d7d407aa7c8`.
- Issue reference: 10 issues đã lưu; #38 partial reduction policy chưa được xác nhận. Chưa xác minh CI/runtime hoặc deployment khớp baseline.
- Việc tiếp theo: Section 1 — Introduction. Đọc nguồn liên quan rồi viết nháp riêng trong session mới theo yêu cầu người dùng.
