# Phân tích và thiết kế: bảng xếp hạng Liên Quân

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem top k | Số người k (`int`) | `<hạng>. <tên> - <điểm> điểm` | k không phải số nguyên dương: báo lỗi. Nếu k lớn hơn n thì hiển thị toàn bộ. |
| 2. Cập nhật điểm | Tên người chơi (`str`), điểm trận (`int`) | `<tên> có <điểm> điểm, hạng <h>/<n>.` | Tên không tồn tại; điểm không phải số nguyên hoặc ngoài khoảng -100 đến 100. Nếu điểm mới âm thì đưa về 0. |
| 3. Tra cứu hạng | Tên người chơi (`str`) | `Hạng của <tên>: <h>/<n> (<điểm> điểm).` | Tên người chơi không tồn tại. |
| 4. Đo so sánh | Không cần nhập, n lần lượt là 500, 1.000, 2.000 | Bảng thời gian thực thi bản cũ, bản mới và tỷ lệ tăng thời gian | Không |
| Menu chính | Lựa chọn (`str`) | Thực hiện chức năng tương ứng | Lựa chọn không hợp lệ. |

## 2. Phân tích bản cũ

| Hàm | Việc làm | Số bước theo n | Big-O |
|---|---|---|---|
| top_slow | Sắp xếp toàn bộ người chơi theo điểm giảm dần rồi lấy k người đầu tiên | Xấp xỉ n(n-1)/2 nếu so sánh từng cặp theo vòng lặp tam giác | O(n^2) |
| rank_slow | Dựng toàn bộ bảng xếp hạng rồi tìm vị trí người chơi | Xấp xỉ n(n-1)/2 + n trong trường hợp xấu nhất | O(n^2) |

## 3. Thiết kế bản mới; bằng điểm

Hàm top_fast

- Sử dụng hàm sorted() của Python để sắp xếp người chơi theo điểm giảm dần.

```python
def top_fast(players, k):
    ranked = sorted(
        players,
        key=lambda player: player[1],
        reverse=True
    )

    return ranked[:k]
```

Hàm rank_fast:
- Không cần sắp xếp danh sách. Hạng của người chơi được tính bằng công thức: Hạng = 1+A+B


## 4. Big-O và số đo

Phiên bản Python, máy đo:

| n | Bản cũ (ms) | Bản mới (ms) |
|---|---|---|
| 500 | 15.26 | 0.32 |
| 1.000 | 44.22 (x2.9) | 0.22 (x0.7) |
| 2.000 | 199.93 (x4.5) | 0.43 (x2.0) |

## Nghiên cứu mở rộng

| Dữ liệu 200.000 số | Thời gian sorted (ms) |
|---|---|
| Ngẫu nhiên | 46.398 |
| Đã xếp | 3.174 |
| Xếp ngược | 3.973 |
| Đã xếp, đảo 1% | 6.352 |

Tính ổn định và Timsort: Thuật toán sắp xếp ổn định đảm bảo các phần tử có cùng khóa sắp xếp vẫn giữ nguyên thứ tự tương đối ban đầu.

Nguồn đã đọc:

1. Python Documentation – Sorting HOW TO
2 . CPython – Timsort Design
