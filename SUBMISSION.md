# Hướng dẫn nộp bài nhóm

Trưởng nhóm **fork repo đề bài một lần** về tài khoản GitHub của mình. Cả nhóm hoàn thiện bài trong fork đó và ghi phân công, đóng góp, điều đã học của từng thành viên trong [TEAM.md](TEAM.md).

## Tên repo đề bài và repo bài nộp

| Repo | Mẫu tên |
| --- | --- |
| Repo đề bài | `K5-<Level/Lop>-Track1-Day25-Team-Stakeholder-Management` |
| Fork của trưởng nhóm | `K5-<Level/Lop>-Track1-DAY25-<TenNhom>-Team-Stakeholder-Management` |

Thay `<Level/Lop>` bằng mã level hoặc lớp ghi trong đề. Thay `<TenNhom>` bằng tên nhóm viết liền, không dấu. Dùng dấu gạch ngang để ngăn cách các phần. Tên nhóm và mã lớp dưới đây chỉ minh họa cách đặt tên.

```text
https://github.com/tai-khoan-truong-nhom/K5-L3-Track1-DAY25-Nhom01-Team-Stakeholder-Management
```

Mẫu trên dùng Track1 và Day 25 theo khung lab hiện tại. Nếu đề xác nhận số track hoặc số ngày khác, dùng đúng giá trị ghi trong đề. Lab chung bỏ phần `Track<N>`.

## Sản phẩm cần có

| File | Nội dung và giới hạn |
| --- | --- |
| [TEAM.md](TEAM.md) | Họ tên, MSSV, vai trò, phân công và phần đóng góp của từng người |
| [Bài 1](report/team/01-stakeholder.md) | 1 ảnh hoặc 1 trang gồm ma trận stakeholder và bảng chiến lược |
| [Bài 2](report/team/02-pitch-raci.md) | Mối lo, pitch chính tối đa nửa trang, phản biện và bảng RACI 5–6 dòng |
| [Bài 3](report/team/03-ai-team.md) | 1 trang hoặc 1 slide gồm sơ đồ AI team và thứ tự bổ sung ba vị trí |
| [Bài 4](report/team/04-team-health-growth.md) | 1 trang Team Health & Growth Plan cho 30 ngày |

## Cấu trúc bài nộp

Mọi sản phẩm phải nằm trong repo. Nếu làm bài bằng ảnh hoặc slide, đặt file trong `report/team/`, đặt tên theo số bài (ví dụ `01-stakeholder.png`, `03-ai-team.pdf`) và chèn link vào file `.md` của bài đó.

```text
.
├── TEAM.md
└── report/
    └── team/
        ├── 01-stakeholder.md
        ├── 02-pitch-raci.md
        ├── 03-ai-team.md
        ├── 04-team-health-growth.md
        └── (ảnh hoặc slide đi kèm, nếu có)
```

## Nộp trên GitHub và LMS

1. Trưởng nhóm kiểm tra đủ file, đẩy commit cuối lên fork, kiểm tra quyền truy cập của TA và gửi link repo chung cho các thành viên.
2. **Mỗi cá nhân** tự dán **cùng link fork của trưởng nhóm** vào **Lab Submission của Day 25** trên LMS trước hạn.
3. Hạn mặc định là **23:59 ngày làm lab, giờ Việt Nam (UTC+7)**. Key coach có thể gia hạn tối đa 48 giờ. Bài nộp muộn bị trừ điểm theo quy định của lớp.
4. TA chấm commit cuối đã đẩy lên GitHub trước hạn. Không cần trình bày.

## Checklist

- [ ] Trưởng nhóm đã fork repo và đặt tên theo mã lớp, số track, số ngày và tên nhóm.
- [ ] `TEAM.md` có đủ họ tên, MSSV, vai trò, phân công và đóng góp của từng người.
- [ ] Repo có đủ bốn bài, đúng định dạng và giới hạn.
- [ ] Ảnh hoặc slide (nếu có) đã nằm trong `report/team/` và có link từ file bài tương ứng.
- [ ] Không có `.env`, API key hoặc dữ liệu nhạy cảm trong repo.
- [ ] TA mở được link và commit cuối đã được đẩy trước hạn.
- [ ] Mỗi cá nhân đã tự nộp link fork của trưởng nhóm trên LMS.
