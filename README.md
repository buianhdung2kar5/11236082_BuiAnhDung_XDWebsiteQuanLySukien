# Website quản lý sự kiện

Hệ thống hỗ trợ tìm kiếm sự kiện, đăng ký tham dự, quản lý vé, tuyển cộng tác viên và điểm danh bằng mã QR.

- **Khách và người tham dự** có thể tìm sự kiện, đăng ký tham gia, ứng tuyển cộng tác viên và quản lý vé trong hồ sơ cá nhân.
- **Ban tổ chức** có thể tạo và xuất bản sự kiện, cấu hình loại vé, duyệt đơn, điểm danh và xem thống kê.
- **Quản trị viên** có thể quản lý tài khoản, sự kiện, hồ sơ xác minh tổ chức và các gói dịch vụ.

## Cấu trúc repository

- [`events-backend/`](events-backend) cung cấp REST API tại `/api/v1`, xác thực, phân quyền và lưu dữ liệu trong PostgreSQL. Backend dùng Java 21, Spring Boot và Maven Wrapper, với các tầng nghiệp vụ theo Clean Architecture.
- [`refactor_events/`](refactor_events) là website cho khách, người tham dự và ban tổ chức. Dự án dùng Next.js, React, TypeScript và Tailwind CSS. Các yêu cầu từ trình duyệt đi qua `/api-proxy` của Next.js đến backend.
- [`adminevents/admin-events/`](adminevents/admin-events) là cổng quản trị dùng React, TypeScript và Create React App. Khi phát triển, dev server chuyển tiếp yêu cầu API đến backend tại cổng 8080.

## Chuẩn bị

- Git, Node.js từ 20.9 trở lên và npm.
- Docker với Docker Compose để chạy backend và PostgreSQL theo hướng dẫn bên dưới.
- Cấu hình Cloudinary và SePay, cùng một chuỗi bí mật JWT ngẫu nhiên dài ít nhất 64 ký tự.
- JDK 21 nếu chạy backend trực tiếp bằng Maven Wrapper.

### Lấy mã nguồn

Nếu ba thư mục trên đã có mã nguồn, chuyển sang phần khởi chạy. Khi clone mới, repo gốc lưu tham chiếu đến commit của từng dự án nhưng thiếu `.gitmodules`, nên cần clone riêng các dự án. Chạy trong thư mục gốc của repo vừa clone:

```powershell
git clone https://github.com/buianhdung2kar5/events-backend.git events-backend
git clone https://github.com/buianhdung2kar5/events.git refactor_events
git clone https://github.com/buianhdung2kar5/admin-events-fe.git adminevents/admin-events

git -C events-backend checkout --detach (git rev-parse HEAD:events-backend)
git -C refactor_events checkout --detach (git rev-parse HEAD:refactor_events)
git -C adminevents/admin-events checkout --detach (git rev-parse HEAD:adminevents/admin-events)
```

## Khởi chạy trên máy

Mỗi khối lệnh dưới đây bắt đầu từ thư mục gốc của repo. Dùng một cửa sổ terminal riêng cho mỗi giao diện.

### 1. Khởi động PostgreSQL và backend

Bật Docker, sau đó tạo tệp cấu hình từ mẫu:

```powershell
cd events-backend
Copy-Item .env.example .env
```

Mở `.env` và điền `SECRET_KEY`, ba biến `CLOUDINARY_*` và các biến `SEPAY_*` theo mẫu. Đặt `POSTGRES_PASSWORD` cho cơ sở dữ liệu mới và giữ `PORT=8080` để hai giao diện kết nối theo cấu hình bên dưới. Lưu thông tin bí mật trong tệp cấu hình cục bộ đã được Git bỏ qua.

```powershell
docker compose up -d --build
docker compose ps
docker compose logs -f backend
```

