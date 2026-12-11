# ADV_K24 — Session 05 Bài 01: Màn mới không theo quyết định thiết kế

## Cấu trúc thư mục nộp bài

- `ADV_K24_AIDD_Session05_Ex01/app/` — Mã nguồn dự án `ex01/app` đã sửa theo `docs/design-decisions.md`
- `ADV_K24_AIDD_Session05_Ex01/ai-log.md` — Nhật ký giao việc và kiểm tra theo mẫu
- `ADV_K24_AIDD_Session05_Ex01/evidence/` — Ảnh chụp màn hình trước và sau khi sửa

## Bảng đối chiếu 5 quyết định thiết kế (`docs/design-decisions.md`)

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là (theo `docs/design-decisions.md`) | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng (`<table class="booking-table">`) | Thẻ (`.booking-list` / `.booking-card`) | [Trước sửa](ADV_K24_AIDD_Session05_Ex01/evidence/01-before-my-bookings.png) / [Sau sửa](ADV_K24_AIDD_Session05_Ex01/evidence/02-after-my-bookings-cards.png) |
| 2 | Định dạng ngày và giờ | Ngày `2026-12-14`, giờ `09:00 - 10:00` | Ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"` | [Trước sửa](ADV_K24_AIDD_Session05_Ex01/evidence/01-before-my-bookings.png) / [Sau sửa](ADV_K24_AIDD_Session05_Ex01/evidence/02-after-my-bookings-cards.png) |
| 3 | Màu chính và bo góc nút | Nút hủy màu xanh `#1d4ed8`, bo góc `2px` | Màu chính `#b3121b`, mọi nút bo góc `8px` | [Trước sửa](ADV_K24_AIDD_Session05_Ex01/evidence/01-before-my-bookings.png) / [Sau sửa](ADV_K24_AIDD_Session05_Ex01/evidence/03-after-inline-confirm.png) |
| 4 | Xác nhận hủy lịch | Bấm `Hủy` gọi API hủy ngay, không có xác nhận | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm `"Giữ lại"`), không dùng `confirm()` | [Trước sửa](ADV_K24_AIDD_Session05_Ex01/evidence/01-before-my-bookings.png) / [Sau sửa](ADV_K24_AIDD_Session05_Ex01/evidence/03-after-inline-confirm.png) |
| 5 | Trạng thái khi không có lịch nào | Chỉ hiện `"Không có dữ liệu."`, không có nút `"Đặt phòng"` | Hiện lời nhắn `"Bạn chưa có lịch đặt phòng nào."` và nút `"Đặt phòng"` chuyển sang màn đặt phòng | [Trạng thái trống](ADV_K24_AIDD_Session05_Ex01/evidence/04-after-empty-state.png) / [Bấm Đặt phòng](ADV_K24_AIDD_Session05_Ex01/evidence/05-after-empty-to-booking-form.png) |

## Chạy dự án kiểm thử

```bash
cd ADV_K24_AIDD_Session05_Ex01/app
npm install
npm run server
npm run dev
```

Mở trình duyệt tại `http://localhost:5190`.
