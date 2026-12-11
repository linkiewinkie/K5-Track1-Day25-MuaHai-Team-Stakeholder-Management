# Bài 2 · Pitch kết luận trước và RACI

**Stakeholder chính** là trưởng bộ phận hỗ trợ học viên. Người này chịu trách nhiệm về thời gian giải quyết phiếu và lo phiếu gấp đến sai nơi, chậm xử lý. [Chiến lược làm việc ở bài 1](01-stakeholder.md)

## Pitch của nhóm

> Đề nghị duyệt thử nghiệm hai tuần với một lớp cho ba tuyến học vụ, lịch học và tài khoản. Để giảm thời gian phân loại, AI gợi ý tuyến còn nhân viên bàn hỗ trợ xác nhận hoặc sửa trước khi chuyển phiếu. Phiếu gấp, nhạy cảm và ngoài phạm vi đi theo luồng thủ công.
>
> Nhóm sẽ dùng 60 phiếu đã khử định danh có nhãn chuẩn do điều phối viên hỗ trợ xác nhận. Hai nhân viên phân loại độc lập cùng bộ phiếu, một người có gợi ý và một người dùng luồng hiện tại, rồi đổi điều kiện sau 30 phiếu. Mục tiêu đề xuất là AI gợi ý đúng ít nhất 54/60 phiếu và thời gian trung vị từ mở phiếu đến chọn tuyến giảm ít nhất 20% so với luồng hiện tại.
>
> Xin trưởng bộ phận duyệt phạm vi và bố trí điều phối viên cùng hai nhân viên trước ngày bắt đầu. Sau đợt thử, nhóm sẽ trình kết quả và sự cố để xin quyết định dùng chính thức.

**Phản biện.** Nếu AI đưa phiếu gấp, phiếu có dữ liệu nhạy cảm hoặc phiếu ngoài ba nhóm vào sai luồng thì sao?

**Trả lời.** Nhân viên bàn hỗ trợ sàng lọc trước khi dùng AI và chuyển thủ công cả ba loại phiếu. Nhóm kiểm tra thao tác bằng 10 ca ngoại lệ mô phỏng trước ngày thử. Nếu nghi lộ dữ liệu hoặc có một phiếu gấp bị chuyển nhầm do gợi ý, TV3 tắt tính năng ngay và báo TV1. Nhân viên quay về luồng thủ công, còn TV1 thông báo và điều phối xử lý theo RACI.

**Điều kiện mở thử.** TV1 xác nhận phạm vi và người trực với trưởng bộ phận, quyền dùng dữ liệu với phụ trách bảo mật trước khi trích phiếu, và đầu mối triển khai với điều phối viên. TV3 kiểm tra quyền tắt với IT vận hành. Nhóm chỉ mở thử khi đủ các xác nhận, diễn tập tắt thành công và cả 10/10 ca mô phỏng đi đúng luồng thủ công.

**Cách ghi bằng chứng.** TV3 chuẩn bị 60 phiếu đủ phạm vi sau khi quyền dùng dữ liệu được duyệt. TV2 ghi nguồn bộ phiếu, nhãn chuẩn, gợi ý AI trước khi sửa và thời gian chọn tuyến ở hai điều kiện. TV2 đối chiếu gợi ý với nhãn chuẩn và báo cáo số gợi ý đúng trên 60 phiếu cùng mức giảm thời gian trung vị. Cỡ mẫu và các ngưỡng là kế hoạch đo.

## RACI · 6 công việc và quyết định

TV1 điều phối dự án, TV2 phụ trách nghiệp vụ và đánh giá, TV3 phụ trách kỹ thuật và vận hành. R thực hiện, A chịu trách nhiệm cuối, C được hỏi trước, I được thông báo sau. [Thành viên và vai trò](../../TEAM.md#thành-viên)

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Soạn phạm vi, tiêu chí và điều kiện dừng thử nghiệm | TV2 | TV1 | Điều phối viên hỗ trợ, phụ trách bảo mật | TV3 |
| Chuẩn bị bộ phiếu kiểm thử và kiểm tra nhãn | TV3 | TV2 | Điều phối viên hỗ trợ, phụ trách bảo mật | TV1 |
| Cấu hình môi trường thử, luồng thủ công và nút tắt | TV3 | TV1 | IT vận hành, nhân viên bàn hỗ trợ | TV2, điều phối viên hỗ trợ |
| Đo độ đúng, thời gian và tổng hợp kết quả thử | TV2 | TV1 | Điều phối viên hỗ trợ, nhân viên bàn hỗ trợ | Trưởng bộ phận hỗ trợ học viên, TV3 |
| **Tạm dừng hệ thống** khi chạm điều kiện dừng | TV3 | TV1 | Phụ trách bảo mật, điều phối viên hỗ trợ | Trưởng bộ phận hỗ trợ học viên, nhân viên bàn hỗ trợ, IT vận hành |
| **Xin quyết định dùng chính thức** sau thử nghiệm | TV2 (chuẩn bị hồ sơ), TV1 (trình) | TV1 | Điều phối viên hỗ trợ, phụ trách bảo mật, IT vận hành | TV3, nhân viên bàn hỗ trợ |

TV1 chịu trách nhiệm cuối về việc trình hồ sơ xin quyết định. Trước khi trình, TV1 xác nhận với trưởng bộ phận hỗ trợ học viên ai có thẩm quyền phê duyệt và gửi hồ sơ cho người đó quyết định.

Với dòng tạm dừng, TV1 tham vấn C khi chốt điều kiện dừng để TV3 có thể tắt ngay lúc xảy ra sự cố. [Sơ đồ vai trò ở bài 3](03-ai-team.md) · [Pitch cá nhân](../working/02-pitch-ca-nhan.md)
