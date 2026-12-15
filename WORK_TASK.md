# WORK_TASK.md — Autonomous writing & iterative review

## 1. Nhiệm vụ

Tạo mới toàn bộ TOSBI — PerpDEX Testnet Integration Guide dành cho Developer và AI Coding Agent của partner, theo đúng bảy section trong AGENTS.md. Tự nghiên cứu, viết, phản biện, sửa và xác minh từng section rồi toàn bộ tài liệu. Không cần người dùng duyệt từng phần. Bàn giao một bản nháp tiếng Việt đã được self-review để người dùng phê duyệt cuối cùng.

TOSBI đã hoàn thành SOW2 theo xác nhận của người dùng. Mục tiêu là tích hợp phiên bản hiện có trên Stellar Testnet; không phải xây hệ thống mới hay chờ toàn bộ SOW3. Tập trung vào partner, không viết tutorial hoặc TDD thứ hai.

## 2. Preflight — bắt buộc trước khi viết

1. Truy cập repo tài liệu [PotTy000/TOSBI-Integration](https://github.com/PotTy000/TOSBI-Integration/tree/docs/update-issues-22-25), branch **docs/update-issues-22-25**. Đọc AGENTS.md và github-issues-reference.md tại HEAD; kiểm tra các file đã có và progress để resume an toàn. Không đọc hoặc sử dụng guide cũ trên main.
2. Kiểm tra quyền đọc GitHub source [TOSBI-PROJECT/tosbi](https://github.com/TOSBI-PROJECT/tosbi/tree/sow2-implementation) và khả năng ghi đúng docs branch. Baseline đã chốt: `8329542ff8bd2cf49f702d80b8898d7d407aa7c8`. Kiểm tra HEAD của sow2-implementation; nếu khác, ghi nhận và giữ baseline đã chốt, không tự trộn versions.
3. Đọc Project Sources: `tosbi-tdd-main.zip` (đọc AGENTS.md trong zip và docs liên quan), `Instaward_SOW2_TOSBI`. Xác minh source files thực sự truy cập được. Nếu Work không thấy Project Sources, cần người dùng cung cấp quyền truy cập hoặc file; không thay bằng suy đoán hay nguồn public không tương đương.
4. Đọc issue reference trên docs branch, xác định yêu cầu SOW2, các tham chiếu SOW3 và blockers. Không coi source notes hay draft issues là chứng cứ test/deployment.
5. Lập source map ngắn theo section, ghi repo/commit, TDD snapshot nếu xác định được, paths và evidence. Kiểm tra source tree, config, tests liên quan; ưu tiên đọc đúng file/range thay vì nạp toàn bộ repo một lần. Không cần giữ toàn bộ lịch sử chat.
6. Chỉ dùng quyền read đối với source repo và deployment. Có thể kiểm tra public read-only endpoints/RPC nếu biết địa chỉ thật; không gửi transaction, faucet request, deploy, upgrade, rotate key hoặc thay đổi configuration. Không tự tìm hay công bố secrets; repo tài liệu là public. Nếu không đủ quyền hoặc thiếu nguồn cốt lõi, báo rõ, làm phần có căn cứ và không đánh dấu complete giả.

## 3. Vòng lặp bắt buộc — từng section

Thực hiện tuần tự 1–7 theo Table of Contents của AGENTS.md. Đừng chỉ viết hết rồi mới review.

### A. Research & draft

- Đọc relevant source code, TDD, tests, issue references và các section đã viết; nêu mục tiêu và thông tin partner cần.
- Kiểm tra sự khác nhau giữa required behavior, actual implementation, dự kiến SOW3 và deployment evidence.
- Viết nháp tiếng Việt, giữ thuật ngữ kỹ thuật tiếng Anh. Ưu tiên actionable interface/data requirements và concise examples khi cần. Không chèn thông tin chưa xác minh như một fact.

### B. Independent review pass

Đọc lại section như một reviewer khác, từ góc nhìn partner Developer và AI Coding Agent. Không chỉ đánh giá chung chung. Với mỗi finding, ghi section/đoạn, mức độ (blocker/major/minor), lỗi cụ thể, căn cứ, cách sửa, kết quả sau sửa.

| Quality gate | Câu hỏi bắt buộc |
| --- | --- |
| Technical accuracy | Signatures, schemas, encoding, units, enum values, validation, errors, authorization và state transitions có khớp source tại baseline không? |
| Completeness | Partner có đủ đầu vào, điều kiện, trách nhiệm, output/expected behavior và references cần cho mục này không? |
| Clarity | Có câu mơ hồ, thuật ngữ không định nghĩa, claim quá rộng, thiếu chủ thể hoặc bước chuyển trạng thái dễ hiểu nhầm không? |
| Consistency | Có conflict với code/TDD/requirements hoặc section trước, terminology, assumptions và examples không? |
| Relevance & redundancy | Có chi tiết nội bộ không cần thiết, nội dung trùng hoặc đặt sai section không? |
| Safety & limitations | Có bỏ sót security constraints, known limitations, dependencies, #38 settlement gaps hoặc điều kiện chưa đủ để dùng real positions không? |
| Source verification | Có evidence cho từng claim quan trọng; phân biệt config reference, runtime evidence, expected tests và tests thực sự chạy không? |

Ghi PASS/FAIL/BLOCKED (hoặc N/A có lý do) theo từng gate. Không tự ghi PASS khi thiếu evidence.

### C. Revise & verify

- Sửa tất cả findings có thể giải quyết. Đọc lại nguồn gốc nếu gặp technical conflict. Không ưu tiên một bản TDD cũ một cách máy móc khi code đã thay đổi; phân biệt design requirement với actual behavior. Nếu cả hai nguồn mô tả khác nhau, ghi mismatch và kết luận trong phạm vi evidence.
- Sửa unclear wording, thiếu context, trùng lặp, cross-references và contradictions; có thể quay lại section Work đã viết trước đó nếu cần để thống nhất toàn bộ.
- Sau mỗi sửa, kiểm tra lại claim, test expectation hoặc đoạn bị ảnh hưởng. Review lại toàn section; lặp vòng B–C đến khi hết findings có thể giải quyết. Không dừng sau đúng một vòng nếu vẫn còn lỗi sửa được.
- Nếu không thể giải quyết bằng nguồn truy cập được, ghi unresolved decision/blocker với căn cứ, tác động, nội dung bị ảnh hưởng, người/điều kiện cần xác nhận và phạm vi có thể tiếp tục. Không tự quyết partial reduction policy #38, không bịa SDK/Indexer/Conformance availability, URLs, contract IDs, partner-specific values hoặc test results.
- Chỉ chuyển section khi các findings có thể xử lý đã được sửa và re-review. Nếu gate còn BLOCKED, lưu trạng thái blocked/reviewed-with-limitations, nêu điều kiện cần thiết trong guide khi ảnh hưởng partner; tiếp tục section độc lập. Nếu nguồn mới giải quyết blocker, quay lại review lại section liên quan.

### D. Checkpoint

Lưu section đã qua review (hoặc bản draft có giới hạn được đánh dấu chính xác) vào `perpdex-testnet-integration-guide.md`, cập nhật review-report.md và trạng thái/handoff. Commit theo checkpoint trên branch docs nếu quyền cho phép, kiểm tra HEAD trước ghi và verify nội dung sau ghi. Không force-push, không ghi đè thay đổi khác. Nếu không ghi được GitHub, bàn giao file đầy đủ và báo rõ chưa commit. Không coi checkpoint là user approval.

## 4. Focus theo section

| Section | Trọng tâm review |
| --- | --- |
| 1. Introduction | Đúng mục tiêu và phạm vi Testnet, không overclaim về SOW3, không biến thành marketing. |
| 2. Integration Architecture | Integration points, trust boundaries, roles và sơ đồ thống nhất với code; không lặp toàn bộ flow chi tiết. |
| 3. Integration Requirements | Prerequisites của hai bên, compatible wallet/assets/interface, capital/configuration, thông tin cần trao đổi; không tự chốt thông tin partner. |
| 4. Position Interface | Function signature, ID format, field types, enum, fixed-point precision, lifecycle, error behavior và native/adapter compatibility; phân biệt rule đã có và #38. |
| 5. Protection Integration | Quote, signing, submit, tracking, settlement, payout; exact API semantics, response/status/errors, time constraints và mapping IDs; phân biệt mock-only actions và partner actions. |
| 6. Integration Testing | Compatibility, happy path LONG/SHORT, rejection cases, settlement và evidence; test scenario không đồng nghĩa test pass, không gắn nhãn conformance suite đã có khi chưa xác minh. |
| 7. Testnet Configuration & References | Network, endpoints, contract IDs, supported assets/parameters và references; xác minh hoặc đánh dấu chưa xác minh; limitations và điều kiện bắt đầu tích hợp. |

## 5. Final cross-section review — bắt buộc

Sau khi có đủ bảy section, đọc lại toàn bộ guide như một tài liệu độc lập, không dựa vào chat. Thực hiện tối thiểu một vòng review kỹ thuật và một vòng review usability/consistency, sửa và re-review các phần bị ảnh hưởng.

- Kiểm tra section boundaries, heading/cross-reference/link, thuật ngữ, diagrams, examples, units, IDs, authorization, state model, error semantics và requirements xuyên suốt.
- Walkthrough từ góc nhìn một partner chưa biết TOSBI: từ compatibility/discovery → prerequisites → position interface → quote/purchase → tracking/settlement → verification. Xác định bất kỳ bước nào không đủ thông tin để tiến hành; giải quyết từ nguồn hoặc nêu điều kiện cụ thể.
- Đối chiếu lại các technical claims quan trọng tại baseline với code/TDD/tests; đọc trực tiếp source cho thông tin còn nghi ngờ. Phân biệt runtime chưa xác minh và tests chưa thực thi. Không chạy thao tác làm thay đổi deployment.
- Kiểm tra #38, safety/financial constraints, và SOW3 features không bị trình bày như đã deployed. Kiểm tra không dùng nội dung guide cũ, không đưa internal implementation roadmap vào guide, không tiết lộ thông tin nhạy cảm.
- Loại bỏ duplication, làm rõ câu mơ hồ, sửa conflicts có evidence và review lại sau mọi thay đổi. Không chỉ xuất review report mà để nguyên lỗi trong guide.
- Xác minh toàn bộ findings: resolved với evidence hoặc unresolved có tác động và điều kiện đóng. Không gọi tài liệu partner-ready nếu còn blocker cản trở tích hợp. Không cần user approval giữa các vòng; người dùng duyệt cuối.

## 6. Deliverables và tiêu chí bàn giao

| File | Yêu cầu |
| --- | --- |
| `perpdex-testnet-integration-guide.md` | Một guide tiếng Việt hoàn chỉnh về cấu trúc, đủ bảy section và technical context có căn cứ, đã sửa qua các vòng review, không chứa log biên soạn. Nếu còn blocker, đánh dấu draft/limitations rõ ràng. |
| `review-report.md` | Source map (commit, paths, TDD sections, issue references), checkpoint/progress, quality gate từng section, findings thực tế và bằng chứng sau sửa, final cross-section review, test/deployment verification status, giới hạn xác minh. Giữ cô đọng, không chép toàn bộ nguồn. |
| `unresolved-decisions.md` | Chỉ tạo khi có điểm không thể tự giải quyết: ID, câu hỏi/decision, bằng chứng mâu thuẫn hoặc thiếu, ảnh hưởng, options có căn cứ, owner/điều kiện xác nhận. Nếu không có, ghi rõ trong review report. |

Chỉ ghi các file trên và cập nhật trạng thái/handoff của AGENTS.md. Không thay đổi quy tắc hoặc issue reference, source repo, infrastructure, branch main hoặc tự merge PR. Không xuất bản dữ liệu riêng tư/nhạy cảm. Không tự dịch guide sang tiếng Anh trước khi người dùng duyệt bản tiếng Việt.

Bàn giao cuối cùng: link các file và commit SHA đã verify, tiến độ 7 section, tóm tắt các vấn đề quan trọng đã sửa, quality gates còn blocked (nếu có), các câu hỏi thực sự cần người dùng quyết định. Phân biệt draft đã self-review và bản đã được người dùng phê duyệt.

**Success condition:** Work tự viết và tự sửa các lỗi có thể giải quyết, bàn giao bản tốt nhất có thể dựa trên nguồn thật; không bắt người dùng điều phối từng section và không che giấu những điểm còn thiếu. Nếu bị giới hạn quyền truy cập hoặc thời gian thực thi, giữ checkpoint trung thực để resume thay vì tuyên bố đã hoàn thành.
