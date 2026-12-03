# Mẫu Prompt — UI Xem Giờ & Thời Tiết (v3)

Dùng mẫu prompt bên dưới để yêu cầu AI (Claude/Copilot/ChatGPT...) tạo ra một trang web xem giờ và thời tiết. Có thể chỉnh các phần trong `[...]` theo nhu cầu.

So với v2, bản **v3** đã chuẩn hóa sẵn các ràng buộc về **tương phản WCAG 2.1 AA**, **bố cục bento 2 cột trên mobile**, **thanh công cụ cố định chiều rộng (Segmented Control) chống nhảy dòng**, **Accessibility/bàn phím**, **trạng thái loading/error an toàn**, cùng các lưu ý kỹ thuật để tránh lỗi logic JS (múi giờ `'auto'`, Can Chi âm lịch, slice mưa 24h, thanh nhiệt độ tràn, la bàn thật).

> Để kiểm tra lại ứng dụng sau khi tạo xong, sử dụng mẫu prompt reviewer/tester tại [review-ui-ux.md](review-ui-ux.md).

---

## Mẫu prompt

```text
Hãy tạo cho tôi một trang web (1 file HTML duy nhất, gồm HTML + CSS + JS inline) xem giờ và thời tiết, phong cách lấy cảm hứng từ app Thời tiết của iPhone nhưng tiết chế, sang trọng, không lòe loẹt.

## 1. Đồng hồ
- Giờ lớn, nét mảnh (font-weight 200), số tabular-nums, cập nhật mỗi giây.
- Cỡ chữ giờ tự co giãn bằng JS (đo chuỗi bằng canvas measureText) để không bao giờ tràn khung:
  + Phải đo kèm phần "AM/PM" khi ở chế độ 12h, dùng font family khớp với CSS và tính ổn định theo số rộng nhất (tránh nhảy cỡ chữ từng giây).
  + Co giãn lại khi resize (`ResizeObserver` bọc `requestAnimationFrame` để tránh cảnh báo `ResizeObserver loop`), đổi 12h/24h, bật/tắt toàn màn hình và sau `document.fonts.ready`.
- QUAN TRỌNG: giờ, ngày, âm lịch hiển thị theo MÚI GIỜ CỦA THÀNH PHỐ ĐANG XEM (Intl.DateTimeFormat + timeZone), không phải giờ máy tính. Hiện nhãn "Giờ địa phương · GMT+7" cạnh tên thành phố.
  + KHÔNG truyền `timeZone: "auto"` vào Intl.DateTimeFormat khi đang chờ API (sẽ gây RangeError và rơi về giờ máy). Chỉ cập nhật `timeZone` sau khi API trả về `data.timezone` hợp lệ (lúc đang tải giữ múi giờ hợp lệ gần nhất hoặc hiển thị trạng thái đang xác định múi giờ), đồng thời cập nhật ngay đồng hồ, nhãn GMT và theme tự động ngay khi có kết quả.
- Ngày tiếng Việt: "Thứ Bảy, 26 tháng 11, 2026".
- Ngày ÂM LỊCH: "Âm lịch: mùng 1 tháng Giêng, năm Bính Ngọ", tính bằng Intl lịch `en-u-ca-chinese` (và `vi-u-ca-chinese` nếu hỗ trợ `yearName`).
  + Tháng nhuận Intl trả dạng "6bis" (hoặc "M06L") → phải tách số và hiện "tháng nhuận 6". Trình duyệt cũ thì ẩn dòng.
  + Lưu ý Can Chi: nếu tự tính Can Chi từ năm, BẮT BUỘC lấy `relatedYear` (năm Dương lịch tương ứng, vd 2026), KHÔNG lấy `year` (là số chu kỳ 1–60 trong `en-u-ca-chinese` vì sẽ tính sai Can Chi).
- Định dạng 12h dùng hourCycle "h12" (không dùng hour12: true vì en-GB hiện 12 giờ trưa thành "00:xx PM"), áp dụng nhất quán cho đồng hồ, dải dự báo 24h và các mốc Bình minh/Hoàng hôn.

## 2. Thời tiết (Open-Meteo, không cần API key)
- Mặc định TP. Hồ Chí Minh (10.82302, 106.62965, Asia/Ho_Chi_Minh).
- Ô tìm thành phố (geocoding API Open-Meteo), nút "Làm mới", nút "Vị trí của tôi"
  (navigator.geolocation + BigDataCloud reverse-geocoding; gọi dự báo với timezone=auto rồi lấy data.timezone,
  KHÔNG gán cứng Asia/Ho_Chi_Minh).
  + Ô tìm kiếm cũng phải chống race-condition (AbortController hoặc request ID), escape HTML khi render tên địa điểm/truy vấn để chống XSS.
- Chip "Yêu thích" (tối đa 8, localStorage) và "Gần đây" (tối đa 5):
  + Hỗ trợ nhấp đúp để bỏ trên desktop VÀ có nút xóa (`×`) / nút sao đánh dấu rõ ràng để thao tác 1 chạm trên mobile và bàn phím mà không kích hoạt nhầm tải lại API.
  + Ẩn nhãn nhóm khi danh sách rỗng; so sánh trùng thành phố theo tọa độ trước tên.
- Chống race-condition khi đổi thành phố nhanh (đánh số thứ tự yêu cầu / AbortController).
- Tự làm mới mỗi 10 phút.

### Các khối hiển thị
1. Hiện tại: icon lớn, nhiệt độ nét mảnh, mô tả tiếng Việt, Cao/Thấp/Cảm giác, chip Độ ẩm · Gió · AQI.
2. Dự báo 24 giờ tới: dải cuộn ngang (giờ, icon ngày/đêm theo is_day, % mưa nếu ≥ 20%, nhiệt độ),
   ô đầu là "Bây giờ", chèn mốc Bình minh/Hoàng hôn vào đúng vị trí (chỉ chèn mốc nằm sau thời điểm hiện tại trong cửa sổ 24h tới).
3. Dự báo 7 ngày dạng danh sách: Thứ + ngày/tháng, icon, % mưa, thấp, THANH NHIỆT ĐỘ, cao.
   + Thanh vẽ trên cùng một thang của cả tuần, tô gradient màu theo nhiệt độ; hôm nay có chấm vị trí nhiệt độ hiện tại.
   + Bắt buộc kẹp `left + width <= 100%` (`width = Math.min(100 - left, Math.max(4, rawWidth))`) để thanh nhiệt độ không tràn đè lên số nhiệt độ cao nhất. Trên mobile phải giữ đủ độ rộng tối thiểu cho thanh nhiệt độ (có thể thu gọn cột nhãn ngày/giờ phù hợp).
4. Lưới ô chi tiết (bento, 4 cột máy tính / BẮT BUỘC 2 cột điện thoại):
   - GIÓ (rộng 2 ô trên cả máy tính và điện thoại): la bàn SVG có vạch chia độ (vạch chính và vạch phụ) + chữ B/Đ/N/T, mũi tên xoay theo `wind_direction_10m` (đầu mũi tên chỉ hướng gió THỔI TỚI), giữa la bàn là tốc độ; bên cạnh: Gió, Gió giật (`wind_gusts_10m`), Hướng.
     + Mũi tên hướng gió KHÔNG được cắt ngang qua chữ tốc độ ở tâm (dùng vòng tròn tâm che nét đục hoặc tách đoạn mũi tên ngoài vòng tâm).
     + Nút "La bàn thật" (ưu tiên hiển thị trên thiết bị cảm ứng/hỗ trợ cảm biến): dùng DeviceOrientation (iOS xin quyền `requestPermission`, Android dùng `deviceorientationabsolute` và tránh để `deviceorientation` thường ghi đè). Đặt nhóm mũi tên gió BÊN TRONG nhóm xoay theo cảm biến để khi xoay máy, cả chữ B/Đ/N/T và kim gió đều giữ đúng hướng địa lý thực tế. Chỉ bắt đầu đếm timeout 3 giây SAU KHI được cấp quyền (nếu không có dữ liệu → báo không hỗ trợ).
   - MẶT TRỜI (rộng 2 ô trên cả máy tính và điện thoại): vòng cung Bézier bình minh → hoàng hôn, phần đã qua tô vàng, chấm mặt trời hiện tại;
     ghi chú "Còn X giờ Y phút đến hoàng hôn" / "Bình minh ngày mai lúc ..." (quy đổi tổng phút trước khi chia giờ/phút để tránh hiển thị "X giờ 60 phút").
   - CHẤT LƯỢNG KHÔNG KHÍ (rộng 2 ô trên cả máy tính và điện thoại): US AQI + PM2.5 từ `air-quality-api.open-meteo.com`, thanh gradient có chấm đặt đúng theo các mốc phi tuyến US AQI (0–50–100–150–200–300–500), nhãn + khuyến nghị sức khỏe. Lỗi AQI chỉ báo trong ô (reset màu nhãn về trung tính), không báo lỗi cả trang.
   - 6 ô còn lại (xếp 2 ô/hàng trên điện thoại): UV (thanh gradient + lời khuyên, cao nhất hôm nay), Cảm giác như (giải thích do ẩm/gió), Độ ẩm + điểm sương, Mưa 24h tới (% cao nhất + tổng mm — tính từ giờ hiện tại `startIndex` đến `startIndex + 24`, KHÔNG slice từ 00:00), Tầm nhìn (km + nhận xét), Áp suất (hPa + nhận xét). Xử lý an toàn khi trường dữ liệu bị `null`/`undefined` (không gán giả giá trị hoặc hiển thị sai nhận xét).
- Banner cảnh báo (có `role="alert"`) khi: mã WMO 82/95/96/99, gió ≥ 60 km/h, gió giật ≥ 75 km/h, hoặc % mưa 24h tới (tính từ giờ hiện tại) ≥ 80%. Hiển thị mô tả đúng với từng mã cảnh báo (vd: WMO 82 là mưa rào rất lớn, 95/96/99 là giông/mưa đá).

## 3. Ràng buộc thiết kế & Chuẩn UI/UX (bắt buộc)
- Chỉ 2 bảng màu trầm:
  + Sáng: nền gradient xanh xám rất nhạt (#d4e5f5 → #eef3f8), chữ #0f1b2d, chữ phụ #4a5a70.
  + Tối: nền navy đậm (#0a1322 → #15243c), chữ #e7edf5, chữ phụ #9aabc2.
  + Loại thời tiết (quang/mây/mưa/tuyết/giông) chỉ đổi NHẸ sắc nền, không đổi hẳn màu; thêm quầng sáng mềm góc trên.
- Thẻ kính mờ: nền trắng/navy trong suốt, viền mảnh, bo góc 22px, `backdrop-filter: blur(20px)`, bóng rất nhẹ. Có fallback `@supports not (backdrop-filter: blur(20px))` với nền đục hơn; modal tìm kiếm và toast đủ độ đục để chữ không bị rối.
- Tiêu đề thẻ: chữ nhỏ VIẾT HOA, `letter-spacing: .08em`, màu chữ phụ, kèm icon nét mảnh.
- Font hệ thống: "Segoe UI Variable" (Windows), SF Pro (Apple), fallback system-ui. Số lớn dùng weight 200-300.
- KHÔNG dùng emoji. Icon thời tiết vẽ bằng SVG inline nhiều màu (mặt trời vàng #f2b43c, mây xám xanh, mưa xanh); icon giao diện là SVG nét `1.8px` dùng `currentColor`.
- Màu mức độ (UV/AQI) tông trầm: `#5fb27f → #d9b44a → #e39a4f → #d4625a → #9a72c2 → #8a4b5c` dùng cho thanh gradient/chấm/viền.
- Độ tương phản chữ ≥ 4.5:1 (WCAG 2.1 AA) trên CẢ HAI nền (kể cả trên thẻ kính mờ):
  + Tuyệt đối KHÔNG dùng màu pastel/vàng nhạt/xanh da trời nhạt (như `#38bdf8`, `#d9b44a`, `#5fb27f`, `#e39a4f`, `#d4625a`, `#9a72c2`) làm màu CHỮ trực tiếp trên nền sáng, hoặc `#8a4b5c` trên nền tối. Dùng biến thể đậm/sáng riêng theo theme hoặc đặt chữ trong badge nền đặc có độ tương phản ≥ 4.5:1.
  + Đảm bảo icon mặt trăng ban đêm, viền la bàn gió, nhãn múi giờ và nút đang kích hoạt (`active`) dễ nhìn ở cả 2 chế độ Sáng/Tối.
