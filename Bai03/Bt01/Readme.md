# BÀI THỰC HÀNH 03 - REACT NATIVE

## 1. Thông tin bài tập

- Họ và tên: Huy Trần
- Lớp: CD-CNTT18A
- Môn học: React Native
- Tên ứng dụng: AllertApp

## 2. Link ứng dụng Expo

- AllertApp: https://snack.expo.dev/@huy228/allertapp

## 3. Mục tiêu bài tập

- Thiết kế giao diện có tiêu đề và ba nút: Lưu thông tin, Xóa dữ liệu, Thoát.
- Khi nhấn Lưu thông tin, hiển thị thông báo thành công.
- Khi nhấn Xóa dữ liệu, hiển thị hộp thoại xác nhận với hai lựa chọn Đồng ý và Hủy bỏ.
- Khi nhấn Thoát, hiển thị hộp thoại xác nhận kết thúc phiên làm việc.
- Hiển thị kết quả lựa chọn của người dùng trên giao diện.
- Tách giao diện thành các Component riêng biệt.

## 4. Cấu trúc ứng dụng

```text
AllertApp
├── App.js
└── components
    ├── Header.js
    ├── SaveButton.js
    ├── DeleteButton.js
    ├── ExitButton.js
    ├── ResultBox.js
    └── Dialog.js
```

## 5. Các Component sử dụng

- **Header.js:** Hiển thị tiêu đề ứng dụng và nội dung giới thiệu.
- **SaveButton.js:** Xử lý nút Lưu thông tin và hiển thị thông báo thành công.
- **DeleteButton.js:** Xử lý nút Xóa dữ liệu và hộp thoại xác nhận.
- **ExitButton.js:** Xử lý nút Thoát và hộp thoại xác nhận.
- **ResultBox.js:** Hiển thị kết quả lựa chọn của người dùng.
- **Dialog.js:** Tạo hộp thoại tùy chỉnh bằng Modal của React Native.
- **App.js:** Kết nối các Component và quản lý trạng thái kết quả bằng useState.

## 6. Kết quả thực hiện

### 6.1. Giao diện chính

![Giao diện chính](images/giaodien.png)

### 6.2. Thông báo lưu thông tin

![Thông báo lưu](images/luu.png)

### 6.3. Hộp thoại xóa dữ liệu

![Hộp thoại xóa](images/xoa.png)

### 6.4. Hộp thoại xác nhận thoát

![Hộp thoại thoát](images/thoat.png)

### 6.5. Kết quả lựa chọn

![Kết quả lựa chọn](images/ketqua.png)

## 7. Tổng kết

Qua bài thực hành, em đã xây dựng ứng dụng AllertApp bằng React Native và Expo Snack. Ứng dụng sử dụng các Component riêng để xây dựng giao diện, sử dụng useState để cập nhật kết quả lựa chọn và Modal để tạo các hộp thoại xác nhận.

Bài tập giúp em hiểu cách tổ chức Component, truyền Props, quản lý trạng thái và xử lý sự kiện nhấn nút trong React Native.
