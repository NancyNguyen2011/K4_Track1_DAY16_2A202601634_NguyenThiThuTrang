# Memo Teardown — Notion

**Nhóm:** Notion Teardown (2 người)  
**Thành viên:** Nguyễn Trung Đức - 2A202601750 · Nguyễn Thị Thu Trang - 2A202601643  

**Vì sao chọn sản phẩm này:** Notion có AI nằm ngay trong tài liệu, cơ sở dữ liệu, tìm kiếm và luồng công việc chứ không chỉ là chatbot độc lập. Lịch sử công khai đủ dài để quan sát cách sản phẩm đi từ bộ công cụ linh hoạt sang “AI workspace” có khả năng hành động.

## §1. Timeline các cập nhật lớn

| Thời điểm | Cập nhật (quyết định sản phẩm) | Context thị trường lúc đó | Nguyên lý cốt lõi |
|---|---|---|---|
| 05/2021–03/2022 | Mở [Notion API beta rồi GA](https://www.notion.com/blog/api-ga), có OAuth, quyền chi tiết và gallery tích hợp. | Dữ liệu làm việc nằm rải rác; Zapier và SaaS integration trở thành hạ tầng phổ biến. API là yêu cầu nhiều nhất của cộng đồng; beta thu hút hơn 30.000 developer. | **Platform > feature:** mở “block graph” cho hệ sinh thái tạo network effect; moat nằm ở workflow và integrations, không chỉ UI. |
| 06/2022–01/2024 | [Mua Cron](https://www.notion.com/blog/notion-acquires-cron), sau đó đổi thành [Notion Calendar](https://www.notion.com/blog/introducing-notion-calendar) và nối lịch với notes, tasks, projects. | Google Calendar/Microsoft Outlook thống trị lịch nhưng tách rời nơi công việc được ghi và quản lý. | **Adjacent workflow expansion:** chiếm một điểm chạm tần suất cao (“thời gian”) để khép vòng từ kế hoạch đến thực thi; mua năng lực nhanh hơn tự xây. |
| 11/2022–02/2023 | Ra [Notion AI private alpha](https://www.notion.com/blog/introducing-notion-ai), rồi GA sau 10 tuần thu phản hồi. | Generative AI bùng nổ; Notion có quyền truy cập sớm GPT‑4. Waitlist vượt 2 triệu, cao hơn mạnh kỳ vọng ban đầu. | **x10 + learning loop:** ship sớm vào nơi user đã viết; usage/feedback giúp đổi positioning từ “AI viết hộ” sang “partner cải thiện bản nháp”. |
| 11/2023 | Ra [Q&A trên toàn workspace](https://www.notion.com/blog/behind-the-scenes-notion-ai), chuyển từ sinh văn bản sang trả lời dựa trên knowledge của user. | Chatbot nền tảng ngày càng tốt, khiến writing wrapper dễ bị sao chép; doanh nghiệp lại thiếu khả năng tìm tri thức nội bộ. | **Context moat / wrapper → moat:** model có thể thay, nhưng dữ liệu, cấu trúc trang, quyền truy cập và ngữ cảnh workspace khó bị model nền hấp thụ. |
| 01/2024 | Chính thức đưa Cron thành Notion Calendar, đặt “time layer” cạnh docs/projects. | Các bộ productivity cạnh tranh theo suite; user chịu chi phí chuyển ngữ cảnh giữa lịch, task và tài liệu. | **Suite bundling & workflow moat:** giảm context switching và tăng số bề mặt dữ liệu mà AI có thể hiểu. |
| 05/2025 | Ra [AI Meeting Notes, Enterprise Search, Research Mode](https://www.notion.com/releases/2025-05-13); đồng thời gộp unlimited AI vào Business/Enterprise thay vì add-on rời. | Microsoft/Google bundling Copilot/Gemini vào work suite; Otter/Granola chiếm meeting notes; tri thức doanh nghiệp trải trên Slack, Drive, GitHub, Jira. | **Capture → structure → retrieval** và **monetization by bundle:** tự thu dữ liệu cuộc họp, nối external knowledge, dùng AI làm lý do nâng hạng team. |
| 09/2025–07/2026 | Notion 3.0 đưa Agent từ “trả lời” sang tạo/sửa/thực thi; [Notion 3.6](https://www.notion.com/releases/2026-07-01) điều phối Claude/Cursor, thêm Outlook, file Microsoft và audit log. | Agent chuyển từ demo chat sang workflow end-to-end; doanh nghiệp cần permission, quan sát và tránh khóa vào một model. | **System of action + model agnosticism:** Notion giữ memory, permission và orchestration; model là thành phần có thể thay. Auditability biến prototype thành sản phẩm enterprise. |

**Vì sao chọn những mốc này:** Bảy mốc trên làm thay đổi ít nhất một trong bốn thứ: bề mặt workflow, lợi thế phòng thủ, tệp khách hàng hoặc cách kiếm tiền. Nhóm loại các mốc như dark mode, chỉnh editor và các nâng cấp AI nhỏ vì chúng cải thiện trải nghiệm nhưng không đổi “Notion là gì” hay cách sản phẩm cạnh tranh. Calendar xuất hiện hai lần có chủ ý: thương vụ Cron là quyết định *mua adjacency*, còn lần rebrand/tích hợp là quyết định *biến adjacency thành suite*.

## §2. Tệp user & JTBD

| | Early adopters (2016–2022) | Tệp hiện tại (2025–2026) |
|---|---|---|
| **Đặc điểm** | Founder, product/designer và knowledge worker ở startup nhỏ; thích no-code, sẵn sàng tự dựng database/template, đang ghép Docs + Trello + wiki. | Team 50–5.000+ người ở product, engineering, GTM và operations; admin quan tâm quyền, bảo mật, audit; nhân viên không muốn học prompt hay tìm ở nhiều app. |
| **JTBD chính** | “Khi notes, task và wiki rời rạc, tôi muốn tự lắp một workspace linh hoạt để tổ chức công việc theo cách của mình.” | “Khi tri thức và quyết định nằm rải ở docs, họp, Slack và Drive, tôi muốn một trợ lý có quyền phù hợp tìm đúng context và hoàn thành công việc có thể kiểm soát.” |
| **Trước đó làm bằng cách nào** | Dùng Google Docs/Evernote để viết, Trello/Asana để quản lý việc, spreadsheet để theo dõi; copy link và cập nhật thủ công. | Tìm thủ công hoặc hỏi đồng nghiệp; dùng Copilot/ChatGPT rồi copy-paste; dùng riêng Otter/Granola cho họp và Zapier cho automation. |
| **Mốc gây dịch chuyển** | API + templates biến Notion thành platform cho power user. | Q&A (2023) mở “company brain”; AI Meeting Notes + Enterprise Search + pricing Business (2025) và Agent (2025–2026) biến nó thành hệ thống cho cả team. |

### Dịch chuyển tệp

Notion ban đầu thắng nhờ khả năng “tự lắp phần mềm” cho cá nhân/power user. Q&A làm dữ liệu chung hữu ích với cả người không biết cấu trúc workspace; mốc 05/2025 nối tri thức ngoài Notion và đóng gói AI vào Business; Agent cùng audit log đưa sản phẩm qua ngưỡng mua hàng của enterprise. Dịch chuyển chính là từ **người tự xây workspace** sang **tổ chức thuê một lớp memory + action dùng chung**.

### Switching cost — 4 forces

| Lực | Phân tích |
|---|---|
| **Push of current situation** | Docs, task, lịch, họp và chat phân mảnh; tìm kiếm theo keyword không trả lời được “quyết định nào đã được chốt và ai làm tiếp?”. |
| **Pull of Notion** | Một workspace linh hoạt; template/import giảm thời gian khởi tạo; AI dùng context có sẵn, Meeting Notes tự capture và Agent biến knowledge thành hành động. |
| **Anxiety of switching** | Sợ migration sai cấu trúc/quyền; learning curve của database; lo AI truy cập dữ liệu nhạy cảm, hallucination và chi phí/credit khó đoán. |
| **Habit of present** | Team đã quen Google/Microsoft/Slack; link, automation, taxonomy và quy trình phê duyệt cũ đã ăn sâu; đồng nghiệp không muốn học công cụ mới. |

**Lực giữ user mạnh nhất sau khi đã dùng Notion:** habit mới cộng với data/workflow moat—database relation, template, permission, integration và lịch sử quyết định đã nằm trong workspace. Nếu khả năng export/migrate và agent đa nền tảng làm chi phí này biến mất, Notion phải thắng bằng chất lượng workflow và trust chứ không thể dựa vào lock-in.

## §3. Ba dự đoán hướng đi (08/2026–08/2027)

### Dự đoán 1 *(loại: mở rộng tính năng)*

- **Dự đoán:** Notion sẽ biến External Agents/Custom Agents thành workflow chạy theo trigger và lịch, có approval step, rollback, cost cap và dashboard đánh giá kết quả thay vì chủ yếu được gọi trong chat/board.
- **Lập luận:** Mốc Agent và external-agent orchestration 2025–2026 đã đưa Notion sang system of action; audit log ở §1 và anxiety về quyền/hallucination ở §2 cho thấy “chạy được” chưa đủ—enterprise cần kiểm soát, đo lường và phục hồi.

### Dự đoán 2 *(loại: mở rộng segment)*

- **Dự đoán:** Notion sẽ đóng gói các “role agent” có sẵn cho ít nhất GTM/CS và product ops (ví dụ account brief, cập nhật CRM, triage feedback), nhưng vẫn ở dạng configurable horizontal workflow thay vì thành Vertical AI thuần.
- **Lập luận:** Enterprise Search đã nối Salesforce/Zendesk/Slack/Drive và Agent đã đọc–ghi nhiều nguồn (§1); tệp hiện tại cần hoàn thành công việc chứ không chỉ tìm câu trả lời (§2). Template/community là kênh phân phối tự nhiên cho role agent, trong khi Notion chưa có domain expertise sâu để thắng các vertical chuyên biệt.

### Dự đoán 3 *(loại: mô hình kiếm tiền)*

- **Dự đoán:** Business/Enterprise vẫn bundle AI cơ bản, nhưng hành động agent nền và connector cao cấp sẽ được tính theo pooled credits/usage kèm quota, budget và báo cáo ROI ở cấp workspace.
- **Lập luận:** Mốc 05/2025 dùng bundle để thúc đẩy adoption, còn agent end-to-end tạo chi phí model biến thiên lớn. Admin enterprise trong §2 cần dự toán và audit; vì thế subscription mở cửa, usage pricing thu phần giá trị của automation.

**Dự đoán tự tin nhất:** Dự đoán 1. **Giả định có thể làm nó gãy:** doanh nghiệp không cho agent quyền ghi do rủi ro cao, hoặc Microsoft/Google chiếm orchestration nhờ quyền mặc định trên email/lịch/docs.

## §4. AI Log

| Việc | AI làm hay nhóm làm? | Nhóm kiểm chứng/phán đoán lại thế nào? |
|---|---|---|
| Đọc đề, trích checklist và dựng cấu trúc memo | AI tổng hợp | Thành viên đối chiếu `yeu_cau.txt`, Step 0–4, `finish.txt`; giữ đúng 4 phần và 2 đầu ra bắt buộc. |
| Tìm mốc ứng viên và context | AI hỗ trợ research | Mỗi mốc trong bảng được nối tới trang Notion chính thức; ngày và nội dung đối chiếu blog/releases, không dùng search snippet làm nguồn cuối. |
| Chọn 7 mốc, loại changelog nhỏ | AI đề xuất; nhóm chịu trách nhiệm phán đoán | Nhóm kiểm tra từng mốc có đổi platform/workflow/segment/pricing; loại update chỉ vá hoặc tinh chỉnh UI. |
| Revert từng mốc về nguyên lý | AI gợi ý khái niệm | Nhóm chất vấn quan hệ nhân quả, không dùng nhãn chung “để tăng trưởng”; mỗi nguyên lý nêu cơ chế và điều kiện đúng. |
| Early adopter, current segment và JTBD | AI tổng hợp giả thuyết từ nguồn/review được cung cấp | Nhóm viết lại JTBD theo “việc cần làm”, nối segment shift trực tiếp về Q&A, Enterprise Search, pricing và Agent. |
| Ba dự đoán | AI tạo phương án; cả hai thành viên chọn và sửa | Chỉ giữ dự đoán cụ thể, có thời hạn và dấu hiệu kiểm chứng; mỗi lập luận bắt buộc trỏ về §1–§2. |
| Viết memo và thiết kế slide | AI soạn bản đầu | Cả hai thành viên phải đọc toàn bộ, kiểm tra link, thay tên thành viên 2 và tập trả lời phản biện trước khi nộp. |

## Nguồn bổ sung cho user/JTBD

- [Notion Customer Stories](https://www.notion.com/customers) — use case team hiện tại.
- [Notion Templates](https://www.notion.com/templates) — dấu vết về use case và community-led distribution.
- [G2 Notion Reviews](https://www.g2.com/products/notion/reviews) và [Product Hunt](https://www.producthunt.com/products/notion) — ngôn ngữ người dùng, early-adopter signal.
- [Import data into Notion](https://www.notion.com/help/import-data-into-notion) và [Export content](https://www.notion.com/help/export-your-content) — anxiety và switching cost.


