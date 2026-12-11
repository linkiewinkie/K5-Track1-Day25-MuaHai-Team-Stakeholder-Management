# Bài 2 · Pitch kết luận trước và RACI

Dự án: **FunnelDoctor** — AI Agent chẩn đoán phễu bán hàng (Facebook Ads → Messenger/Pancake → đơn Odoo → giao nhận COD). Marketer phân tích và gửi đề xuất, Manager phê duyệt. Giai đoạn: thử nghiệm, đã có bộ kiểm thử, chưa dùng chính thức.

## Stakeholder chính

- Người / vai trò: **Manager** (người phê duyệt đề xuất của Marketer và quyết định cho dùng chính thức).
- Mối lo chính: Marketer làm nhanh hơn nên đề xuất đổ lên Manager nhiều hơn. Manager sợ quá tải, sợ duyệt nhầm một đề xuất AI sai (tốn ngân sách quảng cáo) và là người chịu trách nhiệm khi sai. Họ cũng khó biết nên duyệt cái nào trước.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Cho phép chạy thử FunnelDoctor 2 tuần với 2–3 Marketer, ở chế độ chỉ đọc và Manager vẫn là người duyệt cuối. Hết 2 tuần, Manager quyết định dùng chính thức hay không dựa trên số đo.
- **Lý do:** Tìm nguyên nhân mất khách hiện mất trung bình 6,2 giờ mỗi lần phân tích. Agent rút ngắn bước này, còn trợ lý Manager xếp hạng ưu tiên để đề xuất tăng lên mà Manager không bị quá tải. Chạy thử có giới hạn thì rủi ro thấp: AI không được tự đổi quảng cáo, giá hay nhắn khách.
- **Bằng chứng:**
  - Khảo sát 100 chuyên gia marketing: 6,2 giờ mỗi lần tìm nguyên nhân (số liệu của team).
  - Bộ kiểm thử xây từ quy trình thực tế của chuyên gia: lỗi xử lý 0%, xác định đúng khâu tụt 100%, nguyên nhân đúng trong Top-3 là 100%, câu hỏi tự do 87,9%, không lộ PII 100%, chi phí 0,027 USD/câu hỏi (mục tiêu ≤ 0,05).
  - Trợ lý Manager: giảm 60% số thao tác so với thủ công, chọn đúng công cụ 96,3%, chặn 112/112 ca tấn công thử.
  - Điểm chưa đạt: thời gian phản hồi P90 là 31 giây, mục tiêu ≤ 30 giây.
  - Giới hạn cần nói thẳng: bộ kiểm thử là dữ liệu của team, chưa phải dùng thật. Vì vậy cần chạy thử để đo. Chỉ số North Star là tỷ lệ đề xuất AI được Marketer phê duyệt, mục tiêu 90%. Con số này cần đo lại trong 2 tuần chạy thử.
- **Việc cần quyết định:** Manager chốt **trước thứ Sáu tuần này** về 3 việc: (1) đồng ý chạy thử 2 tuần với 2–3 Marketer, (2) đồng ý ngưỡng thành công (tỷ lệ duyệt ≥ 90%, P90 ≤ 30 giây, 0 lần lộ PII), (3) cử một người đại diện xem báo cáo cuối tuần 1 và tuần 2.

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

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
