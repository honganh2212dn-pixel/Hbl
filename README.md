# Ví Thông Minh – Railway

Ứng dụng web tĩnh được phục vụ bằng Node.js, sẵn sàng triển khai trên Railway.

## Cấu trúc
- `public/index.html`: giao diện ứng dụng.
- `server.js`: máy chủ HTTP, tự đọc `process.env.PORT` và bind `0.0.0.0` theo yêu cầu Railway.
- `package.json`: lệnh chạy `npm start`.

## Triển khai qua GitHub
1. Giải nén ZIP này.
2. Tạo repository mới trên GitHub, ví dụ `vi-thong-minh`.
3. Tải toàn bộ nội dung bên trong thư mục `vi-thong-minh-railway` lên repository (để `package.json`, `server.js`, `public/` nằm ở thư mục gốc).
4. Trên Railway chọn **New Project → Deploy from GitHub Repo** và chọn repository vừa tạo.
5. Đợi deployment hoàn tất. Vào service → **Settings → Networking → Generate Domain** để tạo link công khai.

Railway tự nhận diện Node.js và chạy `npm start`. Không cần tự đặt PORT.

## Kiểm tra
- Mở domain Railway được cấp.
- Có thể kiểm tra `/health`, kết quả mong đợi: `{"ok":true,"app":"Vi Thong Minh"}`.

## Lưu ý dữ liệu
Bản hiện tại lưu dữ liệu bằng `localStorage` trên trình duyệt/thiết bị đang dùng. Nó không tự đồng bộ giữa nhiều điện thoại hoặc trình duyệt và không phải cơ sở dữ liệu máy chủ. Không nhập mật khẩu ngân hàng, mã OTP hoặc thông tin thẻ nhạy cảm.
