# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Tách phần đọc dữ liệu JSON từ `request` bị lặp 3 nơi trong `server/index.js` thành một hàm dùng chung, giữ nguyên cách xử lý body rỗng khác nhau ở 3 đường (`POST /api/bookings`, `cancel`, `reschedule`). Không sửa file test, không thêm tính năng hay sửa lỗi khác. | Thêm `readJsonBody(request, {allowEmpty})` và thay vào cả 3 route trong `server/index.js`. | Chạy `npm test` (`27/27` pass), chạy `node scripts/capture-responses.js after.txt`, chạy `git diff --no-index before.txt after.txt` (giống hệt 100%, exit 0), kiểm `git diff --stat` chỉ đổi `server/index.js`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Không thấy chỗ lệch: hàm `readJsonBody` giữ nguyên tham số `allowEmpty` để phân biệt đúng hành vi body rỗng của `POST /api/bookings` với `cancel` và `reschedule`; `before.txt` và `after.txt` khớp từng ký tự, không chạm vào `tests/`.