- Thanh trên cùng KHÔNG dùng `position: fixed` (tránh đè nội dung trên điện thoại): trái là tên thành phố + múi giờ, phải là thanh công cụ gọn (KHÔNG để nút đổi chiều rộng làm nhảy dòng khi bấm):
  + Theme 3 chế độ "Tự động" / "Sáng" / "Tối" (lưu localStorage): ưu tiên dùng cụm Segmented Control 1 chạm cố định chiều rộng (icon Tự động | Sáng | Tối có tooltip & `aria-pressed`) thay vì nút đổi chữ gây giật bố cục. Tự động = sáng từ BÌNH MINH tới HOÀNG HÔN thật của thành phố (chưa có dữ liệu thì dùng giờ hiện tại theo múi giờ thành phố từ 6h–18h).
  + 12h/24h (lưu localStorage): cụm Segmented Control `24h | 12h` cố định chiều rộng.
  + Tiện ích phụ (Vị trí của tôi, Làm mới, Toàn màn hình): ưu tiên nút icon tròn gọn có tooltip & `aria-label` để toàn bộ thanh trên cùng nằm trọn 1 hàng trên desktop (`>= 1024px`) và tự xuống dòng gọn không tràn ngang trên mobile (`<= 600px`); trạng thái đang tải xoay icon Làm mới thay vì chèn thêm badge làm dịch chuyển bố cục.
  + Toàn màn hình (Fullscreen API kèm fallback toàn màn hình trong trang, Esc để thoát): ẩn phần phụ, phóng to đồng hồ làm màn hình treo tường; vẫn cuộn được an toàn nếu màn hình nhỏ/xoay ngang, nút thoát căn giữa không bị trượt ngang khi hover và không đè lên nội dung.
