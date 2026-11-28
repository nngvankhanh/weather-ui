# Mẫu Prompt — UI Xem Giờ & Thời Tiết (v2)

Dùng mẫu prompt bên dưới để yêu cầu AI (Claude/Copilot/ChatGPT...) tạo ra một trang web xem giờ và thời tiết. Có thể chỉnh các phần trong `[...]` theo nhu cầu.

So với v1, bản này bổ sung **ràng buộc thiết kế** (màu, font, icon, tương phản) để mỗi lần sinh ra giao diện đều nhất quán, cùng các thẻ kiểu iOS Weather: dự báo theo giờ, thanh nhiệt độ 7 ngày, la bàn gió, vòng cung mặt trời.

---

## Mẫu prompt (copy phần này)

```text
Hãy tạo cho tôi một trang web (1 file HTML duy nhất, gồm HTML + CSS + JS inline) xem giờ và thời tiết, phong cách lấy cảm hứng từ app Thời tiết của iPhone nhưng tiết chế, sang trọng, không lòe loẹt.

## 1. Đồng hồ
- Giờ lớn, nét mảnh (font-weight 200), số tabular-nums, cập nhật mỗi giây.
- Cỡ chữ giờ tự co giãn bằng JS (đo chuỗi bằng canvas measureText) để không bao giờ tràn khung.
- QUAN TRỌNG: giờ, ngày, âm lịch hiển thị theo MÚI GIỜ CỦA THÀNH PHỐ ĐANG XEM (Intl.DateTimeFormat + timeZone), không phải giờ máy tính. Hiện nhãn "Giờ địa phương · GMT+7" cạnh tên thành phố.
- Ngày tiếng Việt: "Thứ Bảy, 26 tháng 11, 2026".
- Ngày ÂM LỊCH: "Âm lịch: mùng 1 tháng Giêng, năm Bính Ngọ", tính bằng Intl lịch en-u-ca-chinese.
  Tháng nhuận Intl trả dạng "6bis" (hoặc "M06L") → phải tách số và hiện "tháng nhuận 6". Trình duyệt cũ thì ẩn dòng.
- Định dạng 12h dùng hourCycle "h12" (không dùng hour12: true vì en-GB hiện 12 giờ trưa thành "00:xx PM").

## 2. Thời tiết (Open-Meteo, không cần API key)
- Mặc định TP. Hồ Chí Minh (10.82302, 106.62965, Asia/Ho_Chi_Minh).
- Ô tìm thành phố (geocoding API Open-Meteo), nút "Làm mới", nút "Vị trí của tôi"
  (navigator.geolocation + BigDataCloud reverse-geocoding; gọi dự báo với timezone=auto rồi lấy data.timezone,
  KHÔNG gán cứng Asia/Ho_Chi_Minh).
- Chip "Yêu thích" (tối đa 8, localStorage, nhấp đúp để bỏ) và "Gần đây" (5 thành phố gần nhất).
- Chống race-condition: đánh số thứ tự yêu cầu, bỏ kết quả cũ về muộn khi người dùng đổi thành phố nhanh.
- Tự làm mới mỗi 10 phút.

### Các khối hiển thị
1. Hiện tại: icon lớn, nhiệt độ nét mảnh, mô tả tiếng Việt, Cao/Thấp/Cảm giác, chip Độ ẩm · Gió · AQI.
2. Dự báo 24 giờ tới: dải cuộn ngang (giờ, icon ngày/đêm theo is_day, % mưa nếu ≥ 20%, nhiệt độ),
   ô đầu là "Bây giờ", chèn mốc Bình minh/Hoàng hôn vào đúng vị trí.
3. Dự báo 7 ngày dạng danh sách: Thứ + ngày/tháng, icon, % mưa, thấp, THANH NHIỆT ĐỘ, cao.
   Thanh vẽ trên cùng một thang của cả tuần, tô gradient màu theo nhiệt độ; hôm nay có chấm vị trí nhiệt độ hiện tại.
4. Lưới ô chi tiết (bento, 4 cột máy tính / 2 cột điện thoại):
   - GIÓ (rộng 2 ô): la bàn SVG có vạch độ + chữ B/Đ/N/T, mũi tên xoay theo wind_direction_10m
     (đầu mũi tên chỉ hướng gió THỔI TỚI), giữa la bàn là tốc độ; bên cạnh: Gió, Gió giật (wind_gusts_10m), Hướng.
     Trên thiết bị cảm ứng có nút "La bàn thật": dùng DeviceOrientation (iOS xin quyền requestPermission,
     Android dùng deviceorientationabsolute) để xoay mặt la bàn theo hướng điện thoại; 3 giây không có dữ liệu → báo không hỗ trợ.
   - MẶT TRỜI (rộng 2 ô): vòng cung Bézier bình minh → hoàng hôn, phần đã qua tô vàng, chấm mặt trời hiện tại;
     ghi chú "Còn X giờ đến hoàng hôn" / "Bình minh ngày mai lúc ...".
   - CHẤT LƯỢNG KHÔNG KHÍ (rộng 2 ô): US AQI + PM2.5 từ air-quality-api.open-meteo.com, thanh gradient có chấm,
     nhãn + khuyến nghị sức khỏe. Lỗi AQI chỉ báo trong ô, không báo lỗi cả trang.
   - UV (thanh gradient + lời khuyên, cao nhất hôm nay), Cảm giác như (giải thích do ẩm/gió),
     Độ ẩm + điểm sương, Mưa 24h tới (% cao nhất + tổng mm), Tầm nhìn (km + nhận xét), Áp suất (hPa + nhận xét).
- Banner cảnh báo khi: mã WMO 82/95/96/99, gió ≥ 60 km/h, gió giật ≥ 75 km/h, hoặc % mưa 24h tới ≥ 80%.

## 3. Ràng buộc thiết kế (bắt buộc)
- Chỉ 2 bảng màu trầm:
  + Sáng: nền gradient xanh xám rất nhạt (#d4e5f5 → #eef3f8), chữ #0f1b2d, chữ phụ #4a5a70.
  + Tối: nền navy đậm (#0a1322 → #15243c), chữ #e7edf5, chữ phụ #9aabc2.
  + Loại thời tiết (quang/mây/mưa/tuyết/giông) chỉ đổi NHẸ sắc nền, không đổi hẳn màu; thêm quầng sáng mềm góc trên.
- Thẻ kính mờ: nền trắng trong suốt, viền mảnh, bo góc 22px, backdrop-filter blur(20px), bóng rất nhẹ.
- Tiêu đề thẻ: chữ nhỏ VIẾT HOA, letter-spacing .08em, màu chữ phụ, kèm icon nét mảnh.
- Font hệ thống: "Segoe UI Variable" (Windows), SF Pro (Apple), fallback system-ui. Số lớn dùng weight 200-300.
- KHÔNG dùng emoji. Icon thời tiết vẽ bằng SVG inline nhiều màu (mặt trời vàng #f2b43c, mây xám xanh, mưa xanh);
  icon giao diện là SVG nét 1.8px dùng currentColor.
- Màu mức độ (UV/AQI) tông trầm: #5fb27f → #d9b44a → #e39a4f → #d4625a → #9a72c2 → #8a4b5c.
- Độ tương phản chữ ≥ 4.5:1 trên cả hai nền.
- Thanh trên cùng KHÔNG dùng position: fixed (tránh đè nội dung trên điện thoại): trái là tên thành phố + múi giờ,
  phải là các nút viên thuốc:
  + Theme chu kỳ "Tự động" → "Sáng" → "Tối" (lưu localStorage). Tự động = sáng từ BÌNH MINH tới HOÀNG HÔN thật
    của thành phố (chưa có dữ liệu thì 6h-18h).
  + 12h/24h (lưu localStorage).
  + Toàn màn hình (Fullscreen API, Esc để thoát): ẩn phần phụ, phóng to đồng hồ làm màn hình treo tường.
- Responsive: điện thoại 1 cột, nút tìm kiếm chỉ còn icon; máy tính hero 2 cột (đồng hồ | thời tiết hiện tại).
- Tôn trọng prefers-reduced-motion (tắt mọi hiệu ứng chuyển động).

## 4. Kỹ thuật
- Không framework, không build - mở file .html là chạy.
- Xử lý lỗi thân thiện khi API lỗi hoặc không tìm thấy thành phố.
- Code chú thích bằng tiếng Việt.

## 5. Bàn giao
- Tên file: index.html
- Kèm hướng dẫn ngắn cách mở và cách đổi thành phố mặc định.
```

