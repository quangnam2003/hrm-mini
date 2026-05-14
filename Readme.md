# HRM Mini - Hệ thống Quản trị Nhân sự

Hệ thống quản trị nguồn nhân lực tập trung.

## Yêu cầu hệ thống

- Docker phiên bản 20.10 trở lên
- Docker Compose phiên bản 2.0 trở lên
- Các port 3000, 3307, 8000 chưa được sử dụng

## Hướng dẫn cài đặt

### Bước 1: Tạo file .env

Sao chép file mẫu và chỉnh sửa cấu hình:

```bash
cp .env.example .env
```

Mở file `.env` và cập nhật các giá trị sau:

```env
# Tạo NEXTAUTH_SECRET bằng lệnh:
# openssl rand -base64 32
NEXTAUTH_SECRET=<paste_giá_trị_vừa_tạo>

# Tạo JWT_SECRET bằng lệnh:
# openssl rand -base64 32
JWT_SECRET=<paste_giá_trị_vừa_tạo>

# Public API URL khi truy cập từ trình duyệt
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

### Bước 2: Kéo Docker images

```bash
docker compose pull
```

### Bước 3: Khởi động tất cả containers

```bash
docker compose up -d
```

Kiểm tra trạng thái containers:

```bash
docker compose ps
```

Tất cả 4 containers phải ở trạng thái "running":
- hrm-mini-database
- hrm-mini-backend
- hrm-mini-frontend
- hrm-mini-nginx

### Bước 4: Đợi database sẵn sàng

Đợi khoảng 10-15 giây để MySQL khởi động hoàn tất, sau đó kiểm tra:

```bash
docker compose logs database | tail -5
```

Khi thấy dòng "ready for connections" là database đã sẵn sàng.

### Bước 5: Chạy migrate database

```bash
docker exec hrm-mini-backend php artisan migrate --force
```

### Bước 6: Chạy seed dữ liệu mẫu

```bash
docker exec hrm-mini-backend php artisan db:seed --force
```

### Bước 7: Truy cập ứng dụng

Mở trình duyệt và truy cập:

```
http://localhost
```

Hoặc truy cập trực tiếp frontend:

```
http://localhost:3000
```

### Bước 8: Đăng nhập

Sử dụng tài khoản admin mặc định:

- Email: admin@gmail.com
- Mật khẩu: 123456

## Xử lý sự cố

### Lỗi "Connection refused" khi đăng nhập

Kiểm tra frontend có đang chạy không:

```bash
docker compose logs frontend --tail=20
```

Nếu có lỗi, khởi động lại:

```bash
docker compose restart frontend
```

### Lỗi "Table not found"

Chạy lại migrate:

```bash
docker exec hrm-mini-backend php artisan migrate --force
```

### Lỗi "401 Unauthorized" khi đăng nhập

1. Kiểm tra log frontend. Nếu thấy lỗi `ENOTFOUND host.docker.internal`, frontend đang gọi sai hostname API trong Docker:

```bash
docker compose logs frontend --tail=50
```

Stack Docker trong repo đã được cấu hình để frontend gọi API qua hostname nội bộ `nginx`.

2. Kiểm tra database đã được seed chưa:

```bash
docker exec hrm-mini-database mysql -u laravel -proot hrm_mini -e "SELECT email FROM users LIMIT 5;"
```

3. Nếu không có dữ liệu, chạy seed:

```bash
docker exec hrm-mini-backend php artisan db:seed --force
```

### Lỗi port đã được sử dụng

Kiểm tra port nào đang bị chiếm:

```bash
sudo lsof -i :80
sudo lsof -i :3000
```

Dừng process đang chiếm port hoặc thay đổi port trong docker-compose.yml.


