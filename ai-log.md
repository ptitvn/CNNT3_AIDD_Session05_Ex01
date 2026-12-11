# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đối chiếu kết quả của màn "Lịch của tôi" trong `ex01/app` với 5 quyết định thiết kế trong `docs/design-decisions.md`, sửa toàn bộ các chỗ lệch theo đúng tài liệu `docs/design-decisions.md`, chạy build và bấm thử từng quyết định (bao gồm cả trạng thái không còn lịch nào), chụp ảnh trước/sau vào `evidence/` và đẩy lên GitHub `https://github.com/ptitvn/CNNT3_AIDD_Session05_Ex01.git`. | Agent đã đối chiếu `MyBookings.jsx` và `styles.css` với `docs/design-decisions.md`, sửa lại hiển thị dạng thẻ (`.booking-list`, `.booking-card`), định dạng ngày `"Thứ Hai, 14/12"` và giờ `"09:00–10:00"`, bỏ `.btn-cancel` màu xanh bo góc 2px để dùng `.btn-primary` (`#b3121b`, bo góc 8px), thêm xác nhận hủy ngay trên thẻ với nút `"Chắc chắn hủy"` và `"Giữ lại"`, và thêm `.empty-state` với lời nhắn + nút `"Đặt phòng"`. | Chạy `npm run build` (pass, 0 lỗi), mở web trên trình duyệt headless kiểm tra giao diện trước/sau, bấm thử nút `"Hủy"` -> `"Giữ lại"`, bấm `"Hủy"` -> `"Chắc chắn hủy"` cho đến khi hết lịch, kiểm tra lời nhắn + nút `"Đặt phòng"` điều hướng sang màn `"Đặt phòng họp"`, và chụp 5 ảnh trong `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì:
  1. **Kiểu danh sách**: Đang dùng bảng (`<table className="booking-table">`) thay vì thẻ (`.booking-card`).
  2. **Định dạng ngày/giờ**: Ngày hiển thị raw `2026-12-14` thay vì `"Thứ Hai, 14/12"`; giờ dùng dấu gạch nối có khoảng trắng `09:00 - 10:00` thay vì dấu gạch ngang `09:00–10:00`.
  3. **Màu chính & bo góc nút**: Nút hủy dùng `.btn-cancel` màu xanh `#1d4ed8` (`rgb(29, 78, 216)`) và `border-radius: 2px` thay vì `#b3121b` và `8px`.
  4. **Xác nhận hủy**: Bấm `"Hủy"` gọi thẳng API hủy lịch ngay lập tức, không có bước xác nhận `"Chắc chắn hủy"` trên thẻ.
  5. **Trạng thái trống**: Chỉ hiện `<p>Không có dữ liệu.</p>`, thiếu lời nhắn phù hợp và nút `"Đặt phòng"`.
- Phát hiện bằng cách nào: Mở màn `"Lịch của tôi"` trên trình duyệt, đối chiếu từng mục với `ex01/app/docs/design-decisions.md` và kiểm tra computed styles (`backgroundColor`, `borderRadius`) cùng mã nguồn `src/MyBookings.jsx`, `src/styles.css`.
- Đã xử lý và kiểm lại ra sao: Sửa `src/MyBookings.jsx` và `src/styles.css` theo `docs/design-decisions.md`, build lại (`npm run build` thành công), kiểm tra trực tiếp trên trình duyệt cho từng quyết định (bao gồm bấm `"Giữ lại"`, hủy hết lịch để kiểm tra trạng thái trống và nút `"Đặt phòng"`), xác nhận không có `confirm()` dialog nào bật lên, và lưu đầy đủ ảnh trước/sau vào `evidence/`.
