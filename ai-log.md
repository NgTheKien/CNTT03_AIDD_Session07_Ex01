# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc `docs/team-messages.md` và `docs/specs/cancel-reason.md` trong `ex03/app`, viết lại hai mục "Trường hợp biên" và "Tiêu chí nghiệm thu" thành bảng Cho trước / Khi / Thì bấm thử được (mỗi quy tắc có đủ trường hợp đúng và sai). | Viết lại `app/docs/specs/cancel-reason.md` với 6 trường hợp biên và 7 tiêu chí nghiệm thu dạng Cho trước / Khi / Thì bao phủ đủ 4 quy tắc của chị Linh (`Giữ lại`, rỗng, chỉ khoảng trắng, `<5` ký tự thật sau `trim()`, đúng `5` ký tự thật, `>200` ký tự, đúng `200` ký tự). | Đối chiếu từng tiêu chí với 4 dòng trong `docs/team-messages.md` và chạy thử lần lượt trên web tại `http://localhost:5190/` + `npm run show:bookings` (phát hiện TC3 và TC6 thất bại trước khi sửa). |
| 2 | Dựa theo `app/docs/specs/cancel-reason.md` mới, sửa chức năng hủy lịch trong `server/index.js` và `src/MyBookings.jsx` để tất cả 7 tiêu chí nghiệm thu đều đạt, sau đó chạy `npm run build`. | Sửa `server/index.js` (`trim()` lý do trước khi kiểm tra, tách 3 thông báo lỗi rõ ràng cho rỗng/chỉ khoảng trắng, `<5` ký tự, `>200` ký tự, và lưu bản đã `trim()` vào `cancel_reason`); sửa `src/MyBookings.jsx` hiện lỗi ngay trong khung nhập lý do và xóa `reason`/`cancelError` khi bấm "Giữ lại". Chạy `npm run build` sạch (428ms). | Reset `server/data.db`, mở lại `http://localhost:5190/` → "Lịch của tôi", bấm thử lại toàn bộ 7 tiêu chí (TC1–TC7) và chạy `npm run show:bookings`: cả 7/7 đều đạt (`id=1` lưu `'Hủy 1'`, `id=2` lưu đúng 200 ký tự). |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Cách đếm "ký tự thật" khi người dùng gõ khoảng trắng đầu/cuối (ví dụ `"  bận  "` hoặc `"  Hủy 1  "`) | Cắt khoảng trắng đầu/cuối bằng `.trim()` ở backend trước khi đếm độ dài và lưu chuỗi đã `.trim()` vào `cancel_reason`. | Chị Linh yêu cầu không tính dấu cách gõ cho có và cần ít nhất 5 ký tự thật; lưu chuỗi đã `trim()` giúp dữ liệu trong DB sạch sẽ khi lễ tân tra cứu. |
| Ô `<textarea>` có chặn cứng `maxLength={200}` hay cho nhập quá 200 để báo lỗi | Không chặn cứng `maxLength` trên `<textarea>`, để backend trả `400` và hiển thị thông báo `"Lý do hủy không được vượt quá 200 ký tự"` ngay trên thẻ. | Đúng yêu cầu "Nhập sai thì lịch giữ nguyên, báo rõ sai gì" và giúp bấm thử trực tiếp TC6 (201 ký tự) trên giao diện web. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:** Ở bản dựng sẵn của `ex03/app`, do spec cũ chỉ ghi mơ hồ ("Hủy lịch hoạt động đúng", "Lý do được xử lý hợp lý"), mã nguồn chỉ kiểm tra `!reason || reason.length < 5` mà **quên `.trim()`** (nên 6 dấu cách `"      "` hoặc `"  bận  "` vẫn qua `200 OK`) và **thiếu hoàn toàn giới hạn tối đa 200 ký tự** (201 ký tự vẫn qua `200 OK` và lưu thẳng vào DB).
- **Phát hiện bằng cách nào:** Viết lại 7 tiêu chí Cho trước / Khi / Thì trong `docs/specs/cancel-reason.md` rồi bấm thử từng tiêu chí trên trình duyệt và chạy `npm run show:bookings` (`evidence/before-show-bookings.txt`, `evidence/before-bugs.png`) thấy `id=1` bị lưu `'      '` và `id=2` bị lưu 201 chữ `'a'`.
- **Đã xử lý và kiểm lại ra sao:** Cập nhật `server/index.js` và `src/MyBookings.jsx` theo đúng spec mới, reset database và bấm thử lại toàn bộ 7 tiêu chí trên trình duyệt kèm `npm run show:bookings` (`evidence/after-error-min-length.png`, `evidence/after-error-max-length.png`, `evidence/after-show-bookings.txt`) — cả 7/7 tiêu chí đều đạt.
