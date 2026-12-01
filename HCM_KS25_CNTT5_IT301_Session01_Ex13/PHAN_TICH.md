# Phân tích và thiết kế: kiểm tra mã vận đơn trùng

## 1. Input / Output
| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `has_duplicate_v1(codes)` | `codes`: `list[str]` | `True` nếu có ít nhất 2 mã giống nhau sau khi chuẩn hóa, ngược lại `False` | Khác chữ hoa thường hay dư dấu cách vẫn ra `True`; trùng ở đầu với cuối list vẫn ra `True`; list gốc không bị sửa; list rỗng `[]` hay 1 mã thì ra `False` |
| `has_duplicate_v2(codes)` | `codes`: `list[str]` | `True` nếu có ít nhất 2 mã giống nhau sau khi chuẩn hóa, ngược lại `False` | Giống như hàm `v1`: bắt hết mã viết hoa thường/dư cách, trùng đầu cuối, giữ nguyên list gốc, list rỗng hoặc 1 mã thì trả về `False` |
| `print_check_message(codes)` | `codes`: `list[str]` | Chuỗi `str` thông báo: `"Không có mã trùng, in <số lượng> vận đơn."` hoặc `"Phát hiện mã vận đơn trùng, dừng in."` | List rỗng `[]` thì trả về `"Chưa có vận đơn để in."`; list 1 mã thì trả về `"Không có mã trùng, in 1 vận đơn."` |
## 2. Giải pháp 1

Ý tưởng: Chuẩn hóa hết mấy cái mã ra một list mới trước, xong rồi dùng 2 vòng lặp `for` lồng nhau lấy từng mã đem so với mấy mã nằm phía sau nó. Thấy 2 mã nào giống nhau thì dừng liền và trả về `True`, chạy hết mà không thấy thì trả về `False`.

Minh họa trên ví dụ ở mục 1: Với `["SPX0001", " spx0002", "SPX0003", "SPX0002 "]`, chuẩn hóa xong ra `["SPX0001", "SPX0002", "SPX0003", "SPX0002"]`. Lấy `"SPX0001"` so với mấy cái sau không trùng. Lấy tiếp `"SPX0002"` ở vị trí 1 so với `"SPX0003"` (khác) rồi so với `"SPX0002"` ở cuối (giống) nên trả về `True` luôn.

Mã giả:

Hàm has_duplicate_v1(codes):
    Tạo ds_chuan chứa các mã đã chuẩn hóa từ codes
    Cho i chạy từ 0 đến hết ds_chuan:
        Cho j chạy từ i + 1 đến hết ds_chuan:
            Nếu ds_chuan[i] == ds_chuan[j]:
                Trả về True
    Trả về False
## 3. Giải pháp 2

Ý tưởng: Chuẩn hóa các mã rồi dùng sorted() sắp xếp lại theo thứ tự tăng dần vào một list mới. Khi xếp xong thì mấy mã giống nhau tự động đứng sát bên nhau, mình chỉ cần chạy 1 vòng lặp kiểm tra 2 mã đứng cạnh nhau có bằng nhau không là biết trùng.

Minh họa trên ví dụ ở mục 1: Với ["SPX0001", " spx0002", "SPX0003", "SPX0002 "], chuẩn hóa và sắp xếp xong ra ["SPX0001", "SPX0002", "SPX0002", "SPX0003"]. So cặp 0 với 1 ("SPX0001" và "SPX0002") thấy khác, so cặp 1 với 2 ("SPX0002" và "SPX0002") thấy giống nhau nên dừng và trả về True.

Mã giả:

Hàm has_duplicate_v2(codes):
    Tạo ds_sap_xep từ codes đã chuẩn hóa và sắp xếp tăng dần
    Cho i chạy từ 0 đến kế cuối ds_sap_xep:
        Nếu ds_sap_xep[i] == ds_sap_xep[i + 1]:
            Trả về True
    Trả về False

## 4. Đo thời gian bằng timeit

| n | Giải pháp 1 (giây) | Giải pháp 2 (giây) |
|1000|0.0254|0.0003|
|2000|0.1042|0.0007|

Phiên bản Python và máy đo:Python 3.14.6, Windows 11, chip Core i5.

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) |O(n^2) |	O(n log n)
| Bộ nhớ phụ (Big-O) |O(n) | O(n)|
| Kết quả đo | Chạy chậm hẳn khi số lượng n tăng lên|Chạy nhanh |
| Dễ đọc, dễ bảo trì |Dễ hiểu tại chỉ dùng 2 vòng lặp  |Ngắn gọn, dễ đọc nhờ có sẵn hàm sorted |
| Phù hợp với bối cảnh | Không hợp, 100.000 mã chắc đứng máy quá 3 giây quy định|Rất hợp, chạy 100.000 mã chưa tới 1 giây |

Giải pháp được chọn và lý do:Em chọn Giải pháp 2 (has_duplicate_v2) cho hàm print_check_message. Tại vì nhìn bảng so sánh thì cả 2 cách đều tốn bộ nhớ O(n) như nhau, nhưng Giải pháp 2 chạy O(n log n) nhanh hơn O(n^2) của Giải pháp 1 rất nhiều, nên mới kịp kiểm tra 100.000 vận đơn trong dưới 3 giây được.

## 6. Chạy tay

| Bước | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| | | |


Số lần so sánh hai mã: giải pháp 1 là 3 lần, giải pháp 2 là 3 lần
