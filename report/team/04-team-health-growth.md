# Bài 4 · Team Health & Growth Plan · FunnelDoctor

**Người tổng hợp/viết kế hoạch:** Nguyễn Thị Khánh Linh · 2A202603845 (TV3). **Thời hạn:** D1–D30, D1 là ngày nhóm chốt bắt đầu. TV3 đánh giá tốt/Pass cả bốn mục (quy đổi 5/5 theo phản hồi ngày 11/12/2026). Điểm TV2 là bản nháp từ commit `d27c341`; TV1 chưa chấm. Bảng dưới tổng hợp **tạm thời hai phiếu**, chưa phải điểm chung đủ ba thành viên.

| Khía cạnh | TV2 (nháp) / TV3 | TB 2 phiếu | Thấp–cao | Nhận định của TV3 |
| --- | --- | ---: | --- | --- |
| Chất lượng AI | 4 / 5 | 4,5 | 4–5 | Pass về kết quả hiện có: bộ test TV2 ghi nhận Top-3 đúng 100%, câu hỏi tự do 87,9%; cần đo thêm khi dùng thật. |
| Tiến độ | 3 / 5 | 4,0 | 3–5 | TV3 đánh giá tích cực về bản bàn giao; vẫn phải xử lý P90 31 giây so với mục tiêu ≤ 30 giây trước chốt pilot. |
| Tinh thần team | 4 / 5 | 4,5 | 4–5 | TV3 tự đánh giá tốt; duy trì phân việc rõ và cơ hội báo trở ngại, chưa suy ra cảm nhận của TV1. |
| Tốc độ ra sản phẩm | 3 / 5 | 4,0 | 3–5 | TV3 đánh giá bản hiện tại Pass; bước tiếp theo là đo thời gian từ yêu cầu sửa đến bản Marketer dùng được. |

**Điểm lệch lớn nhất:** tiến độ và tốc độ ra sản phẩm cùng lệch **2 điểm**; hai mục còn lại lệch 1 điểm. **Điều TV3 rút ra:** cần phân biệt mức hoàn thành bản bàn giao với mức sẵn sàng chạy thật; cùng một kết quả có thể được chấm khác nhau nếu tiêu chí chưa thống nhất. TV3 đề xuất giữ ba ưu tiên: đo pilot, giảm độ trễ có kiểm soát, giảm tải kiêm nhiệm. Đây là nhận định cá nhân để nhóm trao đổi, chưa ghi là kết luận cuộc họp. Khi có điểm TV1 và xác nhận TV2, tính lại TB = tổng/3, min–max và chênh lệch, rồi ghi quyết định chung.

| Ưu tiên | Kế hoạch 30 ngày | Phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Đo hiệu quả và tải duyệt thật | D1–D7: chốt 2–3 Marketer, baseline, tiêu chí và trần đề xuất/ngày; D8–D21: pilot 2 tuần sau cấp phép; D22–D30: báo cáo Manager. | Đặng Minh Thu; TV1 xin duyệt, TV3 ghi log | Có số đề xuất được Marketer duyệt/tổng đánh giá, lý do sửa/bác bỏ, thời gian phân tích và tải duyệt Manager; báo cáo tuần 1/2, đối chiếu mục tiêu duyệt ≥ 90%. |
| Giảm độ trễ, giữ an toàn dữ liệu | D1–D7: TV3 đo P90 theo từng bước lấy dữ liệu/gọi công cụ/suy luận, rà PII và quyền; D8–D21: tối ưu điểm nghẽn, kiểm thử hồi quy; D22–D30: diễn tập dừng/khôi phục và bàn giao. | Nguyễn Thị Khánh Linh; TV1 là A khi dừng | Có log phiên bản, số mẫu, P90 ≤ 30 giây trên cùng bộ test; 0 ca lộ PII/ghi nguồn trong các ca kiểm tra; checklist và biên bản diễn tập được TV1 rà. Nếu chưa đạt, ghi lỗi và kế hoạch sửa. |
| Làm rõ tải việc và hỗ trợ | D1–D3: chốt RACI, người dự phòng; D7/14/21/28: rà tải 15 phút; D30: đối chiếu cam kết. | Nguyễn Xuân Khánh Linh; TV3 bàn giao kỹ thuật | Bảng việc có chủ, hạn và dự phòng; bốn biên bản rà; trở ngại có người xử lý, có lịch hợp tác chuyên gia Marketing và rà bảo mật trước go-live. |

**Năng lực TV3 cần nâng:** quản trị truy cập và ứng phó sự cố, vai trò kỹ thuật/an toàn, trục **Governance**. Hiện thể hiện được việc xác định RACI, rủi ro PII và quyền chỉ đọc trong báo cáo; chưa có bằng chứng vận hành để xác nhận cấp. Lộ trình hướng tới **L2 – AI Practitioner**: D1 tự rà năng lực, D7 hoàn thiện checklist, D21 chạy bộ ca PII/quyền, D30 diễn tập và bàn giao log. Bằng chứng đạt mục tiêu thực hành: TV1 kiểm tra được quyền, lỗi và thao tác dừng/khôi phục từ hồ sơ TV3; không mặc định đã đạt cấp chỉ vì bản báo cáo Pass.

**Vị trí cần hỗ trợ:** chuyên gia Marketing theo hình thức **hợp tác**, ưu tiên 1 bài 3, để chấm đúng nguyên nhân tụt phễu và tỷ lệ đề xuất được duyệt. TV2 điều phối, TV3 chuẩn bị tình huống/bằng chứng và tiếp nhận phản hồi; bảo mật độc lập vẫn cần rà trước dùng chính thức.

**Bàn giao của TV3:** đã có tự đánh giá, tổng hợp tạm, nhận định chênh lệch, ba ưu tiên, kế hoạch có người/hạn/tiêu chí, năng lực và vị trí hỗ trợ. Phần còn phụ thuộc nhóm: điểm TV1, xác nhận TV2 và kết luận trao đổi chung. Nguồn và giới hạn kết quả kiểm thử xem [TEAM.md](../../TEAM.md); phiếu gốc xem [điểm cá nhân](../working/04-diem-ca-nhan.md).
