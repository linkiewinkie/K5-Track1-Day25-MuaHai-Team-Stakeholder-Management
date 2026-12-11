# Bài 2 · Pitch kết luận trước và RACI

Dự án: **FunnelDoctor** — AI Agent chẩn đoán phễu bán hàng (Facebook Ads → Messenger/Pancake → đơn Odoo → giao nhận COD). Marketer phân tích và gửi đề xuất, Manager phê duyệt. Giai đoạn: thử nghiệm, đã có bộ kiểm thử, chưa dùng chính thức.

## Stakeholder chính

- Người / vai trò: **Manager** (người phê duyệt đề xuất của Marketer và quyết định cho dùng chính thức).
- Mối lo chính: Marketer làm nhanh hơn nên đề xuất đổ lên Manager nhiều hơn. Manager sợ quá tải, sợ duyệt nhầm một đề xuất AI sai (tốn ngân sách quảng cáo) và là người chịu trách nhiệm khi sai. Họ cũng khó biết nên duyệt cái nào trước.

## Pitch của nhóm · tối đa nửa trang

Đề xuất Manager duyệt pilot FunnelDoctor 2 tuần với 2–3 Marketer, chỉ đọc dữ liệu, giới hạn số đề xuất mỗi ngày và duyệt cuối bởi Manager. Nhóm cần kiểm chứng lợi ích phân tích phễu mà không tăng quá tải duyệt hoặc để AI tự đổi quảng cáo, giá hay nhắn khách.

Theo kết quả TV2 ghi trong commit `d27c341`, khảo sát nêu 6,2 giờ/lần phân tích; bộ test có Top-3 nguyên nhân đúng 100%, câu hỏi tự do 87,9%, chi phí 0,027 USD/câu; trợ lý Manager giảm 60% thao tác và chặn 112/112 ca tấn công thử. **P90 31 giây chưa đạt mục tiêu 30 giây.** Các số này chưa kèm dữ liệu gốc trong repo, chưa chứng minh hiệu quả dùng thật; xem [nguồn và giới hạn](../../TEAM.md).

Trước D7 (D1 là ngày nhóm thống nhất bắt đầu), xin Manager duyệt phạm vi, mức trần đề xuất/ngày và ngưỡng pilot: tỷ lệ đề xuất được Marketer duyệt ≥ 90%, P90 ≤ 30 giây, không lộ PII. Thu và TV3 ghi số đếm, thời gian và lỗi theo phiên bản; Manager cử đầu mối rà báo cáo cuối mỗi tuần, rồi quyết định có dùng chính thức sau pilot.

**Phản biện có khả năng gặp:** "Marketer gửi nhiều đề xuất hơn thì tôi duyệt không xuể. AI sai một lần là mất tiền quảng cáo, và tôi là người chịu trách nhiệm."

**Câu trả lời:** Hai lớp bảo vệ. (1) AI chỉ đọc, mọi nhận định có mã bằng chứng, thiếu căn cứ thì báo "chưa đủ căn cứ" và không đoán, nên Manager kiểm tra từng đề xuất được ngay. Việc sửa hoặc bác bỏ phải ghi lý do và không ghi đè bản gốc. (2) Trợ lý Manager lọc, tóm tắt và xếp ưu tiên đề xuất (giảm 60% thao tác trong bộ kiểm thử). Trong 2 tuần chạy thử, nhóm cap số đề xuất mỗi ngày ở mức Manager đồng ý. Nhóm theo dõi cả số đề xuất bị bác bỏ, và nếu có lần lộ PII hoặc AI ghi vào hệ thống nguồn thì Trưởng nhóm tạm dừng ngay (xem RACI).

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn (hỏi trước) · I: thông báo (báo sau). Mỗi dòng đúng một A là người, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; Manager chỉ là A ở quyết định thuộc quyền của họ (phê duyệt đề xuất) và cần được xác nhận.

Vai trò trong team (theo [phân công](../../TEAM.md)): **TV1** = Trưởng nhóm (Nguyễn Xuân Khánh Linh); **TV2 / Thu** = phụ trách pitch, số đo và xin quyết định (Đặng Minh Thu); **TV3** = phụ trách kỹ thuật, an toàn dữ liệu (Nguyễn Thị Khánh Linh).

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Đo kết quả chạy thử 2 tuần (tỷ lệ duyệt, P90, lỗi, số lần bác bỏ) | TV3, Thu | Thu | Marketer tham gia thử | Manager, Trưởng nhóm |
| Đưa P90 từ 31 giây xuống ≤ 30 giây | TV3 | Trưởng nhóm (TV1) | Thu | Manager |
| Kiểm tra che PII và quyền chỉ đọc trước khi chạy thử | TV3 | Trưởng nhóm (TV1) | Thu, người giữ dữ liệu | Manager, Marketer |
| Phê duyệt từng đề xuất AI mà Marketer gửi lên (quyết định của Manager, cần Manager xác nhận) | Marketer | Manager | Thu (xem bằng chứng) | Trưởng nhóm |
| **Tạm dừng hệ thống** (khi lộ PII, AI ghi vào hệ thống nguồn, hoặc ≥ 2 đề xuất sai nghiêm trọng được duyệt) | TV3 (tắt công cụ, ngắt kết nối) | Trưởng nhóm (TV1) | Thu | Manager, Marketer |
| **Xin quyết định dùng chính thức** | Thu (soạn pitch và báo cáo số đo) | Trưởng nhóm (TV1) | Manager (người quyết định), TV3 | Marketer, các stakeholder còn lại |

Ghi chú: ở dòng "Xin quyết định dùng chính thức", việc *xin* thuộc team nên A là Trưởng nhóm. Bản thân quyết định cho dùng là của Manager, đã được nêu ở phần "Việc cần quyết định" và cần Manager xác nhận.

## Rà RACI và pitch cá nhân TV3

TV3 rà: đủ 6 dòng, mỗi dòng một A và ít nhất một R. Dòng phê duyệt đề xuất là quyết định bên ngoài; cần xác nhận Manager là cá nhân có thẩm quyền. Dòng xin dùng chính thức có A là TV1 cho việc chuẩn bị/xin; Manager vẫn quyết định go-live. Chốt điều kiện dừng và ủy quyền thao tác trước pilot để TV3 dừng ngay khi có sự cố, báo I sau; không đợi họp tham vấn khi sự cố xảy ra.

**Người nghe khác Manager: người giữ dữ liệu.** Em đề xuất anh/chị duyệt phạm vi dữ liệu chỉ đọc cho pilot FunnelDoctor trong hai tuần. Nhóm sẽ gửi danh mục trường cần dùng, cách che PII và log truy cập để anh/chị kiểm tra trước khi kết nối. Xin anh/chị xác nhận các trường được phép dùng, thời hạn lưu và đầu mối thu hồi quyền trước D7.

Pitch này là bản soạn, chưa gửi; TV3 cần xác nhận cam kết với người giữ dữ liệu.
