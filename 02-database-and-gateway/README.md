# 02 — Database & Gateway

Chứa cấu hình khởi tạo cơ sở dữ liệu MySQL và cấu hình Nginx làm reverse proxy / web server cho ứng dụng.

## Cấu trúc

```text
02-database-and-gateway/
├── mysql/
│   ├── init-product-db.sh   # Tạo database product_db và cấp quyền cho user ứng dụng
│   └── init-order-db.sh     # Tạo database order_db và cấp quyền cho user ứng dụng
└── nginx-gateway/
    └── nginx.conf           # Phục vụ static build của React SPA và reverse proxy /api/* tới đúng microservice
```

## Ghi chú cho người mới
- Hệ thống dùng **1 instance MySQL 8.4** nhưng tách thành **3 database logic độc lập** (`auth_db`, `product_db`, `order_db`) theo nguyên tắc database-per-service.
- `nginx.conf` đóng vai trò cổng vào chung (gateway): trình duyệt chỉ cần gọi cùng domain, Nginx sẽ tự chuyển request `/api/auth/*`, `/api/products/*`, `/api/orders/*` vào các service backend tương ứng.
