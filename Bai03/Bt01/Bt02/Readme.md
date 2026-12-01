# BÀI THỰC HÀNH 03 - REACT NATIVE

## 1. Thông tin bài tập

- Họ và tên: Huy Trần
- Lớp: CD-CNTT18A
- Môn học: React Native
- Tên ứng dụng: ClipboardApp

## 2. Link ứng dụng Expo

- ClipboardApp: https://snack.expo.dev/@huy228/clipboardapp

## 3. Mục tiêu bài tập

- Tạo ô nhập nội dung văn bản.
- Thiết kế các nút Sao chép, Dán và Xóa.
- Hiển thị nội dung được dán từ Clipboard.
- Tự động ẩn bàn phím sau khi thực hiện sao chép.
- Hiển thị số ký tự của nội dung đang nhập.
- Kiểm tra trường hợp người dùng chưa nhập nội dung.
- Tách giao diện thành các Component riêng biệt.

## 4. Cấu trúc ứng dụng

```text
ClipboardApp
├── App.js
└── components
    ├── Header.js
    ├── TextInputBox.js
    ├── ClipboardButtons.js
    └── ResultBox.js
```

## 5. Các Component sử dụng

- **Header.js:** Hiển thị tiêu đề ứng dụng.
- **TextInputBox.js:** Tạo ô nhập văn bản và đếm ký tự.
- **ClipboardButtons.js:** Xử lý Sao chép, Dán và Xóa.
- **ResultBox.js:** Hiển thị thông báo và nội dung được dán.
- **App.js:** Kết nối các Component và quản lý trạng thái bằng useState.

## 6. Thư viện sử dụng

- React Native
- Expo Snack
- expo-clipboard

## 7. Kết quả thực hiện

### 7.1. Giao diện chính

![Giao diện chính](images/giaodien.png)

### 7.2. Nhập nội dung và đếm ký tự

![Nhập nội dung](images/nhap.png)

### 7.3. Sao chép nội dung

![Sao chép](images/saochep.png)

### 7.4. Dán nội dung Clipboard

![Dán nội dung](images/dan.png)

### 7.5. Xóa nội dung

![Xóa nội dung](images/xoa.png)

### 7.6. Kiểm tra nội dung trống

![Kiểm tra](images/kiemtra.png)

## 8. Tổng kết

Qua bài thực hành, em đã xây dựng ứng dụng ClipboardApp bằng React Native và Expo Snack. Ứng dụng cho phép nhập văn bản, sao chép, dán, xóa nội dung, đếm ký tự và kiểm tra trường hợp chưa nhập nội dung.

Bài tập giúp em hiểu cách sử dụng Component, Props, useState, expo-clipboard và xử lý sự kiện trong React Native.
