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

Mỗi session đọc lại file này, issue reference, phần tài liệu đã được phê duyệt có liên quan, live code và TDD tương ứng. Không cần nạp toàn bộ tài liệu kỹ thuật hoặc chat cũ; chỉ đọc phần cần cho section hiện tại. Khi nguồn mâu thuẫn, đối chiếu và xử lý nếu đủ căn cứ; nếu không thể xác minh hoặc cần quyết định nghiệp vụ, ghi lại vấn đề và không đưa giả định thành fact. Trong chế độ thủ công, hỏi người dùng; trong chế độ Work, tiếp tục phần không bị ảnh hưởng và bàn giao unresolved decisions.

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
- Trong chế độ Work, viết toàn bộ partner-facing guide trực tiếp bằng tiếng Anh, kể cả draft và final deliverable; không cần bản tiếng Việt hoặc bước dịch. Trong chế độ thủ công, ngôn ngữ theo yêu cầu người dùng. Nội dung chính thức không chứa ghi chú biên soạn, prompt, agent instructions hoặc tranh luận nội bộ.
- Dùng plain English và văn phong technical documentation tự nhiên, chính xác, trực tiếp; tránh AI-generated phrasing, buzzwords, lời quảng cáo và metadiscourse. Không loại bỏ thuật ngữ kỹ thuật cần thiết, identifiers, requirements hoặc limitations chỉ vì chúng trông phức tạp.

## 5. Quy tắc xác minh kỹ thuật và giới hạn SOW3

- Mọi signature, endpoint, request/response, data type, validation, permission, error và state transition phải có căn cứ từ code/TDD/requirement liên quan. Ghi path và commit SHA ở phần source review hoặc handoff, không cần lặp mọi source trong prose dành cho partner.
- Không lấy giá trị mẫu trong deployment script, TDD hoặc repo config làm giá trị runtime đã xác minh; không tự đặt URL/contract ID. Nếu thiếu dữ liệu live thì đánh dấu cần xác nhận.
- Không khẳng định test pass, CI pass, WASM deployed hoặc partner integration thành công khi chưa có bằng chứng.
- Phân biệt: implementation hiện tại, requirement dự kiến, recommendation và quyết định đã được xác nhận.
- #24 (Conformance Suite), #25 (SDK), #26 (Indexer) là references cho SOW3. Không mô tả là đã available nếu chưa có evidence. #21, #23, #31 chủ yếu là Mainnet readiness/operations; chỉ giữ phần ảnh hưởng trực tiếp tới Testnet partner khi được xác nhận.
- #38 liên quan trực tiếp tới safety của real positions: phân biệt behavior SOW2 đang có với settlement rules dự kiến. Không tự chốt partial reduction policy; không coi các rule mới đã được triển khai. Nếu có security gap hoặc prerequisite chưa giải quyết, nêu rõ điều kiện trước khi khuyến nghị bật/use case bị ảnh hưởng. Không biến guide thành internal bug-fix plan và cũng không giấu limitation ảnh hưởng đến partner.
- Nếu chưa có partner-specific information, không tự suy diễn partner, phương án tích hợp đã chọn, capital provider, API deployment hoặc technical contact.

## 6. Workflow và quyền hạn

### 6.1. Chế độ thủ công (mặc định)

1. Đọc lại AGENTS.md, issue reference, trạng thái/handoff và phần đã duyệt liên quan. Kiểm tra branch và source baseline.
2. Thu thập technical context cần cho section: live repo, TDD, issues, tests; báo nguồn không truy cập được.
3. Xác định phạm vi, blockers và quyết định cần xác nhận; viết một section tiếng Việt theo yêu cầu.
4. Review với người dùng; chỉ lưu hoặc chuyển sang section khác khi được phép. Không tự sửa phần đã duyệt.
5. Verify commit và cập nhật handoff khi được phép.

### 6.2. Chế độ tự động (ChatGPT Work)

Khi người dùng giao nhiệm vụ thực thi [WORK_TASK.md](WORK_TASK.md), Work được phép viết cả bảy section, tự review, sửa, kiểm chứng và commit bản nháp đã review trên branch docs mà không phải chờ phê duyệt từng section. Đây là ngoại lệ có phạm vi rõ ràng đối với workflow thủ công, không phải quyền sửa source code hay chốt business rules.

