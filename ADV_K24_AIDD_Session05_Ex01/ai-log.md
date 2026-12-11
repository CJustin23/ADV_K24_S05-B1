# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hãy đọc `docs/design-decisions.md` và đối chiếu màn "Lịch của tôi" trong `ex01/app` (`src/MyBookings.jsx`, `src/styles.css`) với đủ 5 quyết định thiết kế, sau đó sửa đúng các chỗ lệch, không đụng các màn khác. | Agent cập nhật `src/MyBookings.jsx` (chuyển bảng sang thẻ `.booking-list` / `.booking-card`, định dạng ngày `"Thứ Hai, 14/12"` và giờ `"09:00–10:00"`, xác nhận hủy ngay trên thẻ với nút `"Chắc chắn hủy"` / `"Giữ lại"`, thêm trạng thái trống với lời nhắn `"Bạn chưa có lịch đặt phòng nào."` và nút `"Đặt phòng"`) và xóa `.booking-table` / `.btn-cancel` ở `src/styles.css`. | Chạy `npm run build` (build sạch 0 lỗi), chạy server + Vite tại `http://localhost:5190`, mở "Lịch của tôi" bấm thử từng quyết định: giữ lại lịch, xác nhận hủy từng lịch đến khi hết lịch, bấm nút `"Đặt phòng"` ở trạng thái trống và chụp ảnh trước/sau vào `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì (ở bản dựng ban đầu của agent trước trong `ex01/app`)**:
  1. Dựng danh sách bằng `<table>` (`.booking-table`) thay vì thẻ (`.booking-list` / `.booking-card`).
  2. Hiển thị ngày dạng ISO (`2026-12-14`) và giờ dùng dấu gạch nối có khoảng trắng (`09:00 - 10:00`) thay vì `"Thứ Hai, 14/12"` và `"09:00–10:00"`.
  3. Nút hủy dùng `.btn-cancel` màu xanh dương `#1d4ed8` và bo góc `2px`, lệch khỏi màu chính `#b3121b` và `border-radius: 8px`.
  4. Bấm nút `Hủy` gửi thẳng `PATCH /api/bookings/:id/cancel` xóa ngay lịch, không có bước xác nhận trên thẻ bằng nút `"Chắc chắn hủy"`.
  5. Khi không còn lịch nào chỉ hiện `<p>Không có dữ liệu.</p>`, thiếu nút `"Đặt phòng"`.
- **Phát hiện bằng cách nào**: Chạy `ex01/app`, mở trình duyệt tại `http://localhost:5190`, vào tab `"Lịch của tôi"`, chụp ảnh màn hình ban đầu (`evidence/01-before-my-bookings.png`) và đối chiếu trực tiếp từng dòng với `docs/design-decisions.md` cùng mã nguồn `src/MyBookings.jsx` và `src/styles.css`.
- **Đã xử lý và kiểm lại ra sao**: Giao lại đúng tài liệu `docs/design-decisions.md` để agent sửa `src/MyBookings.jsx` và `src/styles.css`, kiểm tra `npm run build` thành công, sau đó bấm thử trực tiếp trên trình duyệt đủ 5 quyết định (xem thẻ, bấm `Hủy lịch` -> bấm `Giữ lại` để kiểm tra không mất lịch -> bấm `Hủy lịch` rồi `Chắc chắn hủy` hết cả 2 lịch -> xác nhận màn trống hiện lời nhắn và nút `"Đặt phòng"` -> bấm `"Đặt phòng"` mở form đặt phòng). Kết quả sau sửa khớp đủ 5/5 quyết định, không phát hiện lệch hoặc thiếu mới.
