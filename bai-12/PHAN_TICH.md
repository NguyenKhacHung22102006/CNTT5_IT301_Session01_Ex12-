# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(complexity)` | Chuỗi độ phức tạp | Một trong 5 dạng chuẩn hoặc `None` | Viết sai/cách viết không hỗ trợ -> `None` |
| `estimate_steps(complexity, n)` | Chuỗi độ phức tạp, số nguyên n | Số bước nguyên ít nhất 1 | Không hỗ trợ hoặc n <= 0 -> `None` |
| `growth_ratio(complexity, n1, n2)` | Chuỗi và hai n | Tỉ lệ làm tròn 1 chữ số thập phân | Một ước lượng `None` -> `None` |
| `fits_window(complexity, n, steps_per_second, seconds)` | Chuỗi, n, tốc độ, giây | Kịp hoặc không kịp | n <= 0 hoặc độ phức tạp không hỗ trợ có thông báo riêng |

## 2. Các bước chuẩn hóa

| Cách viết | Sau bước 1 | Sau bước 2 | ... | Kết quả |
|---|---|---|---|---|
| `" o(log N) "` | bỏ khoảng trắng | chữ o đầu thành O, N thành n | bỏ | `"O(log n)"` |
| `"O( n log n )"` | bỏ khoảng trắng | giữ O/n/log | bỏ | `"O(n log n)"` |
| `"O(n²)"` | bỏ khoảng trắng | `²` thành `^2` | bỏ | `"O(n^2)"` |

## 3. Mã giả của estimate_steps; vì sao dùng halvings
Chuẩn hóa complexity; nếu không hỗ trợ hoặc n <= 0 trả None.
- O(1): 1
- O(log n): halvings(n)
- O(n): n
- O(n log n): n * halvings(n)
- O(n^2): n * n
Trả max(1, steps).
Tái sử dụng `halvings` giữ phép chia nguyên thống nhất và tránh dùng `math.log`/số thực.

## 4. growth_ratio của O(n) và O(log n)
Với O(n), số bước là n1 và n2 nên tỉ lệ là n2/n1. Với O(log n), log(n2)/log(n1) thay đổi chậm; ví dụ 1000 đến 10000 là khoảng 1.4.

## 5. Độ phức tạp

| Hàm | Thời gian | Lý do |
|---|---|---|
| `halvings` | O(log n) | Mỗi lượt chia n cho 2 |
| `estimate_steps` | O(log n) | Các trường hợp n/n² không nhân ngoài O(1); trường hợp log gọi halvings |
Ước lượng O(n²) với n = 2.000.000 chỉ thực hiện một phép nhân hai số nguyên, nên chạy tức thì dù kết quả 4 × 10¹².
