# CNTT03 - AIDD Session 07 - Ex03: Tiêu chí nghiệm thu bấm thử được

## Bảng kiểm thử 7 tiêu chí nghiệm thu (`app/docs/specs/cancel-reason.md`)

| STT | Cho trước | Khi | Thì | Kết quả trước sửa | Kết quả sau sửa | Bằng chứng |
|---|---|---|---|---|---|---|
| 1 | Lịch `"Họp nhóm tuần"` đang đặt | Bấm `"Hủy lịch"`, nhập `"Bận việc"` rồi bấm `"Giữ lại"` | Form đóng lại, lịch còn nguyên (`cancelled_at = null`) | Đạt | **Đạt** | UI & `show:bookings` |
| 2 | Lịch `"Họp nhóm tuần"` đang đặt | Bấm `"Hủy lịch"`, để trống `""` rồi bấm `"Chắc chắn hủy"` | Báo lỗi rõ (`"Vui lòng nhập lý do hủy"`), HTTP `400`, lịch giữ nguyên | Đạt một phần (báo `"ít nhất 5 ký tự"`, chưa báo riêng lỗi để trống) | **Đạt** (HTTP `400`, `"Vui lòng nhập lý do hủy"`) | Network & UI |
| 3 | Lịch `"Họp nhóm tuần"` đang đặt | Bấm `"Hủy lịch"`, nhập 6 dấu cách `"      "` rồi bấm `"Chắc chắn hủy"` | Báo lỗi `"Vui lòng nhập lý do hủy"`, HTTP `400`, lịch giữ nguyên | **Chưa đạt** (HTTP `200`, hủy nhầm lịch với `cancel_reason = '      '`) | **Đạt** (HTTP `400`, `"Vui lòng nhập lý do hủy"`, lịch giữ nguyên) | [before-show-bookings.txt](evidence/before-show-bookings.txt) |
| 4 | Lịch `"Họp nhóm tuần"` đang đặt | Bấm `"Hủy lịch"`, nhập `"  bận  "` (3 ký tự thật sau `trim()`) rồi bấm `"Chắc chắn hủy"` | Báo lỗi `"Lý do hủy cần ít nhất 5 ký tự"`, HTTP `400`, lịch giữ nguyên | **Chưa đạt** (chuỗi thô dài 7 ký tự nên lọt qua kiểm tra cũ) | **Đạt** (HTTP `400`, `"Lý do hủy cần ít nhất 5 ký tự"`, lịch giữ nguyên) | [after-error-min-length.png](evidence/after-error-min-length.png) |
| 5 | Lịch `"Họp nhóm tuần"` đang đặt | Bấm `"Hủy lịch"`, nhập `"  Hủy 1  "` (đúng 5 ký tự thật sau `trim()`) rồi bấm `"Chắc chắn hủy"` | HTTP `200`, lịch biến mất khỏi `"Lịch của tôi"`, DB lưu `cancel_reason = "Hủy 1"` | Chưa đạt (lưu cả khoảng trắng thừa) | **Đạt** (HTTP `200`, DB lưu `'Hủy 1'`) | [after-show-bookings.txt](evidence/after-show-bookings.txt) |
| 6 | Lịch `"Demo cho khách"` đang đặt | Bấm `"Hủy lịch"`, nhập chuỗi dài 201 ký tự `'a'` rồi bấm `"Chắc chắn hủy"` | Báo lỗi `"Lý do hủy không được vượt quá 200 ký tự"`, HTTP `400`, lịch giữ nguyên | **Chưa đạt** (HTTP `200`, hủy nhầm lịch với 201 chữ `'a'`) | **Đạt** (HTTP `400`, `"Lý do hủy không được vượt quá 200 ký tự"`, lịch giữ nguyên) | [before-bugs.png](evidence/before-bugs.png) → [after-error-max-length.png](evidence/after-error-max-length.png) |
| 7 | Lịch `"Demo cho khách"` đang đặt | Bấm `"Hủy lịch"`, nhập chuỗi dài đúng 200 ký tự `'a'` rồi bấm `"Chắc chắn hủy"` | HTTP `200`, lịch biến mất khỏi `"Lịch của tôi"`, DB lưu đủ 200 ký tự | Đạt | **Đạt** (HTTP `200`, DB lưu đúng 200 ký tự `'a'`) | [after-show-bookings.txt](evidence/after-show-bookings.txt) |

## Cấu trúc thư mục

- `app/` — Sản phẩm đã sửa cùng spec mới [app/docs/specs/cancel-reason.md](app/docs/specs/cancel-reason.md).
- `ai-log.md` — Nhật ký giao việc theo mẫu Session 07.
- `evidence/` — Ảnh chụp và đầu ra `npm run show:bookings` trước và sau khi sửa.
