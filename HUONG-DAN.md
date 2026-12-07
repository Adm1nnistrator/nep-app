# NẾP – Hướng dẫn

## A. Dùng ngay (không cần cài gì)
Mở file `src/index.html` bằng Chrome hoặc Edge (nhấp đúp). Chạy offline, dữ liệu lưu trong trình duyệt.
Chrome/Edge: menu ⋮ → "Cài đặt trang dưới dạng ứng dụng" để có cửa sổ riêng.
Vào Cài đặt → "Xuất sao lưu" để lưu dữ liệu ra file .json định kỳ.

## B. Tạo file cài đặt Windows (.exe/.msi) và macOS (.dmg) – không cần cài Rust trên máy
1. Tạo tài khoản và một repository mới (private cũng được) trên github.com.
2. Tải toàn bộ nội dung thư mục này lên repository (nút "Add file → Upload files", kéo cả thư mục, gồm cả thư mục `.github`).
3. Vào tab **Actions** → chọn "Build NEP" → **Run workflow**.
4. Chờ khoảng 10–20 phút. Xong, vào mục **Releases** của repository để tải:
   - Windows: file `.exe` hoặc `.msi`
   - macOS: file `.dmg` (chạy trên cả Apple Silicon và Intel)
5. Cài đặt. Lần đầu Windows có thể hiện SmartScreen ("Run anyway"); macOS: nhấp chuột phải vào app → Open.
   (Bản chưa ký số nên có cảnh báo này.)

## C. Tự build trên máy
Cài Node.js 20+ và Rust, rồi chạy:
    npm install
    npx tauri icon app-icon.png
    npx tauri build
File cài nằm trong `src-tauri/target/release/bundle/`.

## Tính năng bản máy tính
Khay hệ thống (đóng cửa sổ = thu về khay), Luôn nổi trên cùng và Khởi động cùng máy (bật trong Cài đặt).
