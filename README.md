# ⚡ ThanhDev Hub — Personal Bio & Live Web Showcase

Trang **Bio Profile** cá nhân & **Tổng hợp dự án Web** của **Nguyễn Trung Thành** (Sinh viên Khoa học Máy tính - CTUET), được xây dựng bằng HTML/CSS/JavaScript thuần với hiệu ứng Matrix Rain, thẻ 3D Tilt, trình phát nhạc và bảng thống kê lưu lượng truy cập trực tiếp.

---

## ✨ Tính năng nổi bật

- **Giao diện Cyber Matrix & Glassmorphism**:
  - Màn hình Preloader & Intro Gate (nhấn nút hoặc phím `Enter` để vào).
  - Nền **Matrix Rain** mượt mà với tùy chỉnh bật/tắt và giới hạn FPS (`MAX`, `60`, `120`, `144`).
  - Hỗ trợ chuyển đổi chế độ **Tối / Sáng (Dark / Light Theme)**.
- **Thẻ Profile 3D Interactive**:
  - Hiệu ứng nghiêng 3D theo chuột (trên máy tính) và tự động lật Avatar 2 mặt (`anh.jpg` ↔ `logo.jpg`).
  - Hiển thị **vị trí, thời tiết Cần Thơ** (qua Open-Meteo API), **đồng hồ thời gian thực** và **hiệu ứng chữ gõ (Typing Effect)**.
- **Thống Kê Truy Cập Trực Tiếp (Live Traffic Simulator)**:
  - Đếm số người **đang online** (tự động tăng/giảm theo thời gian thực).
  - Thống kê **Lượt truy cập hôm nay** và **Tổng truy cập** (tự động lưu vào `localStorage`).
  - Biểu đồ sóng **Sparkline (`<canvas>`)** và **Nhật ký kết nối trực tiếp (Live Activity Feed)**.
  - Nút bật/tắt chế độ mô phỏng kết nối ngay trên thẻ Profile hoặc bảng thống kê.
- **Trình phát nhạc (Music Player)**:
  - Hỗ trợ playlist nhiều bài (`nhac.mp3` → `nhac6.mp3`).
  - Đầy đủ chức năng: Play/Pause, Next/Prev, Shuffle, Loop, chỉnh âm lượng, thanh tua nhạc và sóng nhạc giả lập (Visualizer).
- **Live Web Showcase & GitHub Sync**:
  - Tự động quét và hiển thị các dự án triển khai trên **GitHub Pages** của tài khoản `Nguyentrungthanhctut`.
  - Xem nhanh danh sách **Repositories gần đây** qua GitHub API.
- **Menu Tiện Ích Nổi (Floating Utility Menu)**:
  - Đổi ngôn ngữ **Tiếng Việt / English** và tích hợp **Google Translate**.
  - **Tìm trong trang** (tô sáng từ khóa trực tiếp).
  - Tạo lối tắt màn hình chính (PWA/Shortcut), sao chép liên kết, chia sẻ trang, mã QR cá nhân và chế độ toàn màn hình.

---

## 📁 Cấu trúc thư mục

Đặt các file sau cùng một thư mục để trang hoạt động đầy đủ hình ảnh và âm thanh:

```text
ThanhDev-Hub/
├── index.html      # File chính chứa toàn bộ giao diện & logic
├── logo.jpg        # Logo thương hiệu (mặt sau avatar & favicon)
├── anh.jpg         # Ảnh đại diện cá nhân (mặt trước avatar)
├── nhac.mp3        # Bài hát 1 (bắt buộc nếu muốn phát nhạc mặc định)
├── nhac2.mp3       # Bài hát 2 (tùy chọn)
├── nhac3.mp3       # Bài hát 3 (tùy chọn)
├── nhac4.mp3       # Bài hát 4 (tùy chọn)
├── nhac5.mp3       # Bài hát 5 (tùy chọn)
├── nhac6.mp3       # Bài hát 6 (tùy chọn)
└── README.md       # Tài liệu hướng dẫn dự án
