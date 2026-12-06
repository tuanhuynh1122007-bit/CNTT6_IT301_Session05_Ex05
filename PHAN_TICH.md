# Phân tích lỗi: bộ đệm điểm GPS

## 1. _size và _capacity sau 6 lần append (mã hiện tại)

Khởi tạo: `_size = 0`, `_capacity = 1`, `copies = 0`. Với mã hiện tại mở rộng `_capacity + 2`:

| Lần append | `_size` | `_capacity` | Số tham chiếu chép thêm |
|---|---|---|---|
| `1` | `1` | `1` | `0` |
| `2` | `2` | `3` | `1` (mở rộng `1 -> 3`) |
| `3` | `3` | `3` | `0` |
| `4` | `4` | `5` | `3` (mở rộng `3 -> 5`) |
| `5` | `5` | `5` | `0` |
| `6` | `6` | `7` | `5` (mở rộng `5 -> 7`) |

**Vì sao `len(points)` ra `7`:** Vì phương thức `__len__(self)` trong mã hiện tại lại `return self._capacity` thay vì `return self._size`. Sau 6 lần `append`, `_capacity` là `7` (gồm `6` phần tử thật và `1` ô dự phòng `None`), nên `len(points)` trả về nhầm `7`.

## 2. Chỉ số _normalize_index cho qua; chỉ số trỏ vào ô dự phòng

Với `6` điểm (`_size = 6`, `_capacity = 7`), hàm `_normalize_index` trong mã hiện tại:
1. Nếu `index < 0`: cộng `self._size` (`6`).
2. Kiểm tra `0 <= index < self._capacity` (`0 <= index < 7`).

- **Các chỉ số cho qua:**
  - Chỉ số không âm: **`0, 1, 2, 3, 4, 5, 6`**
  - Chỉ số âm: **`-6, -5, -4, -3, -2, -1`** (sau khi `+ 6` cho ra `0..5`)
- **Chỉ số trỏ vào ô dự phòng:** Chỉ số **`6`** (nằm ở biên `_size <= index < _capacity`), khiến `points[6]` không báo lỗi mà trả về `_data[6]` là `None`. *(Cần sửa điều kiện thành `0 <= index < self._size`.)*

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

- Bắt đầu từ `_capacity = 1`, mỗi lần đầy tăng thêm `2` ô, nên các lần mở rộng xảy ra tại `_size = 1, 3, 5, 7, ...`, số tham chiếu phải chép ở mỗi lần mở rộng tạo thành dãy số lẻ liên tiếp: `1 + 3 + 5 + ... + (2k - 1) = k^2` (với `k` là số lần mở rộng).
- Với `n = 10.000` lần `append`: số lần mở rộng là $k = \frac{10.000}{2} = 5.000$ (mở rộng ở `_size = 1, 3, 5, ..., 9.999`).
  $$\text{Tổng số tham chiếu đã chép} = 1 + 3 + 5 + \dots + 9.999 = 5.000^2 = \mathbf{25.000.000}$$
- Tổng quát với $n$ lần `append`: $k \approx n / 2 \implies \text{tổng số lần chép} \approx \frac{n^2}{4} = \Theta(n^2)$.
- **Big-O trung bình của một lần `append`:** $\frac{\Theta(n^2)}{n} =$ **$O(n)$**.

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

Sau khi sửa thành `self._resize(2 * self._capacity)`, khi ghi `10` điểm:

| Lần append | Mở rộng `_capacity` | Số tham chiếu chép thêm | Tổng `copies` |
|---|---|---|---|
| `2` | `1 -> 2` | `1` | `1` |
| `3` | `2 -> 4` | `2` | `3` |
| `5` | `4 -> 8` | `4` | `7` |
| `9` | `8 -> 16` | `8` | `15` |

Tổng số tham chiếu đã chép cho `10` điểm là **`15`**.

**Vì sao `10.000` điểm chép `16.383` tham chiếu:**
- Lũy thừa của 2 lớn nhất nhỏ hơn `10.000` là $2^{13} = 8.192$. Khi chèn phần tử thứ `8.193`, mảng mở rộng từ `8.192` lên `16.384` ($2^{14}$), đủ chứa cho tới `10.000` điểm mà không cần mở rộng thêm nữa.
- Tổng số tham chiếu đã chép là tổng cấp số nhân:
  $$1 + 2 + 4 + 8 + \dots + 8.192 = 2^{14} - 1 = 16.384 - 1 = \mathbf{16.383}$$
- Vì $16.383 < 2 \times 10.000$, chi phí trung bình mỗi lần `append` nhỏ hơn `2` lần chép -> **$O(1)$ khấu hao**.

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

- **Bộ nhớ dự phòng lớn nhất:** Ngay sau khi mảng đầy ở dung lượng $C$ và vừa mở rộng lên $2C$ để chèn phần tử thứ $n = C + 1$: số ô dự phòng trống là $2C - (C + 1) = C - 1 = n - 2$ ô (xấp xỉ bằng chính số phần tử $n$, tức tối đa gần **50%** vùng nhớ `_data` là ô dự phòng trống; ví dụ ngay sau khi mở rộng lên `16.384` ở phần tử thứ `8.193`, có `8.191` ô trống).
- **Đánh đổi:** Đánh đổi **bộ nhớ phụ $O(n)$** (chấp nhận có lúc gần một nửa sức chứa mảng chưa dùng tới) để đạt **tốc độ $O(1)$ khấu hao** cho mỗi lần `append` (giảm từ `25.000.000` xuống `16.383` phép chép với `10.000` điểm).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Mảng rỗng: `a = DynamicArray()`, kiểm tra `len(a)` và `a[0]` | `len(a) == 0`; `a[0]` báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | `len(a) == 0`; `a[0]` báo `IndexError: Chỉ số ngoài phạm vi phần tử` |
| Đọc chỉ số `size`: `a = fill(6)`, đọc `a[6]` | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | Báo `IndexError: Chỉ số ngoài phạm vi phần tử` |
| Đọc chỉ số `-size`: `a = fill(6)`, đọc `a[-6]` | `'GPS1'` | `'GPS1'` |
| `8` lần `append` (đúng lúc đầy): `a = fill(8)` | `len(a) == 8`, `_capacity == 8`, `copies == 7` (`1 + 2 + 4`) | `len(a) == 8`, `_capacity == 8`, `copies == 7` |
