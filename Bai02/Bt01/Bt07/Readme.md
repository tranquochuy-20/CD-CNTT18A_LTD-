# BÀI THỰC HÀNH 07 - REACT NATIVE

## 1. Thông tin ứng dụng

- Tên ứng dụng: BookingApp
- Họ và tên: Huy Trần
- Chủ đề: Ứng dụng đặt lịch dịch vụ
- Nền tảng: Expo Snack

## 2. Link ứng dụng Expo

- BookingApp: https://snack.expo.dev/@huy228/bookingapp

## 3. Cấu trúc thư mục

```text
BookingApp/
├── App.js
├── package.json
├── components/
│   ├── ServiceCard.js
│   ├── DateSelector.js
│   ├── TimeSlot.js
│   └── BookingSummary.js
└── screens/
    ├── HomeScreen.js
    ├── ServiceDetailScreen.js
    ├── BookingScreen.js
    └── ConfirmationScreen.js
```

## 4. Nội dung các màn hình và component

### 4.1. HomeScreen

- Hiển thị banner giới thiệu ứng dụng.
- Hiển thị danh sách các dịch vụ.
- Mỗi dịch vụ có hình ảnh, tên, thời lượng và giá.
- Cho phép nhấn vào dịch vụ để xem chi tiết.

### 4.2. ServiceDetailScreen

- Hiển thị hình ảnh dịch vụ.
- Hiển thị tên và thông tin dịch vụ.
- Hiển thị thời lượng thực hiện.
- Hiển thị giá dịch vụ.
- Có nút đặt lịch ngay.

### 4.3. BookingScreen

- Nhập tên khách hàng bằng TextInput.
- Chọn ngày đặt lịch.
- Chọn giờ đặt lịch.
- Kiểm tra thông tin trước khi xác nhận.
- Có chức năng quay lại thay đổi lịch hẹn.

### 4.4. ConfirmationScreen

- Hiển thị thông báo đặt lịch thành công.
- Hiển thị tên khách hàng.
- Hiển thị dịch vụ đã chọn.
- Hiển thị ngày và giờ đặt lịch.
- Hiển thị tổng tiền.
- Có nút thay đổi lịch hẹn và quay về trang chủ.

### 4.5. ServiceCard

- Hiển thị hình ảnh dịch vụ.
- Hiển thị tên dịch vụ.
- Hiển thị thời lượng.
- Hiển thị giá tiền.
- Sử dụng Props để truyền dữ liệu.

### 4.6. DateSelector

- Hiển thị danh sách 7 ngày tiếp theo.
- Cho phép chọn ngày đặt lịch.
- Ngày được chọn có màu sắc khác biệt.
- Sử dụng useState để cập nhật ngày.

### 4.7. TimeSlot

- Hiển thị các khung giờ đặt lịch.
- Cho phép chọn giờ phù hợp.
- Giờ được chọn có màu sắc khác biệt.

### 4.8. BookingSummary

- Hiển thị thông tin khách hàng.
- Hiển thị dịch vụ đã chọn.
- Hiển thị ngày và giờ hẹn.
- Hiển thị tổng tiền đặt lịch.

## 5. Công nghệ sử dụng

- React Native
- Expo Snack
- React Navigation
- Stack Navigation
- View, Text, Image
- ScrollView
- Pressable
- TextInput
- StyleSheet
- Props
- useState
- useEffect
- Truyền tham số giữa các màn hình.

## 6. Hình ảnh giao diện

### 6.1. Giao diện trang chủ

![HomeScreen](images/01_HomeScreen.png)

### 6.2. Chi tiết dịch vụ

![ServiceDetailScreen](images/02_ServiceDetail.png)

### 6.3. Giao diện đặt lịch

![BookingScreen](images/03_BookingScreen.png)

### 6.4. Chọn ngày và giờ

![DateTime](images/04_DateTime.png)

### 6.5. Giao diện xác nhận đặt lịch

![ConfirmationScreen](images/05_Confirmation.png)

### 6.6. Các Component

![Components](images/06_Components.png)

### 6.7. Stack Navigation

![Navigation](images/07_Navigation.png)

## 7. Kết luận

Hoàn thành bài thực hành xây dựng ứng dụng BookingApp bằng React Native.

Đã biết cách xây dựng ứng dụng nhiều màn hình, sử dụng Stack Navigation, tạo các component, truyền dữ liệu bằng Props, sử dụng TextInput và Pressable, quản lý trạng thái bằng useState.

Ứng dụng thực hiện được quy trình đặt lịch dịch vụ từ chọn dịch vụ, xem chi tiết, chọn ngày giờ, nhập thông tin khách hàng đến xác nhận lịch hẹn.
