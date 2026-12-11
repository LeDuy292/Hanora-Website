# Các màn hình học tập

Mở `/login` để đăng nhập. Các đường dẫn bên dưới được dùng sau tên miền của Hanora. Khi khách truy cập một trang học tập, ứng dụng chuyển đến trang đăng nhập.

| Bạn muốn | Đường dẫn |
| --- | --- |
| Xem tổng quan học tập | `/dashboard` |
| Mở thư viện tài liệu | `/library` |
| Mở trình đọc | `/reader` |
| Mở lại một tài liệu cụ thể | `/reader/:id` |
| Xem từ vựng hoặc ôn bằng thẻ ghi nhớ | `/vocabulary`, `/flashcards` |
| Chọn bài phát âm hoặc mở một bài luyện cụ thể | `/pronunciation`, `/pronunciation/practice/:id` |
| Làm bài kiểm tra | `/quiz` |
| Xem lại lịch sử luyện tập | `/practice/history` |
| Xem hồ sơ cá nhân | `/profile` |

Trong các đường dẫn có `:id`, dùng mã của tài liệu hoặc bài luyện tương ứng. Hai đường dẫn cũ vẫn hoạt động qua chuyển hướng. Đường dẫn `/upload` mở trình đọc và `/progress` mở trang tổng quan.

Trang `/admin` dành cho tài khoản có vai trò `Admin`. Nếu người học đã đăng nhập mở đường dẫn này, ứng dụng đưa họ về `/dashboard`.

Xem [bảng định tuyến](../Frontend/src/routes/AppRoutes.jsx) và [quy tắc truy cập phía giao diện](../Frontend/src/routes/ProtectedRoute.jsx) khi cập nhật tài liệu này.
