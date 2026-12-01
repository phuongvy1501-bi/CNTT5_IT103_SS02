# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | `price`: int, `percent`: int | Số nguyên (`int`) là giá sau giảm đã làm tròn xuống nghìn đồng | Nếu `percent` không nằm trong 1..90 thì báo lỗi `ValueError`. Nếu giá giảm xong dưới 1.000 thì trả về `1000` |
| `apply_discount_in_place(prices, percent)` | `prices`: list[int], `percent`: int | Trả về `None` (sửa giá trực tiếp trên list `prices` gốc) | List rỗng `[]` thì không làm gì, trả về `None`. Sai `percent` thì báo `ValueError` |
| `discounted_copy(prices, percent)` | `prices`: list[int], `percent`: int | Trả về một `list[int]` mới chứa giá đã giảm, list gốc giữ nguyên | List rỗng `[]` thì trả về `[]`. Sai `percent` thì báo `ValueError` |
| `total_after_discount(prices, percent)` | `prices`: list[int], `percent`: int | Số nguyên (`int`) là tổng tiền sau khi giảm | List rỗng `[]` thì trả về `0`. Sai `percent` thì báo `ValueError` |

## 2. Công thức làm tròn xuống đến nghìn đồng

Công thức dùng phép chia nguyên: `max(1000, ((price * (100 - percent)) // 100 // 1000) * 1000)`

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | 220.150 | 220.000 |
| 99.000 | 84.150 | 84.000 |
| 1.500 | 1.275 | 1.000 |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

- Sau `apply_discount_in_place(prices, 15)`: Trong bộ nhớ chỉ có **1 list** duy nhất. Biến `prices` bên ngoài và bên trong hàm đều chỉ chung vào list này.
- Sau `res = discounted_copy(prices, 15)`: Trong bộ nhớ có **2 list** riêng biệt. Biến `prices` giữ list giá cũ, còn `res` chỉ tới list giá mới vừa tạo.
- Sau `total = total_after_discount(prices, 15)`: Trong bộ nhớ chỉ có **1 list** là `prices` ban đầu, còn `total` chỉ là một biến lưu số nguyên.

## 4. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1) | O(1) |
| `apply_discount_in_place` | O(n) | O(1) |
| `discounted_copy` | O(n) | O(n) |
| `total_after_discount` | O(n) | O(1) |

Với 200.000 sản phẩm, chỉ có hàm `discounted_copy` tạo thêm 200.000 phần tử mới trong bộ nhớ.

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè: Vì làm vậy sẽ phải tạo thêm một list mới chứa 200.000 phần tử trong RAM rồi mới gán lại, gây tốn gấp đôi bộ nhớ và chậm hơn so với việc sửa trực tiếp trên list cũ.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

- Với 200.000 sản phẩm, lệnh kiểm tra `percent` sẽ chạy **200.000 lần**. Việc này không làm thay đổi Big-O vì mỗi lần kiểm tra chỉ tốn O(1), lặp lại $n$ lần thì độ phức tạp vẫn là O(n).
- List **không** bị giảm giá dở dang nếu `percent` sai. Vì ngay ở vòng lặp đầu tiên (`i = 0`), hàm `discounted_price` đã kiểm tra và ném ra lỗi `ValueError` làm dừng hàm ngay lập tức trước khi kịp sửa bất kỳ phần tử nào trong list.