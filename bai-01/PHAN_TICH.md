# Phân tích lỗi: điểm thưởng chuỗi ngày điểm danh

## 1. Ba câu hỏi kiểm tra cho streak_points (mã hiện tại)

| Câu hỏi | Trả lời | Đúng / Sai | Dòng lệnh |
|---|---|---|---|
| 1. Cơ sở trả đúng chưa? | Sai: đặt cơ sở ở `n == 1` lại trả về `0` (đúng ra 1 ngày là 100 điểm) và bỏ sót đầu vào hợp lệ nhỏ nhất là `n = 0` | Sai | `if n == 1: return 0` (dòng 7-8) |
| 2. Phần ghép đúng chưa? | Sai: cộng `+ n` thay vì `+ 100 * n` theo quy định ngày thứ k được 100 * k điểm | Sai | `return streak_points(n - 1) + n` (dòng 9) |
| 3. Có tiến về cơ sở không? | Sai với `n = 0`: khi `n >= 1` thì giảm dần về 1, nhưng khi `n = 0` thì gọi tiếp `-1, -2, ...` đi xa dần khỏi 1 | Sai | `if n == 1:` và `streak_points(n - 1)` (dòng 7, 9) |

## 2. Chạy tay streak_points(3)

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| streak_points(3) | streak_points(2) | 2 + 3 = 5 |
| streak_points(2) | streak_points(1) | 0 + 2 = 2 |
| streak_points(1) | (gặp cơ sở n == 1, không gọi tiếp) | 0 |

Vì sao ra 5: vì khi xuống tới `streak_points(1)` hàm trả về `0` thay vì `100`, lúc quay ngược lên lại chỉ cộng `+ 2` và `+ 3` (thay vì `+ 200` và `+ 300`), nên tổng thành `0 + 2 + 3 = 5`.

## 3. streak_points(0) và cách sửa trường hợp cơ sở

- Với `streak_points(0)`, vì `0 == 1` sai nên hàm gọi tiếp `streak_points(-1)`, rồi `streak_points(-2)`, `streak_points(-3)`...
- Không bao giờ gặp trường hợp cơ sở vì cơ sở đang kiểm tra `n == 1`, mà bắt đầu từ `0` mỗi lần trừ đi 1 thì `n` càng lúc càng âm nên không bao giờ quay lên bằng `1` được, dẫn đến chạy mãi tới khi Python báo `RecursionError`.
- Sửa trường hợp cơ sở thành `if n <= 0: return 0` (hoặc `if n == 0: return 0`) để bao phủ đầu vào hợp lệ nhỏ nhất là chuỗi 0 ngày được 0 điểm.

## 4. Phần ghép đúng

Phần ghép `+ n` sai với quy định ở chỗ: mỗi ngày thứ k người dùng được `100 * k` điểm chứ không phải `k` điểm, nên cộng `+ n` làm điểm bị giảm đi 100 lần.

Viết lại phần ghép:
```python
return streak_points(n - 1) + 100 * n
```

## 5. Ba câu hỏi kiểm tra cho count_digits

1. Cơ sở trả đúng chưa? Sai (dòng 14-15: `if n < 10: return 0`). Số có một chữ số như `7` phải có 1 chữ số, trả về `0` khiến mọi kết quả đều bị hụt 1.
2. Phần ghép đúng chưa? Đúng (dòng 16: `return 1 + count_digits(n // 10)`), bỏ chữ số cuối rồi cộng thêm 1 cho chữ số vừa bỏ.
3. Có tiến về cơ sở không? Đúng, vì với số nguyên dương `n >= 10`, mỗi lần chia nguyên `n // 10` thì `n` nhỏ đi ít nhất 10 lần và vẫn dương nên chắc chắn giảm xuống dưới 10.

Số có một chữ số phải trả về `1` (`if n < 10: return 1`).

## 6. Số lần gọi đệ quy và Big-O

- Với chuỗi n ngày (`n >= 0`), từ `streak_points(n)` hàm gọi giảm dần `n - 1, n - 2, ..., 0`, tức là gọi đệ quy **n lần** (tổng cộng tính cả lời gọi đầu tiên là `n + 1` lời gọi).
- Big-O thời gian của `streak_points(n)` là **O(n)** vì mỗi lượt gọi chỉ làm vài phép toán cơ bản O(1).

## 7. Bộ dữ liệu thử

| Hàm | Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| streak_points | 0 | 0 | 0 |
| streak_points | 1 | 100 | 100 |
| streak_points | 7 | 2800 | 2800 |
| count_digits | 1 | 1 | 1 |
| count_digits | 7 | 1 | 1 |
| count_digits | 45000 | 5 | 5 |
