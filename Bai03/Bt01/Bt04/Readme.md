# BÀI THỰC HÀNH 04 - REACT NATIVE

## 1. Thông tin bài tập

- Họ và tên: Trần Quốc Huy
- Lớp: CD-CNTT18A
- Môn học: React Native
- Tên ứng dụng: ProfileApp
- Chức năng: Quản lý hồ sơ sinh viên

## 2. Link ứng dụng Expo

- ProfileApp: https://snack.expo.dev/@huy228/profileapp

## 3. Các chức năng đã thực hiện

- Nhập mã sinh viên, họ tên, lớp, email và sở thích.
- Kiểm tra dữ liệu bắt buộc trước khi lưu.
- Kiểm tra định dạng email.
- Lưu dữ liệu bằng AsyncStorage.
- Tự động đọc dữ liệu khi mở lại ứng dụng.
- Cập nhật thông tin sinh viên.
- Xóa hồ sơ có hộp thoại xác nhận.

## 4. Cấu trúc chương trình

- App.js: Xử lý dữ liệu và AsyncStorage.
- components/ProfileForm.js: Form nhập thông tin.
- components/ProfileCard.js: Hiển thị hồ sơ sinh viên.
- images: Hình ảnh minh chứng ứng dụng.

## 5. Hình ảnh minh chứng

### Ảnh 1: Giao diện nhập hồ sơ
![Giao diện nhập hồ sơ](images/01-form.png)

### Ảnh 2: Hồ sơ sinh viên sau khi lưu
![Hồ sơ đã lưu](images/03-profile.png)

### Ảnh 3: Chỉnh sửa hồ sơ
![Chỉnh sửa hồ sơ](images/04-edit.png)

### Ảnh 4: Xác nhận xóa
![Xác nhận xóa](images/05-delete.png)

### Ảnh 5: Hồ sơ sau khi cập nhật
![Hồ sơ cập nhật](images/06-update.png)

## 6. Kết luận

Đã hoàn thành ứng dụng ProfileApp bằng React Native.
Ứng dụng sử dụng AsyncStorage để lưu trữ hồ sơ sinh viên,
hỗ trợ thêm, đọc, cập nhật và xóa thông tin.
