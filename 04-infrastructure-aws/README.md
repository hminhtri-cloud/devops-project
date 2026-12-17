# 04 — Infrastructure AWS (Terraform + Ansible)

Chứa hạ tầng cloud dưới dạng code (**IaC**) bằng Terraform và tự động cấu hình máy chủ (**Configuration Management**) bằng Ansible.

## Cấu trúc

```text
04-infrastructure-aws/
├── terraform/
│   ├── environments/dev/    # Khai báo môi trường dev: ghép 3 module & tự sinh file ansible/inventory.ini
│   └── modules/
│       ├── vpc/             # Tạo VPC, public subnet, Internet Gateway, route table
│       ├── security_group/  # Mở các port cần thiết (SSH 22, HTTP/HTTPS 80/443, K3s 6443, nội bộ cụm...)
│       └── ec2/             # Tạo 3 máy chủ Ubuntu 24.04 (1 k3s-server + 2 k3s-worker)
└── ansible/
    ├── ansible.cfg          # Cấu hình mặc định của Ansible
    ├── inventory.ini        # Danh sách IP 3 node K3s (mẫu được sinh tự động bởi Terraform)
    └── playbooks/
        ├── install-k3s.yml        # Cài K3s server lên master, lấy join token và nối 2 worker vào cụm
        └── configure-harbor-ca.yml # Cài CA certificate của Harbor vào containerd trên cả 3 node K3s
```

## Luồng phối hợp Terraform -> Ansible
1. **Terraform** tạo hạ tầng mạng & 3 EC2 trên AWS (`ap-southeast-2`), sau đó tự ghi IP các máy ảo ra `ansible/inventory.ini`.
2. **Ansible** đọc `inventory.ini` để SSH vào cả 3 máy, cài hoàn chỉnh cụm **K3s** và cấu hình để K3s tin cậy chứng chỉ TLS của **Harbor**.

> *Lưu ý:* Các file local như `.terraform/` (binary provider) và `terraform.tfstate*` đã được bỏ qua vì không nên commit/chia sẻ.
