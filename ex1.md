# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: Mai Duy Anh
Lớp: CNTT1

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | Đỏ khi `foldText` không đổi chữ hoa thành chữ thường, không bỏ dấu tiếng Việt, hoặc trả sai khi đầu vào là chuỗi rỗng `''`. |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` bị thiếu cuối dòng `assert.equal(...)` ở test đầu | Đỏ khi `foldText` không chuyển `Đ` hoa hoặc `đ` thường thành `d` (vì `normalize('NFD')` không tách chữ `đ`/`Đ`). |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Đổi đường dẫn `../data/task.json` thành `../data/tasks.json` | Đỏ khi `foldText` xử lý sai tên việc thật dài có dấu tiếng Việt và chữ `Đ` trong `data/tasks.json` (`#1`, `#4`). |
| d-spaces | Xanh khi chưa có code | `tests 2, pass 2, fail 0` (gọi `cleanTitle` thay vì `foldText`) | Đổi sang `require('../src/utils/text')` gọi `foldText` và so với `'dang nhap'`, `''` bằng `assert.equal` | Đỏ khi `foldText` không cắt khoảng trắng đầu/cuối, không gom nhiều khoảng trắng giữa về 1 dấu cách, hoặc không trả `''` khi đầu vào toàn khoảng trắng. |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` (nhưng test 1 chỉ `console.log`, test 2 dùng `assert.ok`) | Thay `console.log` và `assert.ok` bằng `assert.equal` so với giá trị viết tay từ spec (`'sua loi dang nhap'`, `'viet huong dan'`) | Đỏ khi `foldText` quên bỏ dấu thanh tiếng Việt hoặc không chuyển chữ hoa có dấu sang chữ thường không dấu đúng từng ký tự. |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì sau khi tạo `src/utils/text.js`, test 1 không có câu `assert` nào (chỉ `console.log`) còn test 2 chỉ dùng `assert.ok(...)` nên `foldText` trả bất kỳ chuỗi khác rỗng sai nào (kể cả giữ nguyên dấu hay chữ hoa) test vẫn xanh giả.

## Tự kiểm trước khi nộp

- [x] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [x] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [x] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
