# Ứng Dụng Xếp Lịch Làm Việc — Bản Chuẩn PWA (PWABuilder Ready)

Gói ứng dụng này đã được đóng gói đầy đủ theo tiêu chuẩn **Progressive Web App (PWA)**, tương thích để đưa lên **PWABuilder** (https://www.pwabuilder.com) tạo file cài đặt **Android (APK/AAB)**, **Windows (MSIX)** hoặc **iOS**.

## Cấu trúc thư mục
- `index.html` — Giao diện và toàn bộ chức năng ứng dụng (đã tích hợp thẻ `manifest`, `theme-color`, nút **Cài app** và đăng ký Service Worker).
- `manifest.json` — Tệp khai báo PWA (`id`, `name`, `short_name`, `start_url`, `scope`, `display`, `icons` chuẩn `any` & `maskable`).
- `sw.js` — Service Worker hỗ trợ lưu đệm ngoại tuyến (offline cache) và cập nhật tự động.
- `offline.html` — Trang dự phòng khi mất kết nối mạng.
- `icons/` — Bộ biểu tượng PNG chuẩn độ phân giải cao:
  - `icon-192.png`, `icon-512.png` (`purpose: "any"`)
  - `icon-maskable-192.png`, `icon-maskable-512.png` (`purpose: "maskable"`)
  - `apple-touch-icon.png` (`180x180`)

## Hướng dẫn đưa lên PWABuilder (3 bước)
1. **Triển khai lên HTTPS miễn phí**: Giải nén và tải toàn bộ thư mục này lên **GitHub Pages**, **Netlify Drop** (https://app.netlify.com/drop), **Cloudflare Pages** hoặc **Vercel**.
2. **Kiểm tra trên PWABuilder**: Mở https://www.pwabuilder.com, dán đường dẫn HTTPS vừa triển khai và nhấn **Start**.
3. **Đóng gói**: Chọn **Package For Stores** để tải gói **Android (APK/AAB)**, **Windows (MSIX)** hoặc **iOS**.

## Chạy thử cục bộ
Service Worker yêu cầu `https://` hoặc `localhost`. Có thể chạy nhanh bằng lệnh:
```bash
python3 -m http.server 8080
```
Sau đó mở `http://localhost:8080` trên trình duyệt.