- Responsive:
  + Điện thoại (`<= 600px`): hero 1 cột, lưới bento 2 cột (các thẻ rộng `span 2`, thẻ thường 2 ô/hàng), nút thanh công cụ chỉ còn icon (bắt buộc có `aria-label`), không tràn ngang.
  + Máy tính: hero 2 cột (đồng hồ | thời tiết hiện tại), lưới bento 4 cột.
- Accessibility & Tương tác:
  + Mọi thành phần bấm được phải dùng `<button>`/`<input>` ngữ nghĩa (không dùng `<div>`/`<span>` không hỗ trợ bàn phím), có `:focus-visible` rõ ràng.
  + Vùng chạm (touch target) tối thiểu `44x44px` trên thiết bị cảm ứng.
  + Modal tìm kiếm có `role="dialog"`, `aria-modal="true"`, đóng bằng `Esc` hoặc click nền, hỗ trợ điều hướng danh sách kết quả bằng phím mũi tên + `Enter`, trả focus về nút mở khi đóng (chờ `keyup` hoặc tránh để phím `Enter` vừa bấm kích hoạt mở lại hộp thoại).
  + Có trạng thái đang tải (loading/skeleton) rõ ràng khi đổi thành phố; nếu API lỗi phải giữ trạng thái an toàn và hiện nút "Thử lại" (tránh ghép tên thành phố mới với số liệu cũ).
