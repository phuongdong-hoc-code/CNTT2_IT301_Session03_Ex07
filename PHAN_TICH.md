# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay `balance_after(10000000, 6, 3)`

| Tầng (`years`) | Giá trị trả về | Lãi được tính trên |
| --- | --- | --- |
| 1 | `10600000` | Tiền gốc ban đầu `principal` (`10000000 * 6 // 100 = 600000`) |
| 2 | `11200000` | Tiền gốc ban đầu `principal` (`10000000 * 6 // 100 = 600000`) |
| 3 | `11800000` | Tiền gốc ban đầu `principal` (`10000000 * 6 // 100 = 600000`) |

* **Vì sao năm 1 vẫn đúng:** Ở năm đầu tiên, số dư đầu năm đúng bằng tiền gốc ban đầu `principal` (`10000000`), nên `principal * rate // 100` trùng với lãi năm thứ 1 (`600000`), cho kết quả `10600000`. Từ năm thứ 2 trở đi, phần ghép vẫn cộng thêm `principal * rate // 100` thay vì tính lãi trên số dư cuối năm trước (`prev`).

## 2. Phần ghép đúng

* **Viết lại phần ghép theo quy định lãi kép (dùng số nguyên):**

  ```python
  prev = balance_after(principal, rate, years - 1)
  return prev + prev * rate // 100
  ```
* **Kiểm tra lại với `balance_after(10000000, 6, 3)`:**
  * Năm 0: `10000000`
  * Năm 1: `10000000 + 10000000 * 6 // 100 = 10600000`
  * Năm 2: `10600000 + 10600000 * 6 // 100 = 10600000 + 636000 = 11236000`
  * Năm 3: `11236000 + 11236000 * 6 // 100 = 11236000 + 674160 = 11910160` (khớp với `11910160`).

## 3. `years = 0` và cơ sở đúng

* **Với `years = 0` ở mã hiện tại:** Điều kiện `if years == 1:` sai, hàm gọi tiếp `balance_after(principal, rate, -1)`, sau đó `-2`, `-3`... đi mãi về phía số âm và không bao giờ gặp cơ sở `years == 1`, gây `RecursionError`.
* **Sửa trường hợp cơ sở:** Đặt điều kiện dừng tại đầu vào hợp lệ nhỏ nhất `years == 0` (hoặc `years <= 0`):

  ```python
  if years <= 0:
      return principal
  ```

## 4. Chạy tay `history(10000000, 6, 2)`

* **Tầng trả về `None` và vì sao:** Tầng gọi `history(10000000, 6, 1)` trả về `None` (tầng `years = 0` trả về list `[10000000]`, sau đó tầng `years = 1` thực hiện `[10000000].append(...)` — phương thức `list.append()` sửa list tại chỗ và trả về `None`, rồi `return` giá trị `None` này lên tầng trên).
* **Tầng gây `AttributeError`:** Tầng `years = 2` gây `AttributeError: 'NoneType' object has no attribute 'append'` khi gọi `.append(...)` trên kết quả `None` trả về từ `history(10000000, 6, 1)`.

## 5. `history` sau khi sửa; số lời gọi

* **Cách sửa trả về list đúng:**

  ```python
  def history(principal, rate, years):
      if years <= 0:
          return [principal]
      prev_list = history(principal, rate, years - 1)
      next_balance = prev_list[-1] + prev_list[-1] * rate // 100
      return prev_list + [next_balance]
  ```
* **Số lời gọi:** Nếu gọi lại `balance_after` ở mỗi tầng của `history` với `years = n`, tổng số lời gọi là bậc hai $\Theta(n^2)$ (khoảng $\frac{n(n+1)}{2}$ lời gọi cho `balance_after` cộng với $n + 1$ lời gọi `history`). Bằng cách lấy số dư năm trước từ phần tử cuối của danh sách lịch sử (`prev_list[-1]`), hàm chỉ cần $n + 1$ lời gọi `history` ($n$ lời gọi đệ quy) mà không cần gọi lại `balance_after`.

## 6. Làm tròn từng năm và làm tròn ở cuối

* **Vì sao phải làm tròn xuống từng năm:** Theo quy định lãi kép của ngân hàng, tiền lãi được làm tròn xuống tới đồng và nhập gốc ngay cuối mỗi năm để tính lãi cho năm kế tiếp; làm tròn trễ ở cuối bỏ qua bước làm tròn trung gian nên sai lệch khi phần lẻ tích lũy.
* **Ví dụ cho kết quả khác nhau:**

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
| --- | --- | --- | --- | --- |
| `999` | `7%` | `2` | `1142` *(Năm 1: `999 + 69 = 1068`; Năm 2: `1068 + 74 = 1142`)* | `1143` *(Tính gộp $999 \times (107/100)^2 = 1143.7569 \rightarrow$ làm tròn xuống `1143`)* |