# BÀI THỰC HÀNH 05 - DEVICE STATE APP

## 1. Thông tin sinh viên

- Họ và tên: Trần Quốc Huy
- Lớp: CD-CNTT18A
- Môn học: React Native
- Tên ứng dụng: DeviceStateApp

## 2. Link ứng dụng Expo

- Expo Snack: https://snack.expo.dev/@huy228/devicestateapp

## 3. Chức năng ứng dụng

- Hiển thị trạng thái hoạt động của ứng dụng.
- Theo dõi trạng thái kết nối mạng.
- Hiển thị loại kết nối mạng.
- Sử dụng màu xanh khi có mạng và màu đỏ khi mất mạng.
- Ghi nhận thời điểm ứng dụng chuyển sang Background và Foreground.
- Hiển thị lịch sử 5 sự kiện gần nhất.
- Tự động cập nhật trạng thái và hủy listener khi component bị unmount.

## 4. Các component

- AppStateCard.js: Hiển thị trạng thái ứng dụng.
- NetworkCard.js: Hiển thị trạng thái kết nối mạng.
- EventHistory.js: Hiển thị lịch sử sự kiện.
- App.js: Quản lý trạng thái và các listener.

## 5. Hình ảnh minh chứng

Các hình ảnh được lưu trong thư mục images:

- giaodien.png
- ketnoimang.png
- background.png
- lichsu.png

## 6. Kết luận

Đã hoàn thành ứng dụng DeviceStateApp bằng React Native, sử dụng AppState và Expo Network để theo dõi trạng thái ứng dụng và kết nối mạng.
