# Thông tin nhóm · MuaHai

- **Trưởng nhóm:** Nguyễn Xuân Khánh Linh. Chủ remote: `linkiewinkie`; cần xác nhận đây là tài khoản trưởng nhóm.
- **Dự án:** FunnelDoctor — AI Agent chẩn đoán phễu Facebook Ads → Messenger/Pancake → đơn Odoo → giao nhận COD; Marketer kiểm tra đề xuất và Manager duyệt cuối.
- **Giai đoạn:** thử nghiệm, có kết quả kiểm thử được ghi trong bài TV2; chưa dùng chính thức.
- **Repo:** https://github.com/linkiewinkie/K5-Track1-Day25-MuaHai-Team-Stakeholder-Management — nhánh bàn giao `main`.
- **Phạm vi:** AI chỉ đọc, không tự sửa quảng cáo, giá hoặc nhắn khách. Pilot đề xuất hai tuần với 2–3 Marketer, cần Manager duyệt trước.

## Thành viên và phân công

| STT | Họ tên | MSSV | Vai trò | Phần phụ trách |
| ---: | --- | --- | --- | --- |
| 1 | Nguyễn Xuân Khánh Linh | 2A202603801 | TV1 · Trưởng nhóm | Setup, chốt bài 1, xác nhận trách nhiệm và kiểm tra bản nộp GitHub. |
| 2 | Đặng Minh Thu | 2A202604009 | TV2 · nghiệp vụ/số đo | Chốt bài 2, đề xuất ba vị trí bài 3, tổng hợp điểm bài 4. |
| 3 | Nguyễn Thị Khánh Linh | 2A202603845 | TV3 · kỹ thuật/an toàn theo RACI | Rà RACI, chốt thiết kế bài 3, soạn kế hoạch bài 4, rà dữ liệu/kỹ thuật/bảo mật. |

Đây là phân vai dự án/lab; năng lực thực hành và quyền truy cập cần được trưởng nhóm xác nhận.

## Sản phẩm bàn giao

| File | Nội dung |
| --- | --- |
| [Bài 1](report/team/01-stakeholder.md) | Ma trận và chiến lược đề xuất; TV1 cần xác nhận stakeholder/thái độ. |
| [Bài 2](report/team/02-pitch-raci.md) | Pitch Manager, phản biện, RACI sáu dòng; có rà soát và pitch cá nhân TV3. |
| [Bài 3](report/team/03-ai-team.md) | Team tập trung, Stream-aligned, sơ đồ, vai trò và thứ tự ba vị trí. |
| [Bài 4](report/team/04-team-health-growth.md) | Tự đánh giá TV3, tổng hợp tạm hai phiếu, nhận định chênh lệch và kế hoạch D1–D30 có tiêu chí bàn giao. |

Sản phẩm nộp gồm TEAM và bốn bài theo [SUBMISSION.md](SUBMISSION.md). Các tài liệu hướng dẫn trong repo và phiếu cá nhân trong `report/working/` được giữ để đối chiếu; nội dung TV3 được gộp vào đây hoặc bài tương ứng.

## Căn cứ và giới hạn số liệu

