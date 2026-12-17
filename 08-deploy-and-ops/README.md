# 08 — Deploy & Ops (Script vận hành & triển khai)

Chứa `Makefile` dùng ở local và các Bash script dùng để đóng gói image lên Harbor và triển khai ứng dụng lên cụm K3s.

## Cấu trúc

```text
08-deploy-and-ops/
├── Makefile                  # Các lệnh rút gọn local: compose-check, up, lint/build frontend, test backend & E2E
└── scripts/
    ├── publish-harbor.sh     # Lấy code từ Git commit SHA -> build bundle image (linux/amd64) -> push lên Harbor
    ├── deploy-k3s-dev.sh     # Patch Kustomize (gắn image SHA + domain Ingress) -> kubectl apply & chờ rollout K3s
    └── README.md             # Ghi chú cách dùng các script triển khai
```

## Luồng phát hành bản mới (Release Flow)
1. **Build & Push (`publish-harbor.sh`):** Dùng `git archive` đóng gói đúng mã nguồn đã commit tại `HEAD` (hoặc 1 ref cụ thể), build theo `bundle.Dockerfile`, gắn tag đúng 40 ký tự Git SHA rồi đẩy lên Harbor (`<harbor-host>/microshop/microshop:<git-sha>`).
2. **Deploy (`deploy-k3s-dev.sh`):** Tự tạo `kustomization.yaml` tạm ghi đè tên/tag image và hostname Ingress, kiểm tra sẵn các Secret (`harbor-pull`, `microshop-runtime`, `mysql-root`, `microshop-tls`), sau đó `kubectl apply` và đợi StatefulSet MySQL + 4 Deployment sẵn sàng.
