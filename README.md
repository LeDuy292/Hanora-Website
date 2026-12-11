# Hanora

Hanora là ứng dụng web hỗ trợ học tiếng Trung. Người học có thể đọc tài liệu, ôn từ vựng bằng thẻ ghi nhớ, luyện phát âm và xem lại lịch sử luyện tập.

- [Chạy Hanora trên máy](docs/chay-tren-may.md) hướng dẫn khởi động giao diện React và kết nối với API ASP.NET Core.
- [Các màn hình học tập](docs/man-hinh-hoc-tap.md) liệt kê đường dẫn theo nhu cầu của người học và mô tả cách ứng dụng xử lý quyền truy cập.

## Tìm mã nguồn

| Khi cần thay đổi | Bắt đầu ở |
| --- | --- |
| Màn hình hoặc đường dẫn trên web | [Các trang React](Frontend/src/pages) và [bảng định tuyến](Frontend/src/routes/AppRoutes.jsx) |
| API cho tài liệu, từ vựng hoặc bài kiểm tra | [Các controller](Backend/Hanora/Controllers) |
| Cấu hình kết nối PostgreSQL, xác thực JWT hoặc SignalR | [Điểm khởi động API](Backend/Hanora/Program.cs) |
