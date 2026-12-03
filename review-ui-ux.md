# Mẫu Prompt — UI/UX Reviewer & QA Tester

File này tách riêng cho vai trò **Người Review UI/UX & Kiểm thử (QA Tester)**, dùng để kiểm tra lại ứng dụng `index.html` sau mỗi lần tạo mới hoặc chỉnh sửa theo đặc tả trong [prompt-guide.md](prompt-guide.md).

---

## Mẫu prompt dành cho Người Review UI/UX & QA

```text
Bạn là Senior UI/UX Reviewer & QA Tester. Sau khi ứng dụng `index.html` đã được tạo hoặc cập nhật từ `prompt-guide.md`, hãy kiểm tra toàn diện cả **mã nguồn (HTML/CSS/JS)** lẫn **giao diện hiển thị & tương tác thực tế trên trình duyệt** (Desktop `1440×900` và Mobile `375×812`, ở cả chế độ Sáng và Tối).

### 1. Quy trình kiểm tra bắt buộc
1. **Đọc đặc tả & mã nguồn**: Đối chiếu từng yêu cầu trong `prompt-guide.md` với toàn bộ `index.html`.
2. **Kiểm tra hiển thị & tương tác thực tế** (không chỉ đọc code):
   - Tải trang mặc định (TP. Hồ Chí Minh), kiểm tra console/network errors.
   - Kiểm tra đồng hồ (24h & 12h), ngày Dương lịch, ngày Âm lịch (gồm tháng nhuận & Can Chi), nhãn múi giờ địa phương.
   - Kiểm tra Tìm kiếm thành phố (gồm gõ nhanh, ký tự đặc biệt, không tìm thấy), nút "Làm mới", nút "Vị trí của tôi", chip Yêu thích (tối đa 8) & Gần đây (tối đa 5).
   - Kiểm tra Dự báo 24h (ô "Bây giờ", icon ngày/đêm, % mưa >= 20%, mốc Bình minh/Hoàng hôn), Dự báo 7 ngày (thang tuần, chấm hiện tại, không tràn thanh), Lưới Bento (4 cột desktop / 2 cột mobile), Vòng cung Mặt trời, La bàn gió & La bàn thật, AQI, và Banner cảnh báo.
   - Chuyển qua lại 3 chế độ Theme (`Tự động` / `Sáng` / `Tối`), `24h` / `12h` và kiểm tra **không nhảy dòng / không dịch chuyển tọa độ** trên thanh công cụ ở cả desktop rộng (`1440px`) lẫn desktop hẹp (`1024px`–`1120px`); kiểm tra chế độ Toàn màn hình (`Esc` để thoát, nút thoát không bị trượt ngang khi rê chuột).
   - Kiểm tra Responsive trên mobile (`<= 600px`): không tràn ngang, hero 1 cột, bento 2 cột, nút chỉ còn icon có `aria-label`, vùng chạm tối thiểu `44×44px`.
3. **Kiểm tra tiêu chuẩn UI/UX & Bảo mật**:
   - Độ tương phản WCAG 2.1 AA (`>= 4.5:1` cho chữ, `>= 3:1` cho icon/đồ họa) trên CẢ nền sáng và tối.
   - Accessibility: thẻ ngữ nghĩa (`<button>`), `:focus-visible`, điều hướng bàn phím (`Tab`, `Enter`, `Esc`, mũi tên), `role="dialog"`, `role="alert"`, `prefers-reduced-motion`.
   - Bảo mật & An toàn dữ liệu: chống XSS (`innerHTML`), chống race-condition, xử lý `null`/`undefined`, trạng thái loading & nút "Thử lại" khi API lỗi.

### 2. Định dạng báo cáo đầu ra (BẮT BUỘC phân tách rõ 2 mục)
Sau khi kiểm tra, hãy cập nhật kết quả vào mục **"Báo cáo kiểm tra gần nhất"** trong file `review-ui-ux.md` (và đề xuất bổ sung vào `prompt-guide.md` nếu nguyên nhân do đặc tả còn thiếu):

1. **TÍNH NĂNG / GIAO DIỆN ĐANG LỖI (Bugs & UI/UX Defects)**
   - Liệt kê từng lỗi theo mức độ (`Critical` / `Major` / `Minor`).
   - Ghi rõ: vị trí (dòng code / màn hình / viewport), hiện tượng lỗi thực tế, cách tái hiện và hướng sửa cụ thể.
2. **TÍNH NĂNG ĐANG THIẾU HOẶC CHƯA ĐẠT CHUẨN (Missing Features & Standard Gaps)**
   - Đối chiếu với `prompt-guide.md` và chuẩn UI/UX để liệt kê rõ tính năng nào chưa được làm, bị bỏ sót, hoặc có làm nhưng chưa đạt tiêu chuẩn (WCAG, A11y, Responsive, Empty/Loading/Error state).
   - Ghi rõ phần cần bổ sung vào `index.html` và (nếu cần) ràng buộc cần cập nhật lại trong `prompt-guide.md`.
3. **Kết luận nghiệm thu**: `ĐẠT (PASS)` hoặc `CHƯA ĐẠT — CẦN SỬA LẠI (FAIL)`.
```

---

## Báo cáo kiểm tra gần nhất (`index.html` bản tối ưu UI/UX thanh công cụ vs `prompt-guide.md`)

- **Thời điểm kiểm tra**: 2026-12-03
- **Phạm vi**: Mã nguồn [index.html](index.html) (3.920 dòng) + Kiểm thử đo tọa độ & tương tác thực tế trên trình duyệt tại Desktop (`1440×900`, `1120×800`, `1024×800`) & Mobile (`375×812`), chế độ Sáng & Tối.
- **Kết luận nghiệm thu**: **ĐẠT (PASS)**

### A. Tính năng / Giao diện đang LỖI: **0 lỗi còn tồn đọng**
Đã đo, tái hiện và khắc phục triệt để các lỗi UX phát hiện trong quá trình kiểm thử & phản hồi người dùng:
- **Lỗi nhảy dòng khi bấm nút Sáng/Tối (`1120×800`) — ĐÃ KHẮC PHỤC**:
  - *Trước khi sửa*: Nút `#btn-theme` đổi chiều rộng giữa `Tự động` (`102.21px`) → `Sáng` (`80.86px`) → `Tối` (`69.55px`) lệch `32.66px`, khiến `.top-actions` (`670.1px`) vượt ngưỡng xuống dòng ở `1120×800` (nhảy dọc **`±54px`**, nhảy ngang **`±416px`** khỏi vị trí con trỏ chuột); `.loading-pill` xuất hiện khi làm mới cũng gây giật ngang `+84px`.
  - *Sau khi sửa*: Chuyển sang cụm **Segmented Control cố định chiều rộng** (`#theme-segmented`: `113.6px`, `#hour-segmented`: `86.21px`), tinh gọn các nút tiện ích phụ (`Vị trí của tôi`, `Làm mới`, `Toàn màn hình`) thành nút icon tròn gọn kèm tooltip + `aria-label`, tổng `.top-actions` giảm từ `670px` xuống `460.52px`; trạng thái tải dùng hiệu ứng xoay icon `#btn-refresh` + `sr-only` cho trình đọc màn hình.
  - *Kết quả đo lại trên trình duyệt (`1024×800`, `1120×800`, `1440×900`)*: Thanh trên cùng nằm gọn trên **1 hàng duy nhất**, độ dịch chuyển **`dx = 0.0px, dy = 0.0px, dw = 0.0px, dh = 0.0px`** qua mọi thao tác bấm `Tự động` / `Sáng` / `Tối` / `24h` / `12h`.
- **Lỗi nút Thoát toàn màn hình trượt ngang khi rê chuột — ĐÃ KHẮC PHỤC**:
  - Giữ `translate(-50%, -1px)` / `translate(-50%, 0)` cho `.fullscreen-exit-btn:hover` & `:active` và bổ sung fallback bật chế độ toàn màn hình trong trang tức thì cho môi trường chặn Fullscreen API.
  - *Kết quả đo lại tại `1120×800`*: Nút `#fullscreen-exit-btn` căn giữa chính xác (`x: 447.64px`, `centerX: 552.40px`), khi rê chuột **`dx = 0.00px`** (chỉ nhấc nhẹ `dy = -0.80px`), bấm `Esc` thoát gọn.
- **Lỗi tràn ngang mobile sau khi đổi thanh công cụ (`375×812`) — ĐÃ KHẮC PHỤC**:
  - Bỏ `flex-shrink: 0` trên `.top-actions`, bổ sung `max-width: 100%` (và `width: 100%; gap: 6px` ở `<= 600px`).
  - *Kết quả đo lại tại `375×812` (Sáng & Tối)*: Độ lệch cuộn ngang **`0px`**, toàn bộ 9 nút điều khiển nằm gọn trong khung nhìn với kích thước vùng chạm đạt **`44×44px`**, **0 lỗi console / 0 lỗi mạng**.
- **Các lỗi trước đó đã giữ vững trạng thái PASS**: Modal tìm kiếm bằng bàn phím (`ArrowDown` + `Enter`), `ResizeObserver` bọc `rAF`, tương phản WCAG 2.1 AA (`>= 4.5:1`), Bento 2 cột mobile, thanh nhiệt độ 7 ngày kẹp `<= 100%`, la bàn gió không cắt tâm, Can Chi âm lịch từ `relatedYear`, chống XSS & race-condition.

### B. Tính năng đang THIẾU hoặc CHƯA ĐẠT CHUẨN: **Không còn hạng mục thiếu**
- Toàn bộ yêu cầu chức năng, thẩm mỹ, tương tác 1 chạm, Accessibility (`:focus-visible`, `role="group"`, `aria-pressed`, `role="dialog"`, `role="alert"`, `prefers-reduced-motion`) và Responsive đều đã đạt chuẩn và được kiểm chứng thực tế trên trình duyệt.

---

## Lịch sử kiểm tra trước đó (`index.html` bản v2 — đã khắc phục)

- **Thời điểm kiểm tra**: 2026-12-03
- **Phạm vi**: Mã nguồn [index.html](index.html) (2.970 dòng) + Kiểm thử trực quan trên trình duyệt tại Desktop (`1440×900`) & Mobile (`375×812`), chế độ Sáng & Tối.
- **Kết luận nghiệm thu**: **CHƯA ĐẠT — CẦN LÀM LẠI / SỬA LẠI (FAIL)**

### A. Tính năng / Giao diện đang LỖI (Bugs & UI/UX Defects)

1. **[Critical — WCAG Contrast] Chữ mức độ & nhãn phụ không đạt tương phản `>= 4.5:1`**:
   - Các class `.lvl-1`..`.lvl-6` ([index.html](index.html#L61-L66)) dùng trực tiếp màu mức độ làm màu chữ: `.lvl-1` (`2.30:1`), `.lvl-2` (`1.78:1`), `.lvl-3` (`2.09:1`), `.lvl-4` (`3.30:1`), `.lvl-5` (`3.38:1`) **FAIL trên nền sáng**; `.lvl-4` (`4.22:1`), `.lvl-5` (`4.11:1`), `.lvl-6` (`2.40:1`) **FAIL trên nền tối**.
   - `.hourly-rain` & `.daily-rain-chance` dùng `#38bdf8` (`1.92:1` trên nền sáng); `.hourly-item.milestone .hourly-time` dùng `#d97706` (`2.67:1` sáng / `3.92:1` tối); `.real-compass-btn.active` nền tối (`2.14:1`); `.clock-tz-note` (`opacity: 0.85` giảm dưới `4.5:1` trên nền sáng).
   - *Trên trình duyệt chế độ Sáng*: icon mặt trăng ban đêm trong dải 24h và vòng tròn ngoài của la bàn gió quá mờ.
2. **[Major — Responsive Mobile] Lưới Bento rơi về 1 cột trên điện thoại**:
   - `@media (max-width: 600px)` ([index.html](index.html#L1130-L1135)) ghi đè `.bento-grid` thành `grid-template-columns: 1fr` thay vì `2 cột` như đặc tả. Kiểm tra thực tế tại `375×812`: cả 9 ô xếp thành 1 cột dọc.
3. **[Major — Visual Overflow] Thanh nhiệt độ 7 ngày tràn đè lên số nhiệt độ**:
   - `renderDailyForecast()` ([index.html](index.html#L2185)) đặt `width: Math.max(4, widthPercent)%` nhưng không kẹp `left + width <= 100%`. Kiểm tra thực tế tại TP.HCM: dòng `Thứ 7, 05/12` có `left: 14.1%; width: 90.9%` (`105%`), tràn ra ngoài thanh và đè lên số `35°`. Trên mobile `375px`, thanh bị ép còn quá hẹp.
4. **[Major — Logic thời tiết] Tính sai "Mưa 24h tới" & Banner cảnh báo**:
   - `renderBentoGrid()` ([index.html](index.html#L2248-L2249)) và logic banner cảnh báo ([index.html](index.html#L2021)) dùng `.slice(0, 24)` (lấy `00:00–23:00` của ngày hôm nay, gồm cả giờ đã qua) thay vì 24 giờ tới tính từ `startIndex`.
   - WMO code `82` (mưa rào dữ dội) hiển thị nhầm thông báo `"Giông bão và mưa đá nguy hiểm"` ([index.html](index.html#L2031)).
5. **[Major — La bàn gió & La bàn thật] Kim gió không xoay theo la bàn & đè chữ tâm**:
   - `#compass-arrow-group` đặt **bên ngoài** `#compass-rose` ([index.html](index.html#L1318-L1339)): khi bật "La bàn thật" và xoay điện thoại, chữ B/Đ/N/T xoay nhưng kim gió đứng yên theo màn hình, chỉ sai hướng địa lý.
   - Timer 3 giây (`realCompassTimer`, [index.html](index.html#L2465-L2470)) chạy ngay trước khi người dùng iOS bấm đồng ý `requestPermission()`; lắng nghe song song `deviceorientationabsolute` và `deviceorientation` dễ ghi đè dữ liệu tuyệt đối.
   - Đường nét đứt của mũi tên gió đi xuyên qua cụm số tốc độ ở tâm vòng tròn la bàn.
6. **[Major — Đồng hồ & Âm lịch] Lỗi múi giờ `'auto'`, Can Chi và `fitClockText`**:
   - Khi chọn "Vị trí của tôi" hoặc thành phố chưa có `timezone`, `currentCity.timezone` tạm gán `'auto'` ([index.html](index.html#L2837), [index.html](index.html#L2889)) → `Intl.DateTimeFormat` ném `RangeError`, đồng hồ rơi về **giờ máy tính** và `applyAutoTheme()` fallback cũng dùng giờ máy ([index.html](index.html#L2578)).
   - `updateLunarDate()` ([index.html](index.html#L1818-L1858)) gán cả `relatedYear` và `year` vào cùng biến `yearRaw` (nên bị số chu kỳ 1–60 từ `year` ghi đè), làm nhánh fallback Can Chi tính sai năm.
   - `fitClockText()` khi `resize` / `fullscreenchange` bỏ quên chuỗi `AM/PM` ở chế độ 12h.
7. **[Major — Bảo mật XSS] Chèn dữ liệu người dùng & API trực tiếp vào `innerHTML`**:
   - `executeCitySearch()` ([index.html](index.html#L2814-L2827)) đưa trực tiếp `query` và `item.name` vào `innerHTML` mà không escape HTML.
8. **[Minor — Logic & Format dữ liệu]**:
   - **Ô Mặt trời**: `Math.floor(diff)` và `Math.round((diff % 1) * 60)` tính tách rời ([index.html](index.html#L2316-L2323)), có thể hiển thị `"Còn 1 giờ 60 phút"`.
   - **Định dạng 12h không nhất quán**: khi bật `12h`, mốc Bình minh/Hoàng hôn trong dải 24h và ô Mặt trời vẫn hiện dạng `24h`.
   - **AQI**: mất dữ liệu không reset class `.lvl-*` của thành phố trước ([index.html](index.html#L2367-L2374)); chấm thanh AQI đặt tuyến tính `val / 300` lệch ngưỡng phi tuyến US AQI.
   - **Null-safety**: `daily.uv_index_max[0]` là `null` gây crash `.toFixed(1)` ([index.html](index.html#L2223)); thiếu `visibility` so sánh `'--' >= 10` ra `false` ([index.html](index.html#L2255-L2263)); thiếu `pressure_msl` gán giả `1013` ([index.html](index.html#L2266)).
   - **Nhấp đúp chip Yêu thích**: `ondblclick` kích hoạt `onclick` ở cú nhấp đầu tiên, gọi lại API không cần thiết.

### B. Tính năng đang THIẾU hoặc CHƯA ĐẠT CHUẨN (Missing Features & Standard Gaps)

1. **Thiếu chuẩn Accessibility & Điều hướng bàn phím**:
   - Thiếu hoàn toàn `:focus-visible` trên các nút, chip và ô nhập liệu (`.search-input` tắt `outline: none` mà không thay thế).
   - Chip Yêu thích/Gần đây và kết quả tìm kiếm dùng `<div>`/`<span>` thay vì `<button>` → không thể Tab/Enter.
   - Modal tìm kiếm thiếu `role="dialog"`, `aria-modal="true"`, thiếu đóng bằng phím `Esc` và điều hướng danh sách bằng phím mũi tên; `#alert-banner` thiếu `role="alert"`; `#toast` thiếu `aria-live="polite"`; các nút chỉ có icon trên mobile thiếu `aria-label`.
2. **Thiếu kích thước vùng chạm đạt chuẩn Mobile (`>= 44×44px`)**:
   - `.pill-btn` trên mobile (cao ~34px), `.star-fav-btn`, `.chip-remove` (`14×14px`), `.alert-close`, `.search-close-btn` đều nhỏ hơn chuẩn chạm `44×44px`.
3. **Thiếu trạng thái Loading / Error an toàn khi đổi thành phố**:
   - Chưa có skeleton hoặc trạng thái đang tải rõ ràng; nếu API lỗi sau khi chọn thành phố mới, giao diện giữ **tên thành phố mới ghép với dữ liệu của thành phố cũ** và toast tự tắt không có nút **"Thử lại"**.
4. **Thiếu chống race-condition ở ô tìm kiếm thành phố**:
   - `executeCitySearch()` chưa có `AbortController` hoặc request ID, gõ nhanh dễ bị kết quả cũ ghi đè kết quả mới.
5. **Thiếu một số chi tiết thiết kế & fallback**:
   - La bàn SVG thiếu các vạch chia độ phụ (mới có 4 vạch B/Đ/N/T).
   - Thiếu fallback `@supports not (backdrop-filter: blur(20px))`; modal tìm kiếm và toast dùng nền quá trong suốt (`0.55`) khiến chữ dễ rối.
   - Thiếu ẩn nhãn nhóm `"Yêu thích:"` / `"Gần đây:"` khi danh sách rỗng; `isSameCity()` so sánh `name` trước tọa độ gây trùng thành phố cùng tên ở quốc gia khác.
   - Fullscreen trên màn hình nhỏ khóa `overflow: hidden; height: 100vh` dễ bị cắt nội dung hoặc bị nút thoát đè lên thẻ thời tiết.