---

## Biến thể nhanh (thay/cộng vào prompt trên)

| Nhu cầu | Thêm vào prompt |
|---|---|
| Giao diện tiếng Anh | "Toàn bộ UI hiển thị bằng tiếng Anh" |
| Nhiều thành phố cùng lúc | "Cho phép ghim tối đa 4 thành phố, hiển thị dạng grid card, bấm để mở chi tiết" |
| Nền sinh động hơn | "Thêm hiệu ứng mưa/tuyết rơi rất nhẹ bằng canvas, tắt khi prefers-reduced-motion" |
| Dùng React | "Viết bằng React 18 + Tailwind CDN, vẫn chỉ 1 file HTML" |
| Widget nhỏ gọn | "Thiết kế dạng widget 320x420px, chỉ giữ đồng hồ + hiện tại + 7 ngày, làm trang tab mới" |
| Biểu đồ nhiệt độ | "Thêm đường cong nhiệt độ 24h bằng SVG dưới dải dự báo theo giờ" |

## API gợi ý (miễn phí, không cần key)

- **Dự báo** (đúng các trường bản v2 đang dùng):
  `https://api.open-meteo.com/v1/forecast?latitude=10.82302&longitude=106.62965&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,weather_code,wind_speed_10m,wind_direction_10m,wind_gusts_10m,dew_point_2m,visibility,pressure_msl&hourly=temperature_2m,weather_code,precipitation_probability,precipitation,uv_index,is_day&daily=weather_code,temperature_2m_max,temperature_2m_min,sunrise,sunset,uv_index_max,precipitation_probability_max&timezone=Asia%2FHo_Chi_Minh&forecast_days=7`
  (dùng `timezone=auto` khi chỉ có tọa độ; kết quả có `timezone` và `utc_offset_seconds`)
- **Tìm tọa độ thành phố**: `https://geocoding-api.open-meteo.com/v1/search?name=Ho%20Chi%20Minh&count=1&language=vi`
- **Chất lượng không khí**: `https://air-quality-api.open-meteo.com/v1/air-quality?latitude=10.82302&longitude=106.62965&current=us_aqi,pm2_5`
- **Tên địa điểm từ tọa độ**: `https://api.bigdatacloud.net/data/reverse-geocode-client?latitude=..&longitude=..&localityLanguage=vi`