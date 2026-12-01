# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với 7 đơn và 3 đơn mỗi trang, `7 // 3 = 2` (làm tròn xuống nên bị mất trang cuối còn lẻ 1 đơn).

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên (chỉ dùng số nguyên): `(n_orders + size - 1) // size`
- 6 đơn: `(6 + 3 - 1) // 3 = 8 // 3 = 2`
- 7 đơn: `(7 + 3 - 1) // 3 = 9 // 3 = 3`
- 0 đơn: `(0 + 3 - 1) // 3 = 2 // 3 = 0`

## 2. start của trang 1 và công thức đúng

- Với `page = 1` (và `size = 3`), mã cũ tính `start = page * size = 3`, làm bỏ qua 3 đơn mới nhất ở đầu.
- Trong `newest_first`, đơn mới nhất nằm ở vị trí `0`.
- Công thức đúng: `start = (page - 1) * size`.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Khi `page = 0`, mã cũ tính `start = 0 * size = 0` nên lấy lát cắt `[0:size]` (chính là `size` đơn mới nhất).
- Điều kiện cần kiểm tra trước khi lấy đơn: nếu `page < 1` hoặc vị trí bắt đầu vượt ngoài danh sách (`first_idx < 0`, tương đương `page > total_pages(len(orders), size)`) thì trả về `[]`.

## 4. Bộ nhớ phụ của orders[::-1]

- Với khách có 50.000 đơn, `orders[::-1]` tạo thêm một list mới gồm **50.000 phần tử**.
- Bộ nhớ phụ của `get_page` hiện tại là **`O(n)`** (phụ thuộc toàn bộ số đơn `n`).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Trước trang `page` đã đi qua `(page - 1) * size` đơn mới hơn, còn đơn mới nhất nằm ở `len(orders) - 1`, nên đơn mới nhất của trang `page` nằm tại:
  `first_idx = len(orders) - 1 - (page - 1) * size`
- Duyệt `i` lùi từ `first_idx` xuống `max(-1, first_idx - size)` với bước `-1` để lấy tối đa `size` đơn mà không sao chép cả danh sách.
- Chạy tay trang 2 (`7` đơn `DH8001..DH8007`, `page = 2`, `size = 3` -> `first_idx = 7 - 1 - (2 - 1) * 3 = 3`, dừng trước `0`):

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | `'DH8004'` |
| 2 | 2 | `'DH8003'` |
| 3 | 1 | `'DH8002'` |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | `O(n)` | `O(n)` |
| Sau khi sửa | `O(size)` | `O(size)` |
