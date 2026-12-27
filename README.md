# ⚡ THANHDEV HUB | Bio & Live Web Showcase

> Trang Bio cá nhân kết hợp trình giới thiệu các dự án **Live Web Showcase (GitHub Pages)** của **Nguyễn Trung Thành (ThanhDev Hub)**. Giao diện tinh gọn 2 cột, nền Matrix tối ưu GPU, hiệu ứng 3D Tilt mượt mà và tương thích hoàn hảo trên cả điện thoại lẫn máy tính.

![Author](https://img.shields.io/badge/Author-NGUYEN%20TRUNG%20THANH-00ff41?style=for-the-badge&logo=github&logoColor=black)
![Brand](https://img.shields.io/badge/Hub-ThanhDev%20Hub-059669?style=for-the-badge)
![Responsive](https://img.shields.io/badge/UI-Responsive%20Mobile%20%26%20PC-0284c7?style=for-the-badge)
![Performance](https://img.shields.io/badge/Matrix-60%20%7C%20120%20%7C%20144%20%7C%20MAX%20FPS-f59e0b?style=for-the-badge)

---

## ✨ Tính Năng Nổi Bật

### 1. 🚪 Màn Hình Chờ (Preloader & Intro Gate)
- Thanh tiến trình tải giao diện mượt mà kèm hiệu ứng chuyển cảnh vào trang chính.
- Hỗ trợ nhấn nút **Bắt đầu vào Web** hoặc phím **`Enter`** để truy cập nhanh.

### 2. 🪪 Profile Card 3D Hiện Đại
- **Hiệu ứng 3D Tilt** phản hồi theo chuyển động chuột trên máy tính.
- **Avatar 2 mặt tự lật** giữa ảnh cá nhân (`anh.jpg`) và logo thương hiệu (`logo.jpg`).
- **Typing Effect** hiển thị vai trò/giới thiệu bản thân tự động.
- **Thông tin thời gian thực:** Đồng hồ số, định vị Cần Thơ và thời tiết trực tiếp qua API **Open-Meteo**.
- **Tiện ích nhanh:** Quét mã QR Profile, Copy đường dẫn, chuyển đổi ngôn ngữ **VI / EN**, và đổi giao diện **Dark Matrix / Light Emerald**.
- **Liên kết mạng xã hội:** Facebook, Threads, Instagram, TikTok, GitHub.

### 3. 🌐 Live Web Showcase (GitHub Pages)
- Tự động quét và đồng bộ danh sách các trang web đang chạy **GitHub Pages** từ tài khoản GitHub (`Nguyentrungthanhctut`).
- Bố trí dạng lưới thẻ trực quan kèm mô tả ngắn, đường dẫn và nút **Truy cập** nhanh.
- Hỗ trợ nút **Sync** để làm mới danh sách bất cứ lúc nào.

### 4. 🎵 Trình Phát Nhạc & Audio Visualizer
- Tích hợp danh sách phát nhạc cục bộ (`nhac.mp3` → `nhac6.mp3`) kèm thanh sóng nhạc (**Web Audio API Visualizer**).
- Hỗ trợ đầy đủ: **Phát / Tạm dừng** (hoặc phím `Space`), chuyển bài Trước/Sau, **Ngẫu nhiên (Shuffle)**, **Lặp lại (Loop)**, thanh tua và chỉnh âm lượng.

### 5. ⚙️ Hiệu Năng Cao & Tối Ưu Đa Thiết Bị
- Nền **Matrix Rain** tối ưu hóa trên `<canvas>` hỗ trợ bấm đổi giới hạn tốc độ khung hình (**`60` / `120` / `144` / `MAX FPS`**).
- Thanh trạng thái tự động nhận diện loại thiết bị (`Desktop` / `Mobile`) và trình duyệt đang sử dụng.
- Bố cục **2 cột** tự động chuyển thành **1 cột** gọn gàng trên màn hình điện thoại.

---

## 🛠️ Công Nghệ Sử Dụng

- **HTML5 / CSS3** – Bố cục Grid Responsive, Glassmorphism, 3D Transform & Animations.
- **JavaScript (Vanilla ES6+)** – Xử lý hiệu ứng Matrix Canvas, 3D Tilt, Audio Visualizer, Preloader, Đa ngôn ngữ và Theme.
- **GitHub REST API** – Tự động lấy danh sách repository và các trang GitHub Pages live.
- **Open-Meteo API** – Cập nhật nhiệt độ và thời tiết thực tế tại Cần Thơ.
- **QR Server API** – Tạo mã QR chia sẻ đường dẫn trang web.
- **Font Awesome 6** – Hệ thống biểu tượng giao diện.

---

## 📂 Cấu Trúc Thư Mục

```text
thanhdev-hub/
├── index.html      # Mã nguồn chính (HTML, CSS, JS)
├── anh.jpg         # Ảnh đại diện cá nhân
├── logo.jpg        # Logo ThanhDev Hub & Favicon
├── nhac.mp3        # File nhạc nền mặc định (có thể thêm nhac2..nhac6.mp3)
└── README.md       # Tài liệu giới thiệu dự án
