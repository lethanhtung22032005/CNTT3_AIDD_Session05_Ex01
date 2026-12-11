# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Sửa màn "Lịch của tôi" (src/MyBookings.jsx, src/styles.css) theo đúng 5 quyết định trong docs/design-decisions.md: thẻ thay bảng; ngày "Thứ Hai, 14/12", giờ "09:00–10:00"; nút màu #b3121b bo 8px; hủy bằng nút "Chắc chắn hủy" trên thẻ, không dùng confirm(); hết lịch thì hiện lời nhắn + nút "Đặt phòng". Không đổi màn khác. | Viết lại MyBookings.jsx, sửa .btn-cancel, build sạch. | Chạy web, bấm Hủy → Chắc chắn hủy / Giữ lại, hủy hết lịch để xem màn trống, bấm "Đặt phòng". |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Bản đầu của màn mới đúng "chạy được" nhưng bỏ qua cả 5 quyết định (bảng, ngày thô, nút xanh bo 2px, hủy không xác nhận, màn trống không có nút).
- Phát hiện bằng cách nào: Đối chiếu từng dòng docs/design-decisions.md với màn thật.
- Đã xử lý và kiểm lại ra sao: Giao sửa có nêu tài liệu; build sạch; bấm thử từng quyết định, kể cả khi hết lịch (ảnh trong evidence/: 04-sau-*, 05-sau-*; bấm "Đặt phòng" ở màn trống chuyển sang form đặt phòng).
