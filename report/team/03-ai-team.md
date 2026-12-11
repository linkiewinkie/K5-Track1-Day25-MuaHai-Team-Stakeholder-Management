# Bài 3 · Thiết kế AI team FunnelDoctor

**Giai đoạn:** thử nghiệm, có kết quả kiểm thử được TV2 ghi nhận, chưa dùng chính thức. **Kiến trúc tập trung:** ba thành viên cùng sở hữu một sản phẩm, cần thống nhất dữ liệu Ads → Pancake → Odoo → COD, đánh giá và xử lý sự cố. Lợi ích là ít bàn giao, chung tiêu chí; rủi ro là TV3 kiêm nhiệm quá tải nên cần người dự phòng và giới hạn pilot 2–3 Marketer. Sau 6 tháng chỉ cân nhắc kết hợp khi có nhiều nhóm sản phẩm và nền tảng dùng chung.

**Team Topologies: Stream-aligned.** Team sở hữu dòng giá trị từ dữ liệu chỉ đọc đến chẩn đoán có bằng chứng và đề xuất được Marketer/Manager kiểm tra, gồm tích hợp, đánh giá, triển khai, giám sát và dừng/khôi phục. Mục tiêu pilot đề xuất: tỷ lệ đề xuất được Marketer duyệt ≥ 90%, P90 ≤ 30 giây, không lộ PII; Manager quyết định dùng chính thức. AI không tự sửa quảng cáo, giá hoặc nhắn khách.

```mermaid
flowchart LR
    TV1["TV1 · PM/điều phối"] --> FD["FunnelDoctor · team tập trung"]
    TV2["TV2 · nghiệp vụ/số đo"] --> FD
    TV3["TV3 · kỹ thuật/an toàn"] --> FD
    M["Marketer · cần hợp tác pilot"] <--> FD
    DATA["Thiếu · kỹ sư dữ liệu/tích hợp"] -.-> FD
    SEC["Thiếu · rà bảo mật độc lập"] -.-> FD
    FD --> MAN["Manager · duyệt đề xuất và go-live"]
```

| Vai trò | Hiện tại theo phân vai RACI | Sau 6 tháng: nhu cầu / khoảng trống | Trách nhiệm |
| --- | --- | --- | --- |
| PM/điều phối · TV1 | Có người được phân công | Cần duy trì và có dự phòng | Phạm vi, nguồn lực, A khi dừng, hồ sơ xin quyết định. |
| Nghiệp vụ/số đo · TV2 | Có người được phân công | Cần duy trì, bổ sung đối tác marketing | Baseline, đo pilot, phản hồi và pitch Manager. |
| Kỹ thuật/an toàn · TV3 | Có người được phân công; chưa xác nhận năng lực thực hành | Cần duy trì, bớt kiêm nhiệm tích hợp | Kiểm thử, P90, PII, quyền chỉ đọc và thao tác dừng. |
| Chuyên gia Marketing | Chưa có người chấm pilot được xác nhận | Cần đối tác cố định; còn thiếu | Chấm đề xuất và xác nhận nguyên nhân tụt phễu. |
| Kỹ sư dữ liệu/tích hợp | TV3 kiêm nhiệm theo đề xuất; thiếu chuyên trách | Cần người nội bộ; chưa tuyển | Chuẩn hóa nguồn, độ trễ và độ tin cậy pipeline. |
| Bảo mật/quản trị AI | TV3 kiểm tra nội bộ; thiếu rà độc lập | Cần đối tác định kỳ; chưa ký hợp tác | Rà PII, quyền công cụ, log và điều kiện mở rộng. |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Chuyên gia Marketing / chủ sản phẩm phía người dùng (Marketer có kinh nghiệm chạy ads và chốt đơn) | **Hợp tác**: mượn 2–3 Marketer của đơn vị chạy thử, có lịch làm việc cố định mỗi tuần | Cần ngay trong 30 ngày tới. Chỉ số North Star (tỷ lệ đề xuất được duyệt) và bộ kiểm thử đều do người có chuyên môn marketing chấm. Nhóm chưa có ai làm việc này và không có họ thì không đo được pilot. Không cần tuyển, chỉ cần hợp tác nên làm được ngay. |
| 2 | Kỹ sư dữ liệu / tích hợp (Facebook Ads, Pancake, Odoo, COD) | **Tự tuyển** (hoặc nhận thêm một thành viên nội bộ) | Cần khi mở rộng sang thêm nền tảng (hướng phát triển) và khi muốn giảm P90 từ 31 giây xuống ≤ 30 giây. Đây là năng lực lõi lâu dài, nên giữ trong team thay vì thuê ngoài. Xếp sau số 1 vì chưa có người đo thì chưa biết nên tối ưu chỗ nào. |
| 3 | Chuyên viên bảo mật và quản trị AI (che PII, chỉ đọc, kiểm toán) | **Thuê ngoài** rà soát định kỳ (mỗi quý) | Hiện đã có kết quả tốt (không lộ PII 100%, chặn 112/112 ca tấn công thử) và TV3 đang kiểm tra, nên chưa cần người toàn thời gian. Cần một bên độc lập xem lại trước khi dùng chính thức và khi có thêm khách hàng hoặc nguồn dữ liệu. Chi phí cần lấy báo giá; kết quả kiểm thử chưa thay thế rà soát độc lập trước go-live. |

**Thực hiện:** TV1 xác nhận năng lực và nguồn lực; TV3 bàn giao checklist, log và quy trình dừng cho người dự phòng. Thứ tự là kế hoạch, không phải các vị trí đã được tuyển.
