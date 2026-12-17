# 07 — Testing (Kiểm thử tự động)

Gom toàn bộ các lớp kiểm thử tự động của hệ thống: từ unit test từng microservice, integration test liên service, cho đến E2E test trên trình duyệt.

## Cấu trúc

```text
07-testing/
├── backend-unit/
│   ├── auth-service/             # test_auth_api.py, test_foundation.py (đăng ký, JWT, duyệt/suspend seller)
│   ├── product-service/          # test_product_api.py, test_inventory.py (CRUD, phân quyền, khóa tồn kho)
│   └── order-service/            # test_order_api.py (đặt hàng, hủy đơn, thanh toán mô phỏng, idempotency)
├── integration/
│   └── test_checkout_integration.py  # Test luồng checkout xuyên suốt giữa Order <-> Product <-> Auth
└── frontend-e2e-playwright/
    ├── playwright.config.ts      # Cấu hình Playwright chạy Chromium
    └── tests/
        ├── cart-and-layout.spec.ts   # Test giỏ hàng localStorage & bố cục 3 khu vực
        └── marketplace.spec.ts       # Test luồng đăng nhập, duyệt seller, quản lý sản phẩm & proxy API
```

## Ghi chú
- Unit test backend chạy trên SQLite in-memory (và hỗ trợ test concurrency trên MySQL thật trong CI) nên không đụng vào dữ liệu local.
- Chi tiết chiến lược kiểm thử xem thêm tại `09-docs/test-strategy.md`.