- Tôn trọng `prefers-reduced-motion` (tắt mọi hiệu ứng chuyển động).

## 4. Kỹ thuật
- Không framework, không build - mở file .html là chạy.
- Xử lý lỗi thân thiện khi API lỗi hoặc không tìm thấy thành phố.
- Code chú thích bằng tiếng Việt.

## 5. Bàn giao
- Tên file: index.html
- Kèm hướng dẫn ngắn cách mở và cách đổi thành phố mặc định (lưu ý cơ chế ưu tiên `localStorage` nếu đã chọn thành phố trước đó).
```

---

## Biến thể nhanh

| Nhu cầu | Thêm vào prompt |
|---|---|
| Giao diện tiếng Anh | "Toàn bộ UI hiển thị bằng tiếng Anh" |
| Nhiều thành phố cùng lúc | "Cho phép ghim tối đa 4 thành phố, hiển thị dạng grid card, bấm để mở chi tiết" |
| Nền sinh động hơn | "Thêm hiệu ứng mưa/tuyết rơi rất nhẹ bằng canvas, tắt khi prefers-reduced-motion" |
| Dùng React | "Viết bằng React 18 + Tailwind CDN, vẫn chỉ 1 file HTML" |
| Widget nhỏ gọn | "Thiết kế dạng widget 320x420px, chỉ giữ đồng hồ + hiện tại + 7 ngày, làm trang tab mới" |
| Biểu đồ nhiệt độ | "Thêm đường cong nhiệt độ 24h bằng SVG dưới dải dự báo theo giờ" |

## API gợi ý

- **Dự báo** (đúng các trường bản v2/v3 đang dùng):
  `https://api.open-meteo.com/v1/forecast?latitude=10.82302&longitude=106.62965&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,weather_code,wind_speed_10m,wind_direction_10m,wind_gusts_10m,dew_point_2m,visibility,pressure_msl&hourly=temperature_2m,weather_code,precipitation_probability,precipitation,uv_index,is_day&daily=weather_code,temperature_2m_max,temperature_2m_min,sunrise,sunset,uv_index_max,precipitation_probability_max&timezone=Asia%2FHo_Chi_Minh&forecast_days=7`
  (dùng `timezone=auto` khi chỉ có tọa độ; kết quả có `timezone` và `utc_offset_seconds`)
- **Tìm tọa độ thành phố**: `https://geocoding-api.open-meteo.com/v1/search?name=Ho%20Chi%20Minh&count=1&language=vi`
- **Chất lượng không khí**: `https://air-quality-api.open-meteo.com/v1/air-quality?latitude=10.82302&longitude=106.62965&current=us_aqi,pm2_5`
- **Tên địa điểm từ tọa độ**: `https://api.bigdatacloud.net/data/reverse-geocode-client?latitude=..&longitude=..&localityLanguage=vi`
