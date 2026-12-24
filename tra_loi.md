# Trả lời bài tập N4

## 1. Bề rộng và chiều cao của ba thẻ số liệu

### Ở màn hình điện thoại (390 px)
* **Thẻ 1 (126 loài cá nước ngọt):** rộng `171 px`, cao `109.2 px` (hàng 1).
* **Thẻ 2 (2 lần cho cá ăn mỗi ngày):** rộng `171 px`, cao `109.2 px` (hàng 1).
* **Thẻ 3 (1 bể chạm tay):** rộng `358 px`, cao `86.8 px` (xuống hàng 2).

### Ở màn hình máy tính (1280 px)
* **Cả ba thẻ (nằm cùng một hàng):** mỗi thẻ rộng `405.3 px`, cao `86.8 px`.

## 2. Vì sao hai thẻ cùng hàng cao bằng nhau mà không cần đặt `height`?

Vì `.stats` sử dụng `display: flex` với hướng hàng ngang mặc định (`flex-direction: row`), nên thuộc tính `align-items` mặc định sẽ là `stretch`. Thuộc tính này tự động kéo giãn chiều cao của tất cả các thẻ nằm trong **cùng một hàng** bằng với chiều cao của thẻ cao nhất hàng đó.

Cụ thể ở màn hình `390 px`, chữ ở thẻ 2 xuống 2 dòng làm thẻ này cao `109.2 px`, kéo thẻ 1 cùng hàng giãn theo lên `109.2 px` mà không cần khai báo `height`. Thẻ 3 xuống hàng riêng nên giữ nguyên chiều cao tự nhiên `86.8 px`.