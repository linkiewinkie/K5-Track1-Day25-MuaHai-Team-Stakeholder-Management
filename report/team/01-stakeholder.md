# Bài 1 · Stakeholder FunnelDoctor

**Bản đề xuất để TV1 chốt.** Vai trò lấy từ luồng Facebook Ads → Messenger/Pancake → Odoo → COD và bài 2. Chưa có phỏng vấn xác nhận thái độ; phân loại dưới đây dựa trên quyền giả định, cần xác minh trước nộp.

| Ảnh hưởng | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| Cao | Quản trị hạ tầng, bảo mật: có quyền chặn kết nối nhưng giả định chỉ tham gia mốc duyệt | Manager: duyệt và chịu tải đề xuất; chủ dữ liệu: cấp quyền và chịu trách nhiệm dữ liệu |
| Thấp | Đơn vị chưa tham gia pilot: chưa dùng hoặc cấp nguồn lực | Marketer: dùng hằng ngày; người có thông tin trong dữ liệu: chịu tác động về riêng tư |

| Người / vai trò | Thái độ cần xác minh | Được / mất | Mối lo | Hành động và thời điểm |
| --- | --- | --- | --- | --- |
| Manager | Thận trọng theo mối lo TV2 ghi; chưa phỏng vấn | Có ưu tiên xử lý / tăng tải duyệt, trách nhiệm chi phí | Duyệt nhầm đề xuất AI | Chốt mức trần đề xuất/ngày, ngưỡng pilot và quyền dừng trước D7. |
| Marketer | Chưa xác nhận; ứng viên Champion nếu chủ động thử | Giảm công phân tích / thêm công kiểm tra | Chẩn đoán sai khâu tụt | Mời 2–3 người chấm cùng bộ tình huống và baseline trong D1–D7. |
| Chủ dữ liệu | Chưa xác nhận | Dữ liệu được khai thác / công chuẩn hóa, cấp quyền | Ghép nguồn sai hoặc dùng quá phạm vi | Chốt trường, khóa ghép, quyền và lưu/xóa trước kết nối. |
| Người phụ trách bảo mật | Chưa xác nhận; cần trao đổi rủi ro | Truy cập có kiểm soát / thêm việc rà | PII, prompt injection, ghi ngược nguồn | Rà quyền chỉ đọc, che PII và ca tấn công trước pilot/go-live. |
| Quản trị hạ tầng | Chưa xác nhận | Quy trình rõ hơn / tải vận hành | P90 cao, khó quay lui | Chốt log độ trễ, cảnh báo và diễn tập dừng trước pilot. |
| Người có thông tin trong dữ liệu | Chưa xác nhận | Dịch vụ có thể tốt hơn / rủi ro riêng tư | Thông tin bị lộ hoặc lưu quá hạn | Xác minh phạm vi dùng dữ liệu và kênh phản hồi trước lấy mẫu. |
| Đơn vị chưa tham gia | Chưa xác nhận | Có thể dùng sau / có thể phải đổi quy trình | Bị áp thay đổi khi chưa chuẩn bị | Thông báo kết quả cuối pilot, đánh giá lại trước mở rộng. |

**Top Champion / thận trọng:** chưa đủ bằng chứng xác nhận hai người mỗi nhóm. Manager có mối lo được TV2 ghi nhận; chưa suy ra là Blocker. Cần tìm một Marketer và một người có quyền bố trí nguồn lực sẵn sàng bảo trợ pilot; hỏi bảo mật/chủ dữ liệu về điều kiện chấp nhận. TV1 xác nhận thái độ và quyền ảnh hưởng trước khi gắn nhãn. Nếu Marketer có quyền dừng, chuyển sang ảnh hưởng cao; nếu IT/bảo mật tham gia hằng ngày, chuyển sang quan tâm cao.

**Mốc:** D1 là ngày nhóm thống nhất bắt đầu. TV3 đóng góp rà dữ liệu, kỹ thuật, bảo mật, được/mất và hành động; TV1 chốt ma trận theo thực tế.
