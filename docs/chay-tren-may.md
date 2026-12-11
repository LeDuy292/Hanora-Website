# Chạy Hanora trên máy

Các lệnh dưới đây bắt đầu từ thư mục gốc của repo. Dùng hai cửa sổ terminal để chạy API và giao diện cùng lúc.

## Khởi động API

Cài .NET 8 SDK và chuẩn bị một cơ sở dữ liệu PostgreSQL dành cho phát triển. Đặt biến môi trường `ConnectionStrings__DefaultConnection` thành chuỗi kết nối của cơ sở dữ liệu đó trong terminal chạy API. Với xác thực JWT, các khóa cấu hình là `Jwt:Key`, `Jwt:Issuer` và `Jwt:Audience`. Khi cấu hình bằng biến môi trường, thay dấu hai chấm bằng hai dấu gạch dưới.

```sh
dotnet run --project Backend/Hanora/Hanora.csproj --launch-profile http
```

Profile `http` chạy API ở cổng 5187 trong môi trường Development. Mở [Swagger trên máy](http://localhost:5187/swagger) để xem các endpoint và thử gửi yêu cầu.

## Khởi động giao diện

Dùng Node.js 22.12 trở lên và npm. Trong terminal thứ hai, chạy các lệnh sau.

```sh
cd Frontend
npm ci
npm run dev
```

Mở địa chỉ Vite in ra trong terminal. Để trỏ giao diện về API vừa chạy, đặt các giá trị sau trong `Frontend/.env.local`, sau đó khởi động lại Vite.

```dotenv
VITE_API_BASE_URL=http://localhost:5187/api
VITE_API_URL=http://localhost:5187
```

Biến đầu tiên là địa chỉ cho các yêu cầu REST. Tính năng trò chuyện dùng biến thứ hai làm địa chỉ gốc để kết nối SignalR tại `/communityhub`.

## Kiểm tra giao diện trước khi gửi thay đổi

Từ thư mục `Frontend`, chạy `npm run lint` để kiểm tra mã và `npm run build` để tạo bản build. Sau khi build thành công, dùng `npm run preview` để mở bản vừa tạo.
