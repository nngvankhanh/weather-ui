# 🌤️ Weather UI — Thời Tiết & Đồng Hồ Địa Phương

Ứng dụng xem giờ và dự báo thời tiết thời gian thực với phong cách thiết kế lấy cảm hứng từ giao diện **iOS Weather** của Apple: tối giản, tinh tế, sang trọng với hiệu ứng kính mờ (**Glassmorphism**).

Ứng dụng được viết hoàn toàn bằng **HTML/CSS/JavaScript thuần (Zero Dependencies)**, không cần cài đặt hay build phức tạp, tối ưu hóa trải nghiệm mượt mà trên cả máy tính lẫn thiết bị di động.

---

### 🌐 Trải Nghiệm Trực Tiếp (Live Demo)
Ứng dụng đã được triển khai trên Vercel:
👉 **[https://weather-ui-kappa.vercel.app/](https://weather-ui-kappa.vercel.app/)**

---

## ✨ Tính Năng Nổi Bật

### 1. 🕒 Đồng Hồ Thông Minh & Lịch Âm - Dương
- **Hiển thị theo múi giờ địa phương**: Tự động tính toán theo múi giờ thực tế của thành phố đang chọn (`Intl.DateTimeFormat` + `timeZone`), hiển thị rõ nhãn múi giờ (ví dụ `GMT+7`).
- **Co giãn thông minh**: Cỡ chữ giờ tự động co giãn bằng HTML5 Canvas (`measureText`), đảm bảo không bao giờ bị tràn khung hình trên mọi kích thước màn hình.
- **Lịch Âm tiếng Việt chuẩn xác**: Tự động tính can chi, ngày âm lịch và xử lý chuẩn các tháng nhuận (sử dụng lịch `en-u-ca-chinese`).
- **Chế độ 12h / 24h & Toàn màn hình**: Tùy chọn định dạng giờ tiện lợi; tích hợp nút **Fullscreen** biến thiết bị thành đồng hồ treo tường / để bàn cao cấp.

### 2. 🌦️ Dự Báo Thời Tiết Thời Gian Thực (Open-Meteo)
- **Dữ liệu miễn phí & chính xác**: Sử dụng API Open-Meteo chất lượng cao, không cần API key.
- **Thời tiết hiện tại**: Nhiệt độ nét mảnh, mô tả bằng tiếng Việt, nhiệt độ Cao / Thấp trong ngày, cảm giác thực tế (`feels like`), chip AQI, độ ẩm, sức gió.
- **Dự báo 24 giờ tới**: Dải trượt ngang mượt mà, hiển thị xác suất mưa, phân biệt biểu tượng ngày/đêm theo thời gian thực và lồng ghép chính xác các mốc **Bình minh / Hoàng hôn**.
- **Dự báo 7 ngày**: Danh sách dự báo tuần với thanh nhiệt độ gradient màu toàn diện, hiển thị chấm định vị nhiệt độ hiện tại của hôm nay.
- **Tự động làm mới**: Tự động cập nhật dữ liệu mỗi 10 phút; có cơ chế chống race-condition khi người dùng chuyển đổi địa điểm nhanh.

### 3. 🍱 Lưới Thông Tin Tiện Ích Bento (Bento Grid)
- 🧭 **La bàn Gió & La bàn Cảm biến Thiết bị**:
  - La bàn SVG trực quan hiển thị hướng gió thổi, tốc độ gió và gió giật (`wind gusts`).
  - Hỗ trợ chế độ **"La bàn thật"** trên điện thoại: dùng `DeviceOrientation API` xoay mặt la bàn theo hướng cầm máy thực tế.
- ☀️ **Vòng cung Mặt trời**:
  - Mô phỏng quỹ đạo mặt trời từ bình minh đến hoàng hôn bằng đường cong Bézier.
  - Điểm sáng mặt trời di chuyển theo thời gian thực kèm thông báo đếm ngược đến hoàng hôn hoặc bình minh tiếp theo.
- 🍃 **Chất lượng Không khí (AQI)**: Chỉ số US AQI và nồng độ bụi mịn PM2.5 đi kèm thang màu cảnh báo và khuyến nghị sức khỏe.
- ☂️ **Các chỉ số mở rộng**: Chỉ số tia UV, Độ ẩm & Điểm sương, Dự báo lượng mưa 24h tới, Tầm nhìn xa và Áp suất khí quyển.
- ⚠️ **Banner Cảnh Báo Thời Tiết**: Tự động kích hoạt thông báo nổi bật khi phát hiện thời tiết cực đoan (giông lốc, gió giật mạnh, mưa lớn).

### 4. 🔍 Tìm Kiếm & Cá Nhân Hóa Địa Điểm
- **Tìm kiếm toàn cầu**: Tự động gợi ý thành phố/địa điểm theo thời gian thực (Open-Meteo Geocoding).
- **Định vị GPS**: Nút **"Vị trí của tôi"** tự động phát hiện tọa độ và lấy tên địa phương (qua GPS + Reverse Geocoding).
- **Yêu thích & Lịch sử**:
  - Lưu tối đa 8 thành phố yêu thích (nhấp đúp để gỡ bỏ).
  - Tự động lưu 5 thành phố tra cứu gần nhất vào `localStorage`.

### 5. 🎨 Thiết Kế & Trải Nghiệm Người Dùng (UI/UX)
- **Hiệu ứng Kính mờ (Glassmorphism)**: Thẻ bo góc 22px, hiệu ứng đổ bóng và mờ nền thanh thoát (`backdrop-filter: blur(20px)`).
- **Quầng sáng Môi trường (Ambient Glow)**: Màu sắc quầng sáng nền thay đổi nhẹ nhàng tương ứng theo trạng thái thời tiết (quang đãng, nhiều mây, mưa, tuyết, giông bão).
- **Chế độ Giao diện Linh hoạt**:
  - Chuyển đổi giữa **Sáng (Light)**, **Tối (Dark)** và **Tự động (Auto)**.
  - Chế độ Tự động đổi giao diện theo chu kỳ bình minh/hoàng hôn thực tế của thành phố đang chọn.
- **Tương thích & Tiếp cận (Accessibility)**:
  - Tương phản chữ đạt chuẩn (≥ 4.5:1).
  - Tôn trọng thiết lập giảm chuyển động `prefers-reduced-motion` của hệ điều hành.
  - Tối ưu hiển thị responsive đa nền tảng (Mobile, Tablet, Desktop).

---

## 🛠️ Công Nghệ Sử Dụng

- **Frontend**: HTML5, Modern CSS3 (CSS Variables, Flexbox, CSS Grid, Glassmorphism), Vanilla JavaScript (ES6+).
- **APIs**:
  - [Open-Meteo Forecast API](https://open-meteo.com/): Dữ liệu thời tiết hiện tại và dự báo.
  - [Open-Meteo Air Quality API](https://open-meteo.com/): Dữ liệu chất lượng không khí (AQI, PM2.5).
  - [Open-Meteo Geocoding API](https://open-meteo.com/): Tìm kiếm tọa độ thành phố.
  - [BigDataCloud Reverse Geocoding API](https://www.bigdatacloud.com/): Nhận diện tên địa danh từ tọa độ GPS.
- **Triển khai**: [Vercel](https://vercel.com).

---

## 🚀 Khởi Chạy Cục Bộ (Local Development)

Vì ứng dụng được thiết kế theo dạng **Single-file Web App** không cần cài đặt hay build:

1. **Clone mã nguồn về máy**:
   ```bash
   git clone https://github.com/vankhanhn735/weather-ui.git
   cd weather-ui
   ```

2. **Chạy ứng dụng**:
   - Bạn chỉ cần nhấp đúp trực tiếp vào file `index.html` để mở trong trình duyệt.
   - Hoặc khởi chạy thông qua một static server nhẹ:
     ```bash
     # Sử dụng VS Code Live Server hoặc:
     npx serve .
     # hoặc với Python:
     python -m http.server 8000
     ```

---

## 📁 Cấu Trúc Thư Mục

```text
weather-ui/
├── index.html       # Toàn bộ mã nguồn ứng dụng (HTML, CSS, JS inline)
├── guidle.md        # Tài liệu mẫu prompt và đặc tả thiết kế v2
└── README.md        # Tài liệu hướng dẫn và thông tin dự án
```

---

## 📄 Bản Quyền & Giấy Phép

Dự án được phân phối dưới giấy phép mã nguồn mở tự do. Mọi đóng góp và gợi ý cải tiến đều được hoan nghênh!