Nguồn dự án và kết quả là [commit d27c341 của phần TV2](https://github.com/linkiewinkie/K5-Track1-Day25-MuaHai-Team-Stakeholder-Management/commit/d27c341), được giữ trong lịch sử nhánh main. Repo chưa có bảng khảo sát, dữ liệu test, log gốc hoặc định nghĩa đầy đủ mẫu đo; các số sau là **kết quả TV2 ghi nhận, chưa được kiểm chứng độc lập**:

- Khảo sát 100 chuyên gia: 6,2 giờ/lần tìm nguyên nhân.
- Bộ test: lỗi xử lý 0%, đúng khâu tụt 100%, đúng nguyên nhân Top-3 100%, câu hỏi tự do 87,9%, không lộ PII 100%, chi phí 0,027 USD/câu (ngưỡng đề xuất ≤ 0,05).
- Trợ lý Manager: giảm 60% thao tác, chọn đúng công cụ 96,3%, chặn 112/112 ca tấn công thử.
- P90 31 giây, chưa đạt mục tiêu ≤ 30 giây. North Star ≥ 90% đề xuất được Marketer duyệt là **mục tiêu pilot**, chưa phải kết quả dùng thật.

TV2/TV3 cần bổ sung mẫu đo, dữ liệu được phép dùng, phiên bản và cách chấm trước khi trình Manager. Không suy từ kiểm thử rằng đã an toàn hoặc hiệu quả trong thực tế.

## Sử dụng AI

| Công cụ | Dùng vào việc gì | Cách kiểm tra / trạng thái |
| --- | --- | --- |
| Codex | Đọc toàn bộ Markdown, soạn phần TV3, gộp phần TV2, dọn cấu trúc và rà liên kết/RACI. | Đối chiếu phân công, TEAM, SUBMISSION, RUBRIC và RULES trước khi dọn; bảo toàn nguồn TV2 trong lịch sử, ghi giả định và không tạo điểm thiếu. Nhóm còn phải xác nhận nội dung thực tế, thẩm quyền, số liệu gốc và kết luận thảo luận. |

## INDIVIDUAL · Đóng góp cá nhân

### NguyenXuanKhanhLinh-2A202603801

- Phân công: điều phối, chốt bài 1, kiểm tra quyền TA, bản nộp và nguồn lực.
- Công việc thực tế, bằng chứng và điều đã học: chờ TV1 bổ sung; không ghi thay việc chưa xác nhận.

### DangMinhThu-2A202604009

- Theo phần TV2 ở commit `d27c341`: viết pitch Manager, phản biện và RACI sáu dòng; đề xuất thứ tự ba vị trí, pitch cá nhân và điểm nháp. Nội dung đã được tích hợp vào bài 2–4; pitch cá nhân được giữ dưới đây.
- Điều đã học theo ghi chép TV2: pitch cần mở bằng đề xuất và nói rõ P90 31 giây chưa đạt mục tiêu 30 giây; RACI tách việc team với quyết định Manager.
- Pitch Marketer (bản TV2, chưa có bằng chứng đã trình): Anh/chị có thể tìm nguyên nhân mất khách nhanh hơn khi thử FunnelDoctor, vì nó ghép dữ liệu Ads, chat, đơn và giao hàng để chỉ ra khâu tụt. Mỗi nhận định có mã bằng chứng để anh/chị kiểm tra, sửa hoặc bác bỏ, và hệ thống chỉ đọc nên không tự đổi quảng cáo hay nhắn khách. Em xin anh/chị thử hai tuần với các phân tích hằng ngày và phản hồi về tỷ lệ đề xuất đáng tin.
- Điểm nháp: chất lượng AI 4, tiến độ 3, tinh thần 4, tốc độ 3; Thu cần xác nhận lại. Đã có tự đánh giá TV3; còn thiếu điểm TV1 để tổng hợp nhóm.

### NguyenThiKhanhLinh-2A202603845

- Bản soạn với AI: rà sáu stakeholder thiên về dữ liệu/kỹ thuật/bảo mật, rà RACI và hai dòng bắt buộc, pitch ba câu cho người giữ dữ liệu, hoàn thiện thiết kế AI team và ba hành động 30 ngày.
- Bằng chứng: [bài 1](report/team/01-stakeholder.md), [bài 2](report/team/02-pitch-raci.md), [bài 3](report/team/03-ai-team.md), [bài 4](report/team/04-team-health-growth.md). Đây là bằng chứng bản soạn, chưa chứng minh đã tham gia thảo luận hoặc triển khai.
- Nội dung học tập trong bản báo cáo đã được người dùng đánh giá Pass: phân biệt cấu trúc tập trung với loại Stream-aligned; giữ trách nhiệm dừng trong team; gắn ưu tiên nhân sự với việc đo pilot và kiểm soát dữ liệu.
- Tự đánh giá TV3: chất lượng AI 5/5, tiến độ 5/5, tinh thần 5/5, tốc độ ra sản phẩm 5/5; quy đổi từ phản hồi người dùng “đều tốt, cho Pass” ngày 11/12/2026. Đã cập nhật phiếu cá nhân và bài 4.
- Đã bổ sung phần TV3 bài 4: trung bình và khoảng điểm tạm của hai phiếu; chỉ ra tiến độ/tốc độ lệch lớn nhất; viết nhận định cá nhân, ba ưu tiên, các mốc D1–D30 và tiêu chí kỹ thuật bàn giao.
- Năng lực phát triển: Governance cho vai trò kỹ thuật/an toàn, hướng tới L2 qua checklist quyền, kiểm thử PII và diễn tập dừng/khôi phục; đề xuất hợp tác chuyên gia Marketing để chấm pilot.
- Phần tổng hợp đủ nhóm còn phụ thuộc phiếu TV1, xác nhận điểm TV2 và kết luận trao đổi. Phần tự đánh giá, phân tích và kế hoạch do TV3 phụ trách đã có nội dung; việc triển khai 30 ngày là kế hoạch tương lai.

## Trước khi nộp LMS

- [ ] TV1 xác nhận bài 1, mỗi thành viên xác nhận đóng góp và điều đã học.
- [ ] Đủ ba phiếu điểm, trung bình, khoảng thấp–cao và kết luận thảo luận trong bài 4.
- [ ] Manager/người giữ dữ liệu xác nhận quyền, phạm vi pilot và RACI; bổ sung nguồn số liệu gốc.
- [ ] Kiểm tra hiển thị bài 1/3/4 một trang và pitch chính không quá nửa trang.
- [ ] Trưởng nhóm kiểm tra TA mở được repo/commit; mỗi người tự nộp cùng link trên Lab Submission Day 25 trước 23:59 ngày làm lab (UTC+7), trừ khi có gia hạn.