Compose tạo database mặc định `events_db`. Khi backend khởi động xong, mở [Swagger UI](http://localhost:8080/swagger-ui/index.html) hoặc thử API công khai tại [http://localhost:8080/api/v1/public/events](http://localhost:8080/api/v1/public/events). Database mới có thể trả danh sách sự kiện rỗng.

<details>
<summary>Chạy backend bằng Maven Wrapper</summary>

Dùng cách này khi phát triển Java. Chuẩn bị PostgreSQL đang chạy với database `events_db_dev` tại `localhost:5432` và user `postgres`, hoặc đặt `DATABASE_URL` và `DATABASE_USER` theo PostgreSQL của bạn.

```powershell
cd events-backend
Copy-Item application-local.example.yaml application-local.yaml
```

Điền mật khẩu PostgreSQL, JWT secret, Cloudinary và SePay trong `application-local.yaml`. Có thể để trống khóa Gemini nếu chưa dùng tính năng AI điền biểu mẫu. Từ cùng thư mục, chạy:

```powershell
.\mvnw.cmd spring-boot:run
```

Trên macOS hoặc Linux, dùng `./mvnw spring-boot:run`. Nhánh cấu hình cục bộ mặc định dùng các profile `dev,local`.

</details>

### 2. Chạy website sự kiện

```powershell
cd refactor_events
npm ci
```

Tạo tệp `refactor_events/.env.local` với nội dung sau:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
```

Chạy `npm run dev` trong cùng thư mục. Mở [http://localhost:3000](http://localhost:3000), vào [/events](http://localhost:3000/events) để xem danh sách sự kiện. Dùng trang [/register](http://localhost:3000/register) để tạo tài khoản cá nhân hoặc tổ chức. Sau khi đăng nhập, khu vực người dùng nằm ở `/profile` và khu vực ban tổ chức ở `/org`.

### 3. Chạy cổng quản trị

```powershell
cd adminevents/admin-events
npm ci --legacy-peer-deps
Copy-Item .env.example .env.development.local
$env:PORT = '3001'
npm start
```

Mở [http://localhost:3001](http://localhost:3001). Tệp mẫu đặt `REACT_APP_API_URL=/api/v1` để dùng proxy đến backend và `REACT_APP_PUBLIC_SITE_URL=http://localhost:3000` để mở liên kết sang website sự kiện.

Nếu database chưa có tài khoản `ADMIN`, đợi backend tạo các bảng rồi mở [script tạo tài khoản quản trị](events-backend/db/manual/2026-10-19_create_admin_account.sql) trong trình chạy SQL. Điền email và mật khẩu tối thiểu 8 ký tự ở khối tham số, chạy toàn bộ script trên database mà backend đang dùng, rồi đăng nhập. Nếu chỉnh script trực tiếp trong repo, trả tham số về giá trị ban đầu sau khi chạy.

## Kiểm tra và dừng dịch vụ

- Nếu giao diện mở được nhưng lỗi tải dữ liệu, thử API công khai ở bước 1 trước. Kiểm tra URL API kết thúc bằng `/api/v1`, rồi khởi động lại giao diện sau khi đổi biến môi trường.
- Nếu backend báo lỗi kết nối PostgreSQL, kiểm tra tên database, tài khoản, mật khẩu và cổng. Dùng `docker compose logs backend postgres` trong `events-backend` để xem log khi chạy bằng Compose.
- Dùng `Ctrl+C` để dừng các dev server hoặc backend chạy bằng Maven. Với Docker Compose, chạy `docker compose down` trong `events-backend` để dừng dịch vụ và giữ dữ liệu PostgreSQL trong volume.

## Tài liệu chi tiết

- [Backend và nghiệp vụ](events-backend/README.md) và [sơ đồ package PlantUML](events-backend/docs/PACKAGE_DIAGRAM.puml).
- [Website sự kiện và hướng dẫn triển khai](refactor_events/README.md).
- [Cổng quản trị và hướng dẫn triển khai](adminevents/admin-events/README.md).
