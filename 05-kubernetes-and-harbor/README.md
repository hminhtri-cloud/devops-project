# 05 — Kubernetes (K3s) & Harbor Registry

Chứa cấu hình triển khai **Harbor Private Container Registry** (bằng Helm) và toàn bộ manifest triển khai ứng dụng MicroShop lên cụm **K3s** (bằng Kustomize).

## Cấu trúc

```text
05-kubernetes-and-harbor/
├── harbor-registry/
│   ├── install.sh           # Script tạo namespace harbor, TLS/admin Secret và cài Harbor qua Helm chart
│   └── values-dev.yaml      # Cấu hình Helm cho Harbor (Traefik Ingress + TLS + PVC local-path, tắt Trivy để nhẹ máy dev)
└── k3s-manifests/
    ├── kustomization.yaml   # Gom toàn bộ manifest vào namespace microshop & patch cấu hình chung cho backend
    ├── namespace.yaml       # Namespace microshop
    ├── mysql.yaml           # StatefulSet MySQL 8.4 kèm PVC local-path + headless Service
    ├── backend-defaults.yaml # Patch env/secret/probe chung cho 3 service backend
    ├── auth-service.yaml    # Deployment & Service cho Auth Service
    ├── product-service.yaml # Deployment & Service cho Product Service
    ├── order-service.yaml   # Deployment & Service cho Order Service
    ├── frontend.yaml        # Deployment & Service cho Frontend (Nginx)
    └── ingress.yaml         # Traefik Ingress + TLS routing truy cập từ bên ngoài vào website
```

## Ghi chú cho người mới
- **Harbor** chạy ngay trong cụm K3s (namespace `harbor`), dùng làm kho chứa private Docker image.
- **MicroShop** chạy trong namespace `microshop`: 4 Deployment (frontend + 3 backend) dùng chung 1 bundle image kéo từ Harbor bằng Secret `harbor-pull`, kết nối tới `StatefulSet` MySQL.
- Các thư mục placeholder chưa làm trong repo gốc (`base`, `local`, `staging`, `production`) đã được bỏ qua.
