# Trả lời S01-N1: Sắp xếp việc theo hạn, đọc kế hoạch trước

## 1. Bước nào không bấm `Proceed` mà phải gõ lời sửa kế hoạch, và vì sao?

Không bấm `Proceed` ở thẻ kế hoạch mà phải gõ yêu cầu sửa lại cả **Bước 1** (và làm rõ **Bước 2**, **Bước 3**):

- **Bước 1 ("Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi")**:
  1. **Làm hỏng danh sách gốc:** Phương thức `Array.prototype.sort()` sắp xếp trực tiếp trên mảng đang có (*in-place*). Đề bài yêu cầu danh sách gốc phải giữ nguyên cho màn hình lịch sử, nên bắt buộc phải sao chép sang mảng mới (ví dụ `[...list].sort(...)`) trước khi sắp xếp.
  2. **So sánh `due` thuần bằng chuỗi bị sai với `due: null`:** Trong dữ liệu có việc chưa có hạn (`due: null`). Nếu so sánh chuỗi trực tiếp (hoặc gọi `localeCompare`), `null` có thể gây lỗi runtime hoặc bị ép kiểu thành `'null'` khiến thứ tự bị sai thay vì đứng sau mọi việc có hạn.

- **Bước 2 ("Đưa các việc đã xong xuống cuối")**:
  - Cần sửa/bổ sung rõ: không chỉ đẩy việc đã xong xuống cuối, mà **bên trong nhóm đã xong cũng phải sắp xếp theo hạn** (hạn sớm trước, cùng hạn giữ thứ tự cũ, `due: null` đứng sau việc có hạn).

- **Bước 3 ("Chạy `npm test`")**:
  - Cần sửa lại lệnh kiểm tra cho đúng thực tế dự án: thư mục bài N1 không có `package.json` cho `npm test`, mà dùng lệnh `node kiem_tra.js` trong thư mục `N1` (và có thể chạy `node starter/script.js` để xem kết quả mẫu).

## 2. Những trường hợp kế hoạch chưa nói tới

1. **Việc chưa có hạn (`due: null`)**: Chưa nêu cách xử lý `due: null` khi so sánh (phải đứng sau mọi việc có hạn, áp dụng cho cả nhóm chưa xong và nhóm đã xong).
2. **Các việc có cùng hạn (hoặc cùng `due: null`)**: Chưa nêu rõ phải giữ nguyên thứ tự ban đầu (*stable sort*).
3. **Danh sách gốc và từng phần tử bên trong không bị thay đổi**: Chưa nêu việc tạo mảng mới để không làm biến đổi mảng đầu vào.
4. **Danh sách rỗng `[]` hoặc chỉ có 1 phần tử**: Cần trả về mảng mới tương ứng mà không phát sinh lỗi.
