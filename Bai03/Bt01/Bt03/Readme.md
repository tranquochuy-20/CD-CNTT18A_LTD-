# BÀI THỰC HÀNH 03 - REACT NATIVE

## 1. Thông tin bài tập

- Họ và tên: Huy Trần
- Lớp: CD-CNTT18A
- Môn học: React Native
- Tên ứng dụng: ScreenApp

## 2. Link ứng dụng Expo

- ScreenApp: https://snack.expo.dev/@huy228/screenapp

## 3. Mục tiêu bài tập

- Hiển thị chiều rộng và chiều cao vùng hiển thị.
- Xác định giao diện đang ở chế độ ngang hay dọc.
- Thiết kế danh sách gồm sáu thẻ sản phẩm.
- Hiển thị một cột khi vùng hiển thị hẹp và hai hoặc ba cột khi vùng hiển thị rộng.
- Tự động cập nhật giao diện khi kích thước cửa sổ thay đổi.
- Tách mỗi thẻ sản phẩm thành một Component riêng.

## 4. Cấu trúc ứng dụng

```text
ScreenApp
├── App.js
└── components
    ├── Header.js
    ├── ProductCard.js
    └── ProductList.js
```

## 5. Các Component sử dụng

- **Header.js:** Hiển thị tiêu đề ứng dụng.
- **ProductCard.js:** Hiển thị thông tin từng sản phẩm.
- **ProductList.js:** Hiển thị danh sách sản phẩm và bố trí số cột.
- **App.js:** Lấy kích thước màn hình, xác định hướng màn hình, số cột và quản lý danh sách sản phẩm.

## 6. Nội dung thực hiện

- Sử dụng `useWindowDimensions()` để lấy chiều rộng và chiều cao.
- Sử dụng chiều rộng và chiều cao để xác định hướng màn hình.
- Hiển thị 6 sản phẩm.
- Sử dụng 1 cột khi màn hình hẹp.
- Sử dụng 2 cột khi màn hình rộng từ 600 px.
- Sử dụng 3 cột khi màn hình rộng từ 900 px.
- Tự động cập nhật giao diện khi thay đổi kích thước cửa sổ.

## 7. Kết quả thực hiện

### 7.1. Giao diện màn hình hẹp

![Màn hình hẹp](images/1cot.png)

### 7.2. Giao diện màn hình 2 cột

![Màn hình 2 cột](images/2cot.png)

### 7.3. Giao diện màn hình 3 cột

![Màn hình 3 cột](images/3cot.png)

### 7.4. Thông tin chiều rộng và chiều cao

![Thông tin màn hình](images/thongtin.png)

### 7.5. Giao diện chế độ ngang

![Chế độ ngang](images/ngang.png)

## 8. Tổng kết

Qua bài thực hành, em đã xây dựng ứng dụng ScreenApp bằng React Native và Expo Snack. Ứng dụng hiển thị kích thước màn hình, xác định hướng màn hình và hiển thị danh sách 6 sản phẩm theo số cột phù hợp.

Bài tập giúp em hiểu cách sử dụng useWindowDimensions, Component, Props và thiết kế giao diện thích ứng với kích thước màn hình.
