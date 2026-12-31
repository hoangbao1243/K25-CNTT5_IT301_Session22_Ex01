# Phân tích và thiết kế: ghép sách dùng hết phiếu quà tặng Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem sách | Không nhập thêm | Từng dòng `<stt>. <mã> | <tên> | <giá>`, cuối cùng `Có <n> cuốn` | Kho rỗng -> `Có 0 cuốn` |
| 2. Tìm cho một phiếu | `voucher` (str số nguyên, có thể có dấu `.`) | `Phiếu <giá trị>: <mã> <tên> + <mã> <tên>` hoặc `không có hai cuốn nào vừa đúng` | Giá trị sai -> `Lỗi: Số tiền phải là số nguyên từ 1000 đến 5000000`<br>Không ghép 1 cuốn với chính nó, kho rỗng -> `không có hai cuốn nào vừa đúng` |
| 3. Tìm cho nhiều phiếu | `text` (chuỗi các giá trị ngăn cách bởi `;`) | In từng dòng kết quả theo đúng thứ tự nhập | Chuỗi rỗng / chỉ có `;` -> `Lỗi: Chưa nhập phiếu nào`<br>Phiếu thứ `k` sai -> `Lỗi: Phiếu thứ <k>: <lỗi>` (không in dòng nào) |
| 4. Thêm sách | `code`, `name`, `price_text` (str) | `Đã thêm <MÃ> | <tên> | <giá>` | Mã sai -> `Lỗi: Mã sách phải có dạng FH và 3 chữ số`<br>Mã trùng -> `Lỗi: Mã sách đã có: <MÃ>`<br>Tên rỗng hoặc > 40 ký tự -> `Lỗi: Tên sách phải có từ 1 đến 40 ký tự`<br>Giá sai -> `Lỗi: Số tiền phải là số nguyên từ 1000 đến 5000000` |
| 5. Thoát | Chọn `5` (str) | `Kho có <n> cuốn. Tạm biệt!` và dừng | Chọn ngoài `1-5` -> `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `books = make_books()` và tập mã `codes = {b[0] for b in books}`.
2. Lặp vô hạn: gọi `show_menu()` và đọc lựa chọn `choice`.
3. Xử lý theo `choice`:
   - `1`: in danh sách `books` đánh số từ `1` và tổng số cuốn.
   - `2`: kiểm tra `voucher` qua `check_amount`, gọi `find_pair(books, voucher)` và in bằng `show_pair`.
   - `3`: gọi `find_many(books, text)` (kiểm tra toàn bộ trước khi trả về) rồi in từng phiếu bằng `show_pair`.
   - `4`: đọc mã, tên, giá; gọi `add_book(...)` để kiểm tra và thêm vào cuối kho.
   - `5`: in số lượng sách hiện có và thoát vòng lặp.
   - Khác `1-5`: báo lựa chọn không hợp lệ.
4. Bắt `ValueError` ở ngoài khối điều hướng để in `Lỗi: <thông báo>` mà chương trình không dừng.

## 3. Các bước và lưu đồ của find_pair; chạy tay phiếu 200.000đ

### Các bước
- **B1:** Tạo từ điển rỗng `seen = {}` (lưu `giá -> cuốn gặp đầu tiên`).
- **B2:** Duyệt từng `book` trong `books`:
  - Tính `need = voucher - book[2]`.
  - Nếu `need in seen`: trả về ngay `(seen[need], book)`.
  - Nếu `book[2] not in seen`: ghi `seen[book[2]] = book`.
- **B3:** Hết danh sách không thấy cặp nào thì trả về `None`.

### Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu find_pair]) --> B["seen = {}"]
    B --> C{"Còn book trong books ?"}
    C -- Sai --> D(["Trả về None"])
    C -- Đúng --> E["need = voucher - book[2]"]
    E --> F{"need in seen ?"}
    F -- Đúng --> G(["Trả về (seen[need], book)"])
    F -- Sai --> H{"book[2] not in seen ?"}
    H -- Đúng --> I["seen[book[2]] = book"]
    H -- Sai --> C
    I --> C
```

### Chạy tay với phiếu `200.000đ`

| Cuốn đang xét | Giá cần tìm | Đã có trong từ điển? | Từ điển sau bước |
|---|---|---|---|
| `FH101` (65.000) | `135.000` | Chưa (`{}`) | `{65000: FH101}` |
| `FH102` (120.000) | `80.000` | Chưa | `{65000: FH101, 120000: FH102}` |
| `FH103` (85.000) | `115.000` | Chưa | `{65000: FH101, 120000: FH102, 85000: FH103}` |
| `FH104` (135.000) | `65.000` | **Có** (`FH101`) | Dừng, trả `(FH101, FH104)` |

## 4. Tra trước, ghi sau; hai cuốn cùng giá

- **Vì sao phải tra trước rồi mới ghi:** Nếu làm ngược (ghi trước rồi mới tra) với phiếu `240.000đ`, khi duyệt tới `FH102` (120.000đ) ta ghi `seen[120000] = FH102` ngay, rồi kiểm tra `need = 240000 - 120000 = 120000` thấy chính `FH102` trong `seen` → ghép nhầm một cuốn với chính nó thành `(FH102, FH102)`.
- **Vì sao hai cuốn cùng giá vẫn tìm được:** Với phiếu `170.000đ`, khi gặp cuốn đầu `FH103` (85.000đ), `85000` chưa có nên chỉ ghi `{..., 85000: FH103}`; đến cuốn sau `FH105` (85.000đ), bước tra trước tìm `85000` thấy ngay `FH103` → trả về cặp hợp lệ `(FH103, FH105)`.

## 5. Số cặp của vét cạn và Big-O

- **Số cặp bản vét cạn phải thử** là $\frac{n(n - 1)}{2}$:
  - Với `8` cuốn: `8 * 7 / 2 = 28` cặp.
  - Với `200.000` cuốn: `200.000 * 199.999 / 2 = 19.999.900.000` (gần 20 tỷ cặp).
- **Big-O:**
  - **Vét cạn:** thời gian $O(n^2)$, bộ nhớ phụ $O(1)$.
  - **Bảng băm duyệt một lượt (`find_pair`):** thời gian trung bình $O(n)$ (mỗi lần tra/ghi từ điển tốn $O(1)$), bộ nhớ phụ $O(n)$ cho từ điển `seen`.
