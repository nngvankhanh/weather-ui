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
- **Hiển thị theo múi giờ địa phương**: Tự động tính toán theo múi giờ thực tế của thành phố đang chọn (`Intl.DateTimeFormat` + `timeZone`), hiển thị rõ nhãn múi giờ (ví dụ `GMT+7`), không rơi về giờ máy khi chờ tải dữ liệu.
- **Co giãn thông minh**: Cỡ chữ giờ tự động co giãn bằng HTML5 Canvas (`measureText` kèm `AM/PM`, `ResizeObserver` bọc `requestAnimationFrame`), đảm bảo không bao giờ bị tràn khung hình trên mọi kích thước màn hình.
- **Lịch Âm tiếng Việt chuẩn xác**: Tự động tính Can Chi (từ `relatedYear`), ngày âm lịch và xử lý chuẩn các tháng nhuận (`en-u-ca-chinese` & `vi-u-ca-chinese`).
- **Định dạng 24h / 12h & Toàn màn hình**: Cụm chuyển nhanh 1 chạm `24h | 12h` đồng bộ cả đồng hồ, dải 24h và mốc Mặt trời; chế độ **Toàn màn hình** (Fullscreen API kèm fallback trong trang, bấm `Esc` để thoát) biến thiết bị thành đồng hồ treo tường / để bàn.

### 2. 🌦️ Dự Báo Thời Tiết Thời Gian Thực (Open-Meteo)
- **Dữ liệu miễn phí & chính xác**: Sử dụng API Open-Meteo chất lượng cao, không cần API key.
- **Thời tiết hiện tại**: Nhiệt độ nét mảnh, mô tả bằng tiếng Việt, nhiệt độ Cao / Thấp trong ngày, cảm giác thực tế (`feels like`), chip AQI, độ ẩm, sức gió.
- **Dự báo 24 giờ tới**: Dải trượt ngang mượt mà (ô đầu `"Bây giờ"` khớp số liệu hiện tại), hiển thị xác suất mưa (`≥ 20%`), phân biệt biểu tượng ngày/đêm theo thời gian thực và lồng ghép chính xác các mốc **Bình minh / Hoàng hôn**.
- **Dự báo 7 ngày**: Danh sách dự báo tuần với thanh nhiệt độ gradient theo dải nhiệt thực tế (kẹp trần `≤ 100%` chống tràn chữ), hiển thị chấm định vị nhiệt độ hiện tại của hôm nay.
- **An toàn dữ liệu & Tự làm mới**: Tự động cập nhật mỗi 10 phút; có skeleton loading, banner lỗi kèm nút **Thử lại**, và chống race-condition (`AbortController` + request ID) khi đổi thành phố nhanh.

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
- **Tìm kiếm toàn cầu**: Gợi ý địa điểm theo thời gian thực (Open-Meteo Geocoding), nhấn phím `/` để mở nhanh, hỗ trợ điều hướng bằng phím mũi tên (`↑`/`↓`), `Enter` chọn và `Esc` đóng; chống XSS & race-condition.
- **Định vị GPS**: Nút **"Vị trí của tôi"** tự động phát hiện tọa độ, lấy tên địa phương (BigDataCloud Reverse Geocoding) và tự nhận diện đúng múi giờ thực tế (`timezone=auto`).
- **Yêu thích & Lịch sử**:
  - Lưu tối đa 8 thành phố yêu thích (bấm sao ★ cạnh tên thành phố, nút `×` 1 chạm hoặc nhấp đúp để gỡ bỏ).
  - Tự động lưu 5 thành phố tra cứu gần nhất vào `localStorage`.

### 5. 🎨 Thiết Kế & Trải Nghiệm Người Dùng (UI/UX)
- **Hiệu ứng Kính mờ (Glassmorphism)**: Thẻ bo góc 22px, đổ bóng nhẹ (`backdrop-filter: blur(20px)` kèm fallback nền đục cho trình duyệt cũ).
- **Quầng sáng Môi trường (Ambient Glow)**: Quầng sáng góc trên và sắc nền thay đổi nhẹ nhàng theo trạng thái thời tiết (quang đãng, nhiều mây, mưa, tuyết, giông bão).
- **Thanh công cụ tinh gọn & Chống nhảy dòng**:
  - Cụm **Segmented Control 1 chạm** cố định chiều rộng cho **Tự động | Sáng | Tối** và **24h | 12h** (0px dịch chuyển khi bấm).
  - Chế độ **Tự động** đổi giao diện theo chu kỳ bình minh/hoàng hôn thực tế của thành phố đang xem.
- **Tương thích & Tiếp cận (Accessibility)**:
  - Độ tương phản chữ đạt chuẩn **WCAG 2.1 AA (`≥ 4.5:1`)** trên cả 2 chế độ Sáng và Tối.
  - Hỗ trợ điều hướng bàn phím (`:focus-visible`, ARIA `role="dialog"`, `role="alert"`), vùng chạm mobile đạt chuẩn `≥ 44×44px`, lưới Bento 4 cột (desktop) / 2 cột (mobile).
  - Tôn trọng thiết lập giảm chuyển động `prefers-reduced-motion` của hệ điều hành.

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

3. **Đổi thành phố mặc định**:
   - Chỉnh hằng số `DEFAULT_CITY` (`name`, `lat`, `lon`, `timezone`) trong phần `<script>` của `index.html`.
   - *Lưu ý*: Ứng dụng ưu tiên khôi phục thành phố đã xem gần nhất trong `localStorage` (key `weather_current_city`). Nếu đã mở ứng dụng trước đó, hãy xóa key này trong DevTools → Application → Local Storage để thấy thành phố mặc định mới.

---

## 📁 Cấu Trúc Thư Mục

```text
weather-ui/
├── index.html          # Toàn bộ mã nguồn ứng dụng (HTML, CSS, JS inline)
├── prompt-guide.md     # Tài liệu mẫu prompt và đặc tả thiết kế (v3)
├── review-ui-ux.md     # Mẫu prompt kiểm thử UI/UX & báo cáo đánh giá
└── README.md           # Tài liệu hướng dẫn và thông tin dự án
```

---

## 📄 Bản Quyền & Giấy Phép

Dự án được phân phối dưới giấy phép mã nguồn mở tự do. Mọi đóng góp và gợi ý cải tiến đều được hoan nghênh!
