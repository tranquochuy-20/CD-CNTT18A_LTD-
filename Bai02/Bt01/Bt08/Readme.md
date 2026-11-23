# BÀI THỰC HÀNH 08 - REACT NATIVE

## 1. Thông tin ứng dụng

- Tên ứng dụng: TravellingApp
- Họ và tên: Huy Trần
- Chủ đề: Ứng dụng khám phá du lịch
- Nền tảng: Expo Snack

## 2. Link ứng dụng Expo

- TravellingApp: https://snack.expo.dev/@huy228/travellingapp

## 3. Cấu trúc thư mục

```text
TravellingApp/
├── App.js
├── package.json
└── components/
    ├── TravelHeader.js
    ├── DestinationCard.js
    ├── CategoryList.js
    ├── FavoriteCard.js
    └── ProfileInfo.js
```

## 4. Nội dung các màn hình và component

### 4.1. HomeScreen

- Hiển thị banner giới thiệu du lịch.
- Hiển thị danh sách ít nhất 6 địa điểm du lịch.
- Hiển thị hình ảnh và tên địa điểm.
- Hiển thị danh mục du lịch.
- Cho phép nhấn vào địa điểm để xem chi tiết.

### 4.2. FavoriteScreen

- Hiển thị danh sách địa điểm yêu thích.
- Cho phép thêm địa điểm vào yêu thích.
- Cho phép bỏ địa điểm khỏi danh sách yêu thích.
- Nhấn vào địa điểm để xem thông tin chi tiết.

### 4.3. ProfileScreen

- Hiển thị thông tin cá nhân sinh viên.
- Hiển thị họ và tên.
- Hiển thị lớp học.
- Hiển thị thông tin ứng dụng.

### 4.4. DetailScreen

- Hiển thị hình ảnh địa điểm du lịch.
- Hiển thị tên địa điểm.
- Hiển thị vị trí.
- Hiển thị thông tin giới thiệu địa điểm.

### 4.5. TravelHeader

- Hiển thị tên ứng dụng TravellingApp.
- Hiển thị tiêu đề khám phá du lịch.
- Thiết kế giao diện Header.

### 4.6. DestinationCard

- Hiển thị hình ảnh địa điểm.
- Hiển thị tên địa điểm.
- Hiển thị vị trí.
- Có chức năng thêm hoặc bỏ yêu thích.
- Sử dụng Props để truyền dữ liệu.

### 4.7. CategoryList

- Hiển thị danh mục du lịch.
- Bao gồm Biển, Núi, Thành phố và Thiên nhiên.
- Sử dụng Flexbox để bố trí giao diện.

### 4.8. FavoriteCard

- Hiển thị địa điểm đã yêu thích.
- Hiển thị hình ảnh và tên địa điểm.
- Cho phép xem chi tiết địa điểm.

### 4.9. ProfileInfo

- Hiển thị thông tin cá nhân.
- Hiển thị họ và tên sinh viên.
- Hiển thị lớp học và trường học.

### 4.10. Drawer Navigation

- Giới thiệu ứng dụng.
- Cài đặt.
- Liên hệ.

## 5. Công nghệ sử dụng

- React Native
- Expo Snack
- React Navigation
- Tab Navigation
- Drawer Navigation
- Stack Navigation
- FlatList
- View, Text, Image
- ScrollView
- Pressable
- StyleSheet
- Props
- useState
- Flexbox

## 6. Hình ảnh giao diện

### 6.1. Giao diện trang chủ

![Trang chủ](images/home.png)

### 6.2. Danh sách địa điểm du lịch

![Địa điểm du lịch](images/destinations.png)

### 6.3. Giao diện yêu thích

![Yêu thích](images/favorite.png)

### 6.4. Giao diện cá nhân

![Cá nhân](images/profile.png)

### 6.5. Giao diện chi tiết địa điểm

![Chi tiết](images/detail.png)

### 6.6. Giao diện Drawer Navigation

![Drawer](images/drawer.png)

## 7. Kết luận

Hoàn thành bài thực hành xây dựng ứng dụng TravellingApp bằng React Native.

Đã biết cách xây dựng ứng dụng nhiều màn hình, sử dụng Tab Navigation, Drawer Navigation và Stack Navigation, tạo các Component, truyền dữ liệu bằng Props, sử dụng FlatList và quản lý trạng thái bằng useState.

Ứng dụng thực hiện được các chức năng hiển thị địa điểm du lịch, xem chi tiết địa điểm, quản lý danh sách yêu thích và hiển thị thông tin cá nhân.
