# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: Đỗ Thảo Minh
Lớp: HN-KS24-CNTT3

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
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | Test 1: quên đổi về chữ thường, quên bỏ dấu, hoặc chỉ đổi `đ` mà quên `Đ` hoa. Test 2: ô rỗng trả `null` (kết quả của `cleanTitle`) thay vì `''`. |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` còn thiếu ở cuối lời gọi `assert.equal` của test 1. | Chỉ dùng `normalize('NFD')` mà quên đổi riêng chữ đ (NFD không tách đ). Test 1 bắt lỗi quên `Đ` hoa đầu câu, test 2 bắt lỗi quên `đ` thường giữa câu. |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Sửa đường dẫn `../data/task.json` thành `../data/tasks.json`. | Trên tên việc thật: quên đổi chữ thường, quên bỏ dấu, quên đổi `đ` (việc #1, `đăng`) hoặc `Đ` (việc #4, `Đặt`). |
| d-spaces | Xanh khi chưa có code | `pass 2`, `fail 0` khi chưa có `src/utils/text.js` | Test đang gọi `cleanTitle` (hàm có sẵn), đổi sang gọi `foldText`. Kết quả mong đợi đổi từ `'đăng nhập'` thành `'dang nhap'`, từ `null` thành `''`. Sửa lại chú thích đầu tệp. | Test 1: không bỏ khoảng trắng thừa, hoặc chỉ `trim()` hai đầu mà không gộp khoảng trắng ở giữa. Test 2: chuỗi chỉ có khoảng trắng trả `null` hoặc giữ nguyên khoảng trắng thay vì `''`. |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Test 1: thay `console.log` bằng `assert.equal` với `'sua loi dang nhap'`, so cho cả bản gõ có dấu và không dấu. Test 2: thay `assert.ok` bằng `assert.equal` với `'viet huong dan'`. | Quên bỏ dấu, quên đổi chữ thường; test 1 còn đỏ khi quên đổi `đ` thành `d`. |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì nó chỉ đỏ do thiếu tệp `src/utils/text.js`; khi có tệp thì test không canh được gì. Test 1 chỉ in kết quả ra màn hình, không có assert, nên chỉ cần hàm không ném lỗi là xanh. Test 2 dùng `assert.ok`, chuỗi nào khác rỗng cũng xanh. Ví dụ `foldText` trả lại nguyên chuỗi gõ vào, không bỏ dấu, không đổi chữ thường, thì cả hai test vẫn xanh. Phải so với giá trị viết tay từ spec thì code sai mới làm test đỏ.

## Tự kiểm trước khi nộp

- [x] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [x] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [x] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
