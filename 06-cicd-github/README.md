# 06 — CI/CD (GitHub Actions)

Chứa pipeline kiểm thử tự động (CI) chạy trên GitHub Actions mỗi khi mở Pull Request hoặc push lên nhánh `develop` / `main`.

## Cấu trúc

```text
06-cicd-github/
├── github-actions/
│   └── ci.yml                    # Workflow MicroShop CI: kiểm tra toàn bộ backend, MySQL concurrency và frontend E2E
└── pr-template/
    └── PULL_REQUEST_TEMPLATE.md  # Mẫu checklist khi tạo Pull Request làm việc nhóm
```

## Các bước trong `ci.yml`
1. Kiểm tra cú pháp `docker-compose.yml` (`make compose-check`).
2. Build & khởi động toàn bộ stack bằng Docker Compose (`make up`).
3. Chạy unit test & integration test backend (`make test-backend`).
4. Tạo 2 database MySQL tạm (`inventory_test`, `order_test`) để test tranh chấp tồn kho (inventory concurrency) và idempotency/race condition thanh toán trên MySQL thật.
5. Cài Node.js 24, chạy ESLint, typecheck/build TypeScript và chạy Playwright E2E trên trình duyệt Chromium.
6. Nếu lỗi, tự động upload trace Playwright và in log Docker Compose để debug.
