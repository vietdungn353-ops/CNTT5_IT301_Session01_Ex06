# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên
- là float
## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước  | Điều kiện batch >= capacity | batch sau |
|------|--------------|-----------------------------|-----------|
| 1    |    1000      |           Đúng              |    500    |

Cách sửa điều kiện:

## 3. Vì sao capacity = 0 làm vòng lặp không dừng
- Khi capacity = 0 khiến điều kiện của while không bao giờ sai, vì không là số tự nhiên bé nhất nên batch sẽ luôn lớn hơn hoặc bằng capacity

Kiểm tra cần thêm trước vòng lặp:
- Cần kiểm tra capacity xem có phải số dương không, nếu không phải báo None
## 4. Số lần chia đôi theo n

| n         | Số lần chia |
|-----------|-------------|
| 1.000     |      1      |
| 10.000    |      5      |
| 100.000   |      8      |
| 1.000.000 |      11     |

## 5. Vì sao là O(log n)
- Vì mỗi lần tính toán sẽ chia 2 số phần tử đc tính
## 6. Ước lượng với 8.000.000 đơn
-Số lần chia: 14