- Tuân thủ tất cả quy tắc nguồn, phạm vi, ngôn ngữ và cấu trúc ở trên. WORK_TASK.md quy định chi tiết vòng review và quality gates.
- Sau mỗi section: draft → review → sửa → đối chiếu lại → review lần nữa → lưu checkpoint đã kiểm chứng. Không chuyển tiếp nếu còn lỗi có thể giải quyết bằng nguồn.
- Được sửa section đã viết bởi chính Work khi phát hiện conflict với section khác. Nếu liên quan nội dung đã được người dùng phê duyệt từ trước, không tự thay đổi quyết định của người dùng.
- Tự giải quyết lỗi trình bày, thiếu rõ ràng, duplication và technical conflict khi có đủ evidence; ghi căn cứ vào review-report.md. Không tự quyết định các unresolved business/security policies hoặc biến dữ liệu chưa xác minh thành facts.
- Blocker không thể giải quyết phải được cô lập: ghi unresolved-decisions.md, nêu ảnh hưởng và giới hạn ngay tại phần guide liên quan nếu partner cần biết; tiếp tục phần độc lập. Không đánh dấu pass giả hoặc bỏ qua blocker để hoàn thành.
- Sau cả bảy section, phải review xuyên section, sửa và re-review toàn bộ guide. Sau đó thực hiện một tầng Final Editorial Review độc lập để loại bỏ văn phong và meta-language của AI, rồi kiểm tra lại technical meaning trước khi bàn giao. Tuân thủ checklist và gate trong WORK_TASK.md.
- Bản guide do Work bàn giao bằng tiếng Anh ngay từ đầu. Người dùng chỉ review bản cuối; không tự đánh dấu bản nháp là user-approved hoặc partner-ready khi còn blocker.
- Phạm vi file được ghi trong Work: guide mới, review-report.md, unresolved-decisions.md (khi có) và cập nhật trạng thái Section 8 của AGENTS.md. Không chỉnh nội dung quy tắc, issue reference, WORK_TASK.md, source repository, infrastructure, branch khác, hoặc merge/push sang main.
- Repo tài liệu là public: không commit secrets, private keys, credentials, dữ liệu partner chưa được phép công bố hoặc toàn bộ bản sao tài liệu nội bộ. Quyền đọc nguồn không đồng nghĩa quyền công bố nguồn.

### 6.3. Handoff và lưu trạng thái

Giữ một checkpoint ngắn trong Section 8 hoặc review-report.md: section, trạng thái (chưa bắt đầu / draft / đã self-review / blocked / đã lưu / user-approved), source SHA, paths và evidence, quyết định đã chốt, limitation và section tiếp theo. Không tích lũy lịch sử chat; không đưa handoff nội bộ vào guide. Phân biệt self-review PASS với user approval. Khi commit, kiểm tra HEAD và verify nội dung sau ghi; không ghi đè concurrent changes hoặc force-push.

## 7. Definition of Done

- Section: đúng mục tiêu trong Table of Contents, đủ technical context cho partner, không lặp hoặc đi sâu nội bộ không cần thiết, technical facts có nguồn, limitations được nêu rõ, nhất quán với các section liên quan. Chế độ Work phải qua quality gate và re-review sau khi sửa.
- Guide: đủ bảy section, có integration prerequisites, interface contracts, flow, error handling, expected test results, cấu hình và references phù hợp baseline; final cross-section review và final editorial review đã thực hiện; findings có evidence, English prose tự nhiên, không còn AI filler/meta-language có thể loại bỏ, và các sửa đổi văn phong không làm thay đổi technical meaning.
- Nếu còn blocker quan trọng, vẫn bàn giao bản draft tốt nhất có thể nhưng đánh dấu phạm vi chưa sẵn sàng, không gọi là đã hoàn tất integration hoặc đã pass toàn bộ quality gates.
- Chỉ ghi trạng thái đã lưu khi verify được commit. Chỉ ghi trạng thái user-approved khi người dùng thực sự phê duyệt.

## 8. Trạng thái và handoff hiện tại

- Cấu trúc 7 section và hướng viết mới: người dùng đã đồng ý lưu làm quy tắc biên soạn.
- Đã viết và self-review 7/7 section, Final Cross-section Review và Final Editorial Review. Bản tiếng Anh chờ người dùng duyệt.
- Baseline sow2-implementation@8329542ff8bd2cf49f702d80b8898d7d407aa7c8. Xem [review report](review-report.md) và [D2–D4](unresolved-decisions.md).
- D1 đã chốt theo implementation baseline: khi position vẫn Open, size < qty và settle_early thực thi trước expiry, settlement toàn bộ gói; nếu thực thi từ expiry trở đi thì normal expiry settlement. Guide áp dụng chung cho PerpDEX.
- Đã kiểm tra API demo và RPC network ngày 15/12/2026. Tiếp theo xác minh WASM, cấu hình partner, CI và các quy tắc settlement còn mở trước khi bật real positions.
- Independent review R1: đã duyệt phương án A; technical integration, compatibility checks, UI/API integration và controlled Testnet testing trong môi trường cô lập được bắt đầu theo baseline SOW2. Acceptance/enablement cho trader ngoài controlled tests vẫn cần settlement safeguards và deployment verification. R2–R8 còn mở; tiếp theo R2 (API schemas).
- Independent review R2: đã duyệt schema cho 7 core API, supporting actions trình bày ngắn, không mở rộng internal/mock APIs. Tiếp theo R3 (architecture); R4/R7 có phần overlap với R2 nhưng chưa đóng.
- Independent review R3: đã duyệt và cập nhật một Architecture Diagram (On-chain/Off-chain, Stellar RPC, Worker, Wallet, Keeper và contracts). Tiếp theo R4 (Testnet utilities); đối chiếu phần Supporting API actions đã bổ sung tại R2.
- Independent review R4: đã duyệt trình tự chuẩn bị tài khoản Testnet tại Section 3 và dẫn chiếu Supporting API actions tại Section 5; không lặp schemas. R1–R4 đã lưu; tiếp theo R5 (Keeper throughput).
- Independent review R5: đã duyệt và lưu giới hạn Keeper theo reference source (tối đa 10 records và 1 settlement attempt mỗi scheduled run), đồng bộ mục tiêu 5 phút trong Section 6. Không thay đổi implementation, không cam kết throughput. R1–R5 đã lưu; tiếp theo R6 (Activation Delay).
- Independent review R6: đã duyệt và lưu cách mô tả Activation Delay: status Active ngay khi mua, early settlement dùng reference timestamp trước t_active thì payout bằng 0. Đồng bộ Section 5–6; không thêm status hoặc sửa business logic. R1–R6 đã lưu; tiếp theo R7 (technical limitations).
- Independent review R7: đã duyệt đóng finding vì Section 5 đã mô tả volatility table reference và Pricer validation/fallback từ R2. Giữ nguyên guide, chỉ cập nhật review report/handoff. R1–R7 đã lưu; tiếp theo R8 (Final Editorial Review).
- Cross-section review C1: đã duyệt và lưu phân biệt thời điểm reduction với thời điểm settlement thực thi, đồng bộ Section 5–6. C2–C8 và R8 còn mở; tiếp theo C2 (allowlist recheck).
- Cross-section review C2: đã duyệt và lưu phân biệt allowlist validation tại purchase với position read từ PerpDEX ID lưu trong protection tại early settlement. Giữ nguyên limitation và acceptance safeguards. C3–C8 và R8 còn mở; tiếp theo C3 (position owner compatibility).
- Cross-section review C3: đã duyệt và lưu yêu cầu position owner là G-address với Worker purchase flow hiện tại tại Section 3. Giữ nguyên Soroban Address tại Section 4; không mở rộng Smart Contract Wallet support. C4–C8 và R8 còn mở; tiếp theo C4 (error handling).
- Cross-section review C4: đã duyệt và lưu bảng Error Handling theo ba giai đoạn pricing/validation, simulation và execution; phân biệt HTTP errors, rejection objects và RPC receipts. C5–C8 và R8 còn mở; tiếp theo C5 (mark price interface).
- Cross-section review C5: đã duyệt và lưu requirement mark_price hiện tại và hợp lệ khi position Open, không áp đặt cách partner cập nhật giá. Giữ nguyên interface, validation và safeguard #38. C6–C8 và R8 còn mở; tiếp theo C6 (testing environments).
- Cross-section review C6: đã duyệt và lưu phân loại Controlled Environment / Public Testnet cho 8 test cases tại Section 6. Giữ nguyên expected results và acceptance safeguards; chưa chạy tests. C7–C8 và R8 còn mở; tiếp theo C7 (preliminary integration E2E / final acceptance).
- Cross-section review C7: đã duyệt và lưu hai giai đoạn technical integration/preliminary E2E và final acceptance/final E2E tại Section 6–7 và D4. Giữ D3 environment verification, D1 và settlement safeguards. C8 và R8 còn mở; tiếp theo C8 (checkpoint cleanup).
