# Đối chiếu "Lịch của tôi" với docs/design-decisions.md

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng (`<table>`) | Thẻ | evidence/01-02-03-truoc-danh-sach.png → 01-02-03-sau-danh-sach.png |
| 2 | Ngày / giờ | `2026-12-14`, `09:00 - 10:00` | `Thứ Hai, 14/12`, `09:00–10:00` | evidence/01-02-03-truoc-danh-sach.png → 01-02-03-sau-danh-sach.png |
| 3 | Màu & bo góc nút | Nút Hủy xanh #1d4ed8, bo 2px | Đỏ #b3121b, bo 8px | evidence/01-02-03-truoc-danh-sach.png → 01-02-03-sau-danh-sach.png |
| 4 | Hủy lịch | Bấm "Hủy" là mất ngay, không xác nhận | Nút "Chắc chắn hủy" ngay trên thẻ (không dùng confirm()) | evidence/04-truoc-huy-la-mat-ngay.png → 04-sau-xac-nhan-tren-the.png, 04b-sau-giu-lai.png |
| 5 | Không còn lịch | Chỉ có chữ "Không có dữ liệu." | Lời nhắn + nút "Đặt phòng" | evidence/05-truoc-het-lich.png → 05-sau-het-lich.png, 05b-sau-bam-dat-phong.png |

Tài liệu phải theo: `ex01/app/docs/design-decisions.md`.
