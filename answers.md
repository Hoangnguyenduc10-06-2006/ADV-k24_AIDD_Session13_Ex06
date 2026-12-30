# Trả lời câu hỏi — S13 Bài 06: Gom đoạn đọc dữ liệu bị chép ba lần

## 1. Hàm dùng chung đã tách trong `server/index.js`
- Tách hàm `readJsonBody(request, { allowEmpty = false })` thay thế cho 3 đoạn `for await (const chunk of request)` + `JSON.parse(raw)` ở:
  1. `POST /api/bookings` (`allowEmpty: false` — body rỗng vẫn trả `400 { error: 'Dữ liệu không hợp lệ' }`).
  2. `PATCH/POST /api/bookings/:id/cancel` (`allowEmpty: true` — body rỗng giữ mặc định `scope = 'single'`).
  3. `PATCH /api/bookings/:id/reschedule` (`allowEmpty: true` — body rỗng giữ `{}` để trả `400 { error: 'Giờ kết thúc phải sau giờ bắt đầu' }`).

## 2. Kết quả đối chiếu trước và sau refactor

| Kiểm tra | Trước refactor | Sau refactor | Ghi chú |
|---|---|---|---|
| `npm test` | `tests 27, pass 27, fail 0` | `tests 27, pass 27, fail 0` | Không sửa bất kỳ file test nào (`git diff --stat` chỉ đổi `server/index.js`) |
| `node scripts/capture-responses.js` | `before.txt` (15 responses) | `after.txt` (15 responses) | `git diff --no-index before.txt after.txt` không in gì (exit 0) |

- Bằng chứng lưu tại `evidence/before.txt`, `evidence/after.txt`, `evidence/test-pass.txt`.
