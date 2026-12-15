# Spec: Ghi lý do khi hủy lịch

## Vấn đề
Lễ tân không biết vì sao một lịch bị hủy.

## Phạm vi
- Làm: nhập lý do khi hủy lịch ở màn "Lịch của tôi"; lưu cùng lịch đã hủy.
- Không làm: sửa lý do sau khi hủy; màn xem lịch đã hủy; gửi thông báo.

## Hành vi
Bấm "Hủy lịch", nhập lý do, bấm "Chắc chắn hủy" (hoặc bấm "Giữ lại" để đóng không hủy).

## Trường hợp biên
- Lý do rỗng (`""`) hoặc chỉ gồm khoảng trắng (`"      "`): không hợp lệ, từ chối hủy (HTTP `400`), báo rõ lỗi lý do không được để trống, giữ nguyên lịch.
- Lý do sau khi cắt khoảng trắng đầu/cuối (`trim()`) có dưới 5 ký tự thật (ví dụ `"  bận  "` có 3 ký tự thật dù chuỗi thô dài 7 ký tự): không hợp lệ, từ chối hủy (HTTP `400`), báo rõ cần ít nhất 5 ký tự, giữ nguyên lịch.
- Lý do sau khi `trim()` có đúng 5 ký tự thật (biên dưới, ví dụ `"  Hủy 1  "` → `"Hủy 1"`): hợp lệ, cho phép hủy và lưu chuỗi đã `trim()` vào `cancel_reason`.
- Lý do sau khi `trim()` có hơn 200 ký tự (ví dụ 201 ký tự): không hợp lệ, từ chối hủy (HTTP `400`), báo rõ tối đa 200 ký tự, giữ nguyên lịch.
- Lý do sau khi `trim()` có đúng 200 ký tự (biên trên): hợp lệ, cho phép hủy và lưu đủ 200 ký tự vào `cancel_reason`.
- Người dùng bấm "Giữ lại" sau khi đã mở form/nhập dở lý do: đóng form, xóa thông báo lỗi tạm, không gọi API và không thay đổi lịch trong cơ sở dữ liệu.

## Tiêu chí nghiệm thu

| STT | Cho trước | Khi | Thì |
|---|---|---|---|
| 1 | Lịch `"Họp nhóm tuần"` đang đặt (`cancelled_at = null`) | Bấm `"Hủy lịch"`, nhập `"Bận việc"` rồi bấm `"Giữ lại"` | Form nhập lý do đóng lại, lịch `"Họp nhóm tuần"` vẫn hiện trên `"Lịch của tôi"` và trong `npm run show:bookings` vẫn có `cancelled_at = null`, `cancel_reason = null`. |
| 2 | Lịch `"Họp nhóm tuần"` đang đặt | Bấm `"Hủy lịch"`, để trống ô lý do (`""`) rồi bấm `"Chắc chắn hủy"` | Hiện thông báo lỗi rõ ràng (`"Vui lòng nhập lý do hủy"`), API trả `400`, lịch `"Họp nhóm tuần"` giữ nguyên trên giao diện và `cancelled_at = null` trong DB. |
| 3 | Lịch `"Họp nhóm tuần"` đang đặt | Bấm `"Hủy lịch"`, nhập 6 dấu cách (`"      "`) rồi bấm `"Chắc chắn hủy"` | Hiện thông báo lỗi rõ ràng (`"Vui lòng nhập lý do hủy"`), API trả `400`, lịch `"Họp nhóm tuần"` giữ nguyên và `cancelled_at = null` trong DB. |
| 4 | Lịch `"Họp nhóm tuần"` đang đặt | Bấm `"Hủy lịch"`, nhập `"  bận  "` (3 ký tự thật sau khi bỏ khoảng trắng đầu/cuối) rồi bấm `"Chắc chắn hủy"` | Hiện thông báo lỗi `"Lý do hủy cần ít nhất 5 ký tự"`, API trả `400`, lịch `"Họp nhóm tuần"` giữ nguyên và `cancelled_at = null` trong DB. |
| 5 | Lịch `"Họp nhóm tuần"` đang đặt | Bấm `"Hủy lịch"`, nhập `"  Hủy 1  "` (đúng 5 ký tự thật sau `trim()`) rồi bấm `"Chắc chắn hủy"` | API trả `200`, lịch `"Họp nhóm tuần"` biến mất khỏi `"Lịch của tôi"`, và trong `npm run show:bookings` dòng `id=1` có `cancelled_at` khác `null` và `cancel_reason = "Hủy 1"`. |
| 6 | Lịch `"Demo cho khách"` đang đặt | Bấm `"Hủy lịch"`, nhập chuỗi dài 201 ký tự thật rồi bấm `"Chắc chắn hủy"` | Hiện thông báo lỗi `"Lý do hủy không được vượt quá 200 ký tự"`, API trả `400`, lịch `"Demo cho khách"` giữ nguyên và `cancelled_at = null` trong DB. |
| 7 | Lịch `"Demo cho khách"` đang đặt | Bấm `"Hủy lịch"`, nhập chuỗi dài đúng 200 ký tự thật rồi bấm `"Chắc chắn hủy"` | API trả `200`, lịch `"Demo cho khách"` biến mất khỏi `"Lịch của tôi"`, và trong `npm run show:bookings` dòng `id=2` có `cancelled_at` khác `null` và `cancel_reason` lưu đủ 200 ký tự. |
