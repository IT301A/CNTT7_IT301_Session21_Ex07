# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2
- Với bộ 2 (`[480]`, `budget = 960`), `brute` hiện tại trả về **`(0, 0)`**.
- **Chạy tay hai vòng lặp:** `i = 0`, vòng trong `range(i, len(prices))` là `range(0, 1)` nên `j = 0`. `prices[0] + prices[0] = 480 + 480 = 960 == budget` -> trả `(0, 0)`.
- **Dòng sai:** `for j in range(i, len(prices)):` (ghép một dịch vụ với chính nó).
- **Vì sao bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai:** Bản đối chiếu đóng vai trò "chuẩn vàng" (oracle). Nếu nó sai, nó sẽ **đánh trượt hàm đúng** (như `find_hash` bị báo sai ở 4/6 bộ, gây nguy cơ loại nhầm giải pháp đúng) hoặc **cho qua hàm sai** (nhận nhầm kết quả không hợp lệ).

## 2. Bộ 5: hai cặp đúng
- Với `prices = [400, 100, 500, 200]`, `budget = 600`:
  - `brute` trả **`(0, 3)`** (`400 + 200 = 600`).
  - `find_hash` trả **`(1, 2)`** (`100 + 500 = 600`).
- **Cả hai đều đúng** vì đều là hai chỉ số phân biệt có tổng bằng `600`.
- **Dòng làm `find_hash` bị báo sai:** `return result == brute(prices, budget)` trong `is_valid`, vì so sánh bằng `==` bắt buộc phải khớp đúng một cặp duy nhất của `brute`, bác bỏ mọi cặp hợp lệ khác.

## 3. Ba điều kiện của một cặp hợp lệ

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| 1. Chỉ số nằm trong biên: `0 <= i` và `j < len(prices)` | `(1, 4)` trên list dài 4, hoặc `(-1, 1)` |
| 2. Thứ tự chặt (hai dịch vụ khác nhau): `i < j` | `(0, 0)` (ghép chính nó) hoặc `(3, 0)` (đảo ngược thứ tự) |
| 3. Tổng đúng ngân sách: `prices[i] + prices[j] == budget` | `(0, 1)` có tổng `400 + 100 = 500 != 600` |

## 4. Trường hợp không có cặp
- `is_valid` vẫn phải gọi `brute(prices, budget)` để biết **có tồn tại cặp hợp lệ nào hay không** (phân biệt trường hợp không có cặp -> đáp án đúng duy nhất là `None`, với trường hợp có cặp -> `None` là sai).
- Nếu hàm cần kiểm tra trả `(0, 1)` cho list rỗng `[]`, nó bị bắt ở **nhánh kiểm tra điều kiện biên / chỉ số** (`0 <= i < j < len(prices)` sai vì `len(prices) == 0`).

## 5. adjacent_only sau khi sửa
- `adjacent_only` chỉ sai ở bộ 6 (`[100, 500, 300, 400]`, `500`), vì cặp đúng `(0, 3)` không đứng kề nhau.
- **Vì sao qua được bộ 4 và bộ 5:** Ở bộ 4 (`[150, 320, 480, 250, 600, 410]`, `730`), cặp `(2, 3)` (`480 + 250 = 730`) đứng kề nhau; ở bộ 5 (`[400, 100, 500, 200]`, `600`), cặp `(1, 2)` (`100 + 500 = 600`) đứng kề nhau.
- **Nếu bỏ bộ 6:** `adjacent_only` sẽ vượt qua mọi bộ trong danh sách và bị tưởng nhầm là hàm đúng (mất khả năng phát hiện lỗi không xét cặp xa nhau).

## 6. Hai bộ dữ liệu bổ sung
- Bắt hàm trả thứ tự ngược `(j, i)`: `([100, 400], 500)` (nếu hàm đúng trả `(0, 1)` thì hàm đảo sẽ trả `(1, 0)` -> bị `is_valid` loại).
- Bắt hàm ghép một giá với chính nó: `([300], 600)` (đáp án đúng là `None`, hàm lỗi dễ trả `(0, 0)` -> bị `is_valid` loại).

## 7. Chi phí của bộ đối chiếu
- Với `m` bộ, mỗi bộ `n` giá: `brute` tốn $O(n^2)$ mỗi bộ, nên `cross_check` tốn $O(m \cdot n^2)$ (chưa kể chi phí kiểm tra/đối chiếu).
- Chỉ dùng dữ liệu nhỏ vì mục tiêu của bộ đối chiếu là kiểm tra tính đúng đắn trên