# Kết quả kiểm — Tiệm In Mực Tím (`IT104_S06_B05`)

## 1. Tương phản màu (DevTools > Styles > Color Picker)
- Chữ "Gửi tệp in" trên nút chính (`.btn-primary`, `#2a1846` trên `#ffc845`): `10.32:1`
- Câu dẫn trong khối tiêu đề lớn (`.hero-subtitle`, `#e7dcf4`): `8.44:1`
- Nút phụ "Xem đường đi" (`.btn-secondary`, `#4b2a75` trên `#ffffff`): `11.12:1`

## 2. Rendered Fonts (DevTools > Elements > Computed)
- Tiêu đề lớn (`h1.hero-title`): `Montserrat Thin` (PostScript: `MontserratThin-Bold`), nguồn `Network resource (34 glyphs)`
- Chữ "Xem đường đi" (`a.btn.btn-secondary`): `Source Sans 3 ExtraLight` (PostScript: `Source-Sans-3-ExtraLight-Bold`), nguồn `Network resource (12 glyphs)`

## 3. Styles nút "Xem đường đi"
- Các quy tắc áp vào: `.btn-secondary` (`style.css:70`), `.btn` (`style.css:57`), cùng kế thừa/mặc định `a:-webkit-any-link`
- Quy tắc đặt `color`: `.btn-secondary` (`color: #4b2a75;`)

## 4. Mạng & Phông (DevTools > Network, bật Disable cache, lọc Font, F5)
- Số tệp phông tải về: `6` tệp (`6 / 10 requests`, `160 kB / 166 kB transferred`, mã `200` từ Google Fonts `css2`)
- Lưu ý môi trường đo: có bật giả lập mạng `Slow 4G`

## 5. Cuộn ngang / Responsive
- `390 px` (Device toolbar `390 x 1174`): Không có thanh cuộn ngang trên khung mô phỏng
- `1280 px`: Chưa kiểm tra trực tiếp ở khung rộng 1280 px (cần điền sau khi mở rộng cửa sổ/DevTools ở 1280 px)

## 6. Kiểm tra bổ sung
- Trình duyệt / Phiên bản: Chưa điền (ghi theo `chrome://version` hoặc `edge://version`)
- `python kiem_tra.py` & W3C HTML/CSS: Chưa đính kèm trong lượt kiểm này