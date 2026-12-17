# 01 — App Code (Mã nguồn ứng dụng)

Thư mục này chứa toàn bộ mã nguồn nghiệp vụ của sàn thương mại điện tử **MicroShop**, tách riêng backend microservices và frontend web.

## Cấu trúc

```text
01-app-code/
├── backend-fastapi/
│   ├── auth-service/      # Đăng ký, đăng nhập (JWT), phân quyền customer/seller/admin, duyệt hồ sơ seller
│   ├── product-service/   # Catalog sản phẩm công khai, quản lý sản phẩm seller, kiểm duyệt admin, giữ/hoàn tồn kho
│   └── order-service/     # Tạo/xem/hủy đơn hàng, thanh toán mô phỏng, đồng bộ tồn kho với product-service
└── frontend-react/        # Giao diện web React 19 + TypeScript + Vite (storefront, giỏ hàng, kênh seller & admin)
```

## Công nghệ chính
- **Backend:** Python 3.12, FastAPI, SQLAlchemy, PyMySQL, JWT (`auth-service` là nguồn xác thực trung tâm).
- **Frontend:** React 19, TypeScript, Vite, React Router.
