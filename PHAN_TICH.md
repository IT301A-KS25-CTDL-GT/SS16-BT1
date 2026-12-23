# Phân tích lỗi: báo cáo số phép so sánh

## 1. Chạy tay merge_dem hiện tại

Trộn `left = [10, 14, 29]` và `right = [13, 37]`:

| Vòng | Cặp so sánh | Nhánh | dem sau vòng |
|---|---|---|---|
| 1 | `10` vs `13` | `if` (`10 <= 13`) | 1 |
| 2 | `14` vs `13` | `else` (`14 > 13`) | 1 |
| 3 | `14` vs `37` | `if` (`14 <= 37`) | 2 |
| 4 | `29` vs `37` | `if` (`29 <= 37`) | 3 |

- **Mã hiện tại trả về:** `dem = 3` (list `[10, 13, 14, 29, 37]`).
- **Số phép so sánh thực tế:** `4` (vì vòng 2 có so `14` với `13` nhưng đi nhánh `else`).

## 2. Lỗi đặt bộ đếm

- Dòng `dem += 1` bị đặt **bên trong nhánh `if left[i] <= right[j]:`**, nên mọi lần đi vào `else` (khi `right[j]` nhỏ hơn `left[i]`) đều không được đếm.
- **Cách sửa:** Đưa `dem += 1` lên ngay đầu thân vòng `while` (trước `if left[i] <= right[j]:`), chỉ cần 1 dòng là đếm đủ cho cả hai nhánh.

## 3. Cây chia 5 chuyến và các lần trộn bị bỏ sót

Đầu vào: `[290, 250, 310, 250, 275]`

```text
                [290, 250, 310, 250, 275]  (trộn tốn 4)
               /                         \
      [290, 250] (trộn 1)        [310, 250, 275] (trộn 2)  <-- nhánh phải bị bỏ ở mã cũ
       /       \                   /             \
    [290]     [250]             [310]         [250, 275] (trộn 1) <-- bị bỏ ở mã cũ
                                                 /       \
                                              [250]     [275]