# Bài 3 · Thiết kế AI team

**Cấu trúc tập trung.** Một nhóm ba người phụ trách đợt thử hai tuần với một lớp. Nhóm dùng chung bộ nhãn, cách đo và quy trình dừng để phối hợp khi có lỗi. Nhóm AI làm việc ngoài bàn hỗ trợ nên dễ bỏ sót vướng mắc khi duyệt phiếu. TV2 rà ca phải sửa gợi ý hằng tuần với điều phối viên hỗ trợ.

**Team Topologies.** MuaHai là **stream-aligned team**, phụ trách luồng gợi ý tuyến học vụ, lịch học hoặc tài khoản từ lúc tiếp nhận phiếu đến khi nhân viên xác nhận tuyến. Nhóm sở hữu tính năng gợi ý, bộ đánh giá và cơ chế tắt. Nhân viên bàn hỗ trợ sàng lọc, xác nhận và chuyển từng phiếu. [RACI ở bài 2](02-pitch-raci.md#raci--6-công-việc-và-quyết-định)

## Sơ đồ và khoảng trống vai trò

```mermaid
flowchart LR
    Lead["TV1 · Điều phối dự án"] --> Biz["TV2 · Nghiệp vụ và đánh giá"]
    Lead --> Eng["TV3 · Kỹ thuật và vận hành"]
    Desk["Bàn hỗ trợ · Duyệt và chuyển phiếu"] -->|Ca phải sửa| Biz
    Biz -->|Nhãn và ca lỗi| Eng
    Eng -->|Gợi ý tuyến| Desk
    Liaison["Đầu mối triển khai · Cần trước đợt thử"] -.-> Desk
```

TV1 điều phối phạm vi và xử lý sự cố, TV2 phụ trách nhãn và phép đo, TV3 tích hợp và thao tác tắt gợi ý. Bảng dưới đây nêu khoảng trống trước thử nghiệm và hai vai trò cần thêm trong sáu tháng nếu mở rộng.

| Ưu tiên | Vị trí và thời điểm | Cách bổ sung | Lý do xếp thứ tự |
| ---: | --- | --- | --- |
| 1 | Đầu mối triển khai tại bàn hỗ trợ · trước thử nghiệm | Hợp tác với điều phối viên hỗ trợ | Cần chốt nhãn, bố trí ca và nhận phản hồi ngay trong đợt thử. |
| 2 | Kỹ sư nền tảng · khi chuẩn bị mở rộng | Thuê ngoài theo đợt, bàn giao cho TV3 | Cần tách môi trường, chuẩn hóa quyền và diễn tập khôi phục trước khi nhiều lớp cùng dùng. |
| 3 | QA đánh giá AI · trước khi thêm lớp hoặc tuyến mới | Tự tuyển | Cần kiểm thử độc lập khi phạm vi tăng. Trong đợt thử một lớp, TV2 đối chiếu nhãn với điều phối viên. |
