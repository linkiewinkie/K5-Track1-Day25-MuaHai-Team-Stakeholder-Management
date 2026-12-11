# Ví dụ xuyên suốt · Agent tóm tắt báo cáo ngày

Ví dụ phát triển từ tình huống trong slide. Vai trò, thái độ, điểm và mốc bên dưới là **giả định để minh họa cách làm**. Khi nộp, dùng dự án và dữ liệu của nhóm.

**Bối cảnh.** Agent tạo bản nháp báo cáo ngày cho trợ lý tổng hợp. Trợ lý kiểm tra từng ý đối chiếu với tài liệu gốc. Nhóm cần xin thử nghiệm có kiểm soát trước khi đề xuất dùng chính thức.

## Bài 1 · Từ bản đồ đến hành động

| Ảnh hưởng | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| Cao | Thủ trưởng (ủng hộ), bảo mật (thận trọng), IT (thận trọng) | Trưởng phòng hành chính (ủng hộ), trợ lý (thận trọng) |
| Thấp | Đơn vị chưa tham gia thử (trung lập) | Cán bộ gửi báo cáo (trung lập) |

Trong ví dụ, thủ trưởng có quyền duyệt nhưng chỉ theo dõi kết quả nên thuộc nhóm giữ hài lòng. Chức vụ cao nhất không có nghĩa là thuộc nhóm quản lý chặt. Trợ lý dùng sản phẩm hằng ngày, chịu trách nhiệm về báo cáo trình và tác động trực tiếp đến việc dùng hay dừng thử nghiệm. Trưởng phòng hành chính có quyền bố trí người hỗ trợ và có khối lượng việc bị ảnh hưởng. Bảo mật và IT có quyền chặn triển khai nhưng ít dùng sản phẩm hằng ngày.

| Người ưu tiên | Được / mất | Mối lo | Hành động và mốc |
| --- | --- | --- | --- |
| Thủ trưởng · Champion 1 | Nắm tình hình sớm hơn / có thể nhận báo cáo sai | Thiếu ý quan trọng | Trình phạm vi thử và điều kiện dừng trước khi xin duyệt |
| Trưởng phòng hành chính · Champion 2 | Giảm việc tổng hợp / phải bố trí người rà soát | Phát sinh công việc trong pilot | Thống nhất người rà soát và lịch thử trước tuần đầu |
| Bảo mật · Thận trọng 1 | Kiểm soát luồng dữ liệu rõ hơn / chịu thêm trách nhiệm khi mở quyền | Tài liệu nội bộ bị lộ | Gửi sơ đồ truy cập và hồ sơ triển khai trước khi kết nối |
| Trợ lý · Thận trọng 2 | Giảm thời gian soạn / có thể phải sửa bản nháp | Agent bỏ sót việc cần trình | Cùng lập bộ kiểm thử từ các mục bắt buộc trong tuần đầu |

Với ba người còn lại, ghi ngắn được/mất cạnh tên khi trình bày. Ví dụ IT có quy trình triển khai rõ hơn nhưng thêm việc vận hành, cán bộ gửi báo cáo tiết kiệm thời gian giải thích nhưng lo bản tóm tắt sai ý, đơn vị chưa tham gia có cơ hội dùng sau nhưng có thể phải đổi quy trình.

## Bài 2 · Xin thử nghiệm và ghi RACI

**Stakeholder chính:** thủ trưởng. **Mối lo:** giao cho agent soạn có thể làm sót thông tin cần chỉ đạo.

> Đề xuất cho agent soạn nháp báo cáo ngày trong hai tháng, với trợ lý duyệt từng bản trước khi trình. Mỗi ý có liên kết về báo cáo gốc để trợ lý kiểm tra. Trong pilot, nhóm sẽ đo thời gian tổng hợp và số bản phải sửa trên báo cáo thật rồi so với cách làm hiện tại. Xin thủ trưởng duyệt phạm vi và chỉ định người duyệt bản nháp trước khi bắt đầu.

**Phản biện:** Nếu agent bỏ sót việc quan trọng thì sao? **Trả lời:** trợ lý định nghĩa danh mục nội dung bắt buộc và chấm bộ kiểm thử trước pilot. Nếu phát hiện bỏ sót nghiêm trọng, team tạm dừng agent để rà soát.

| Việc hoặc quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt phạm vi thử nghiệm và tiêu chí đánh giá trong team | PM | Trưởng dự án | Trợ lý | Trưởng phòng hành chính |
| Xây bộ kiểm thử và ghi bằng chứng | Kỹ sư AI | PM | Trợ lý | Trưởng dự án |
| Theo dõi chỉ số và tổng hợp kết quả | PM | Trưởng dự án | Trợ lý | Thủ trưởng |
| Tạm dừng hệ thống khi có lỗi nghiêm trọng | Kỹ sư AI | Trưởng dự án | PM | Trợ lý |
| Xin quyết định dùng chính thức | PM | Thủ trưởng | Trợ lý, bảo mật | Kỹ sư AI |

Ở dòng cuối, PM chuẩn bị hồ sơ, còn thủ trưởng chịu trách nhiệm cho quyết định thuộc thẩm quyền của mình. Nhóm cần xác nhận phân công đó với stakeholder.

## Bài 3 · Chọn team cho giai đoạn pilot

**Kiến trúc tập trung:** một đội AI chung phục vụ pilot vì team nhỏ và cần thống nhất cách đánh giá. **Loại team:** Stream-aligned, sở hữu quy trình từ bản nháp đến lúc trợ lý có thể trình an toàn.

```mermaid
flowchart LR
    PM["PM · có"] --> Review["Quy trình duyệt của trợ lý"]
    AI["Kỹ sư AI · có"] --> Draft["Agent soạn nháp"]
    Draft --> Review
    FDE["Kỹ sư triển khai · thiếu"] --> Review
    Infra["Hạ tầng nội bộ · cần trong 6 tháng"] --> Draft
```

| Ưu tiên | Vị trí và thời điểm | Cách bổ sung | Lý do |
| --- | --- | --- | --- |
| 1 | Kỹ sư triển khai tại đơn vị · hiện tại | Tự tuyển | Quan sát công việc thực tế và đưa phản hồi vào pilot |
| 2 | Kỹ sư hạ tầng nội bộ · trong sáu tháng | Thuê ngoài | Thiết lập triển khai và bàn giao vận hành |
| 3 | Cố vấn nghiệp vụ tổng hợp · trong sáu tháng | Hợp tác bán thời gian | Xác nhận trường hợp ngoại lệ khi mở rộng |

## Bài 4 · Từ điểm lệch đến việc làm

Các điểm sau là ví dụ minh họa từ bốn người.

| Khía cạnh | Điểm từng người | Trung bình | Thấp–cao | Ghi chú |
| --- | --- | ---: | --- | --- |
| Chất lượng AI | 3, 4, 3, 4 | 3,5 | 3–4 | Chưa đo trên báo cáo thật |
| Tiến độ | 2, 3, 3, 4 | 3,0 | 2–4 | Còn chờ thẩm định |
| Tinh thần team | 1, 2, 3, 4 | 2,5 | 1–4 | Thành viên đánh giá khác nhau về việc nêu vấn đề |
| Tốc độ ra sản phẩm | 2, 3, 3, 4 | 3,0 | 2–4 | Đưa bản sửa vào môi trường thử còn chậm |

Bàn tinh thần team trước vì chênh lệch 3 điểm, lớn nhất trong bảng. Hỏi tình huống cụ thể khiến thành viên ngại báo vấn đề.

| Điều cần cải thiện | Việc trong 30 ngày | Phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Nêu vấn đề sớm | Mỗi tuần dành 15 phút rà trở ngại và chốt người xử lý | Trưởng dự án | Trở ngại đã nêu có người và mốc xử lý |
| Có bằng chứng từ người dùng | Tập đo tỷ lệ bản nháp được trợ lý trình mà không sửa trên các bản được phép dùng | PM | Có định nghĩa chỉ số, dữ liệu đo và báo cáo tuần |
| Đưa phản hồi vào quyết định sửa | Bố trí người triển khai hỗ trợ trợ lý trong pilot | Trưởng dự án | Có người phụ trách và lịch quan sát, phản hồi |

**Năng lực cần nâng:** PM trên trục Business, hướng tới L2 qua việc thiết kế và áp dụng phép đo tỷ lệ dùng thật. **Vị trí cần hỗ trợ:** kỹ sư triển khai làm việc cùng trợ lý.

Dùng [hướng dẫn thực hành](huong-dan-thuc-hanh.md) để chuyển ví dụ thành bài của nhóm.
