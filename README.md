# MicroShop (Son) — DevOps Project theo từng công nghệ

Thư mục này tổ chức lại toàn bộ mã nguồn và cấu hình **đã triển khai thực tế** từ đồ án MicroShop (`~/Downloads/microshop`) theo từng nhóm công nghệ DevOps, giúp người mới dễ đọc, dễ học và dễ hình dung từng mắt xích từ code ứng dụng đến hạ tầng AWS + K3s + Harbor.

> **Lưu ý:**
> - Thư mục này phục vụ **đọc hiểu & học tập theo từng công nghệ**. Nếu cần chạy lệnh trực tiếp với đường dẫn gốc (`docker compose up`, `terraform apply`, `ansible-playbook`...), hãy chạy từ repo gốc `~/Downloads/microshop`.
> - Các thành phần chưa triển khai thật (như `deploy/compose/` trống, `deploy/kubernetes/base` và overlays `local/staging/production` mới là placeholder) cùng các file tạm/nhạy cảm (`.terraform/`, `terraform.tfstate*`, `node_modules/`, `__pycache__/`, `dist/`) đã được **bỏ qua**.

---

## Bản đồ cây thư mục

```text
son-devops-project/
├── 01-app-code/               # Code ứng dụng: 3 microservice Python FastAPI + Web React/TypeScript
├── 02-database-and-gateway/   # Script khởi tạo MySQL DB + Cấu hình Nginx Reverse Proxy
├── 03-containers/             # Dockerfiles (lẻ + bundle) và Docker Compose chạy local
├── 04-infrastructure-aws/     # Hạ tầng AWS bằng Terraform (VPC, SG, 3 EC2) + Ansible (cài K3s & Harbor CA)
├── 05-kubernetes-and-harbor/  # Private Registry Harbor (Helm) + Kubernetes/K3s manifests (Kustomize)
├── 06-cicd-github/            # GitHub Actions CI pipeline + PR template
├── 07-testing/                # Unit test backend, Integration test và Playwright E2E test
├── 08-deploy-and-ops/         # Makefile chạy local & Bash script build/push Harbor, deploy lên K3s
└── 09-docs/                   # Tài liệu triển khai K3s, thiết kế API, kiến trúc & Git workflow
```

---

## Luồng hoạt động DevOps tổng thể

```text
[1. Code ứng dụng] (01-app-code) + [2. DB & Nginx] (02-database-and-gateway)
        │
        ▼
[3. Đóng gói Container] (03-containers: Dockerfile lẻ chạy Compose local, bundle.Dockerfile cho K3s)
        │
        ▼
[4. CI Tự động] (06-cicd-github: GitHub Actions chạy 07-testing: unittest + MySQL concurrency + Playwright E2E)
        │
        ▼
[5. Dựng Hạ tầng Cloud & Cụm K3s] (04-infrastructure-aws)
        ├── Terraform: tạo VPC, Security Group, 3 EC2 (1 k3s-server + 2 k3s-worker) & xuất inventory.ini
        └── Ansible: cài đặt cụm K3s lên 3 EC2 và cấu hình tin cậy chứng chỉ CA của Harbor
        │
        ▼
[6. Private Registry & Triển khai K3s] (05-kubernetes-and-harbor + 08-deploy-and-ops)
        ├── Helm (harbor-registry/install.sh): cài Harbor private registry lên cụm K3s (TLS + Traefik)
        ├── publish-harbor.sh: build 1 bundle image gắn tag Git SHA rồi push lên Harbor
        └── deploy-k3s-dev.sh: render Kustomize (k3s-manifests) với tag SHA mới và rollout lên namespace microshop
```

---

## Gợi ý thứ tự đọc cho người mới

1. **`01-app-code/`** và **`02-database-and-gateway/`**: Hiểu ứng dụng có những service nào và Nginx định tuyến `/api/*` ra sao.
2. **`03-containers/`**: Xem cách đóng gói Docker image cho từng service (local) và cách gom thành 1 `bundle.Dockerfile` (cho K3s), cùng `docker-compose.yml`.
3. **`07-testing/`** rồi sang **`06-cicd-github/`**: Xem bộ test tự động và cách GitHub Actions chạy toàn bộ pipeline kiểm thử khi tạo PR/push code.
4. **`04-infrastructure-aws/`**: Đọc Terraform để hiểu cách tạo 3 máy ảo EC2 trên AWS, rồi đọc Ansible để xem cách tự động cài K3s lên 3 máy đó.
5. **`05-kubernetes-and-harbor/`** và **`08-deploy-and-ops/`**: Xem cách cài Harbor Registry bằng Helm, đóng gói/push image và deploy hệ thống lên K3s bằng Kustomize.
6. **`09-docs/`**: Đọc `K3S_DEV_DEPLOYMENT.md` nếu muốn xem từng lệnh triển khai thực tế từ đầu đến cuối.
# devops-project
