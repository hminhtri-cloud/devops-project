# 03 — Containers (Docker & Docker Compose)

Chứa toàn bộ file đóng gói ứng dụng thành container image và file chạy toàn bộ hệ thống ở máy local.

## Cấu trúc

```text
03-containers/
├── dockerfiles/
│   ├── auth-service.Dockerfile        # Build riêng Auth Service (dùng cho Compose local)
│   ├── product-service.Dockerfile     # Build riêng Product Service (dùng cho Compose local)
│   ├── order-service.Dockerfile       # Build riêng Order Service (dùng cho Compose local)
│   ├── frontend.Dockerfile            # Multi-stage build React (Node) -> phục vụ bằng Nginx
│   ├── frontend.dockerignore          # Loại trừ node_modules, dist... khi build frontend
│   ├── bundle.Dockerfile              # Multi-stage gộp cả Frontend + 3 Backend vào 1 image duy nhất để đẩy lên Harbor/K3s
│   └── bundle.Dockerfile.dockerignore # File ignore đi kèm bundle.Dockerfile
└── docker-compose/
    ├── docker-compose.yml             # Chạy trọn bộ local: MySQL + db-setup + 3 service + Frontend
    └── .env.example                   # Mẫu biến môi trường (DB password, JWT_SECRET, INTERNAL_SERVICE_TOKEN)
```

## Điểm đáng chú ý
- **Local (Docker Compose):** Mỗi service có 1 `Dockerfile` riêng để dev và debug độc lập.
- **K3s (Harbor):** Dùng `bundle.Dockerfile` để đóng gói tất cả thành 1 image gắn tag Git SHA; mỗi Deployment trên K3s sẽ chạy cùng image này với command khởi động tương ứng cho từng service.
