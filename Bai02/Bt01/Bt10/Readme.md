# BÀI THỰC HÀNH 10 - REACT NATIVE

## 1. Thông tin bài tập

- Họ và tên: Huy Trần
- Lớp: CD-CNTT18A
- Môn học: React Native
- Tên ứng dụng: ShoppingApp
- Nền tảng: Expo Snack

## 2. Link ứng dụng Expo

- ShoppingApp: https://snack.expo.dev/@huy228/shoppingapp

## 3. Mục tiêu

- Xây dựng ứng dụng mua sắm nhiều màn hình.
- Hiển thị danh sách ít nhất 8 sản phẩm.
- Xem chi tiết sản phẩm.
- Thêm sản phẩm vào giỏ hàng.
- Tăng, giảm và xóa sản phẩm.
- Tính tổng số lượng và tổng tiền.
- Sử dụng Redux quản lý giỏ hàng.
- Thanh toán giả lập và hiển thị thông báo thành công.

## 4. Các component

- ProductCard: Hiển thị sản phẩm.
- ProductDetail: Hiển thị chi tiết sản phẩm.
- CartItem: Hiển thị sản phẩm trong giỏ hàng.
- CartBadge: Hiển thị số lượng trên biểu tượng giỏ hàng.
- CartSummary: Hiển thị tổng số lượng, tổng tiền và nút thanh toán.

## 5. Redux

- cartSlice.js: Quản lý dữ liệu giỏ hàng.
- store.js: Tạo Redux Store.
- react-redux: Kết nối Redux với React Native.
- Redux Toolkit: Quản lý trạng thái chung.

## 6. Hình ảnh giao diện

### Danh sách sản phẩm
![Danh sách sản phẩm](images/sanpham.png)

### Chi tiết sản phẩm
![Chi tiết sản phẩm](images/chitiet.png)

### Giỏ hàng
![Giỏ hàng](images/giohang.png)

### Tăng giảm số lượng
![Tăng giảm số lượng](images/soluong.png)

### Tổng tiền
![Tổng tiền](images/tongtien.png)

### Thanh toán thành công
![Thanh toán thành công](images/thanhcong.png)

## 7. Kết luận

Ứng dụng ShoppingApp sử dụng React Native và Redux Toolkit để quản lý giỏ hàng. Người dùng có thể xem sản phẩm, xem chi tiết, thêm vào giỏ, tăng giảm số lượng, xóa sản phẩm, tính tổng tiền và thanh toán giả lập.
