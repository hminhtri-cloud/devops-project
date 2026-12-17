# Triển khai Microshop trên 3 EC2 với K3s

Môi trường dev gồm một K3s server và hai agent. Harbor chạy trong namespace `harbor`. Namespace `microshop` có bốn Deployment dùng chung một image theo Git SHA và một MySQL StatefulSet với PVC `local-path`.

Chạy các lệnh từ Bash trên Linux hoặc WSL. Máy vận hành cần Terraform, Ansible, Helm, kubectl, SSH, Python 3 và OpenSSL. Máy build cần Docker chạy được container Linux, Git và tar. Mở một shell tại gốc repo để giữ các biến giữa các bước.

## 1. Tạo 3 EC2 và cài K3s

Terraform mặc định dùng region `ap-southeast-2` và EC2 key pair `test`. Chuẩn bị AWS credentials và private key tương ứng ở `~/.ssh/test.pem`. Security group mặc định cho phép kết nối SSH đến cổng 22 từ mọi IPv4 qua `admin_cidr = "0.0.0.0/0"`.

```bash
REPO="$PWD"
TF_DIR="$REPO/infrastructure/aws/terraform/environments/dev"
ANSIBLE_DIR="$REPO/infrastructure/aws/ansible"

terraform -chdir="$TF_DIR" init
terraform -chdir="$TF_DIR" plan
# Chạy apply sau khi xem plan.
terraform -chdir="$TF_DIR" apply

INVENTORY=$(terraform -chdir="$TF_DIR" output -raw inventory_path)
SERVER_IP=$(terraform -chdir="$TF_DIR" output -json public_ips |
  python3 -c 'import json, sys; print(json.load(sys.stdin)["k3s-server"])')
cd "$ANSIBLE_DIR"
# Xác minh SSH host key của các VM trước khi chấp nhận lần đầu.
ansible -i "$INVENTORY" k3s_cluster -m ping
ansible-playbook -i "$INVENTORY" playbooks/install-k3s.yml
cd "$REPO"
```

Truy cập API qua SSH tunnel. Kubeconfig chứa thông tin xác thực, nên lưu ngoài repo.

```bash
umask 077
mkdir -p "$HOME/.kube"
export KUBECONFIG="$HOME/.kube/microshop-dev.yaml"
ssh -i "$HOME/.ssh/test.pem" "ubuntu@$SERVER_IP" \
  'sudo cat /etc/rancher/k3s/k3s.yaml' > "$KUBECONFIG"
ssh -i "$HOME/.ssh/test.pem" -fNT -o ExitOnForwardFailure=yes \
  -L 16443:127.0.0.1:6443 "ubuntu@$SERVER_IP"
kubectl config set-cluster default --server=https://127.0.0.1:16443
kubectl get nodes -o wide
kubectl get ingressclass traefik
kubectl get storageclass local-path
```

Tiếp tục khi cả ba node đã `Ready`.

## 2. Cài Harbor vào K3s

Tạo DNS cho hai hostname bên dưới và trỏ chúng đến public IP của node nhận lưu lượng Traefik trên cổng 443. Máy build và cả ba node phải truy cập được hostname Harbor qua HTTPS. Chuẩn bị chứng chỉ hợp lệ cho từng hostname hoặc dùng chứng chỉ wildcard bao phủ cả hai.

```bash
HARBOR_HOST=harbor.example.com
APP_HOST=shop.example.com
HARBOR_CERT=/absolute/path/to/harbor-fullchain.pem
HARBOR_KEY=/absolute/path/to/harbor-key.pem
APP_CERT=/absolute/path/to/shop-fullchain.pem
APP_KEY=/absolute/path/to/shop-key.pem

bash infrastructure/aws/harbor/install.sh "$HARBOR_HOST" "$HARBOR_CERT" "$HARBOR_KEY"
```

Script tạo namespace `harbor`, áp dụng Secret TLS và cài Harbor bằng Helm. Nhập mật khẩu `admin` khi script hỏi ở lần đầu. Khi chạy lại, script dùng Secret mật khẩu hiện có và đợi Helm hoàn tất. Nếu Secret `harbor-tls` đã được tạo trong cụm, bạn có thể chạy script chỉ với `"$HARBOR_HOST"`.

Nếu dùng CA riêng, thêm **chứng chỉ công khai của CA** vào trust store của máy chạy Docker và chạy playbook sau. Playbook cấu hình containerd và khởi động lại từng node K3s để nạp CA.

```bash
(
  cd "$ANSIBLE_DIR"
  ansible-playbook -i "$INVENTORY" playbooks/configure-harbor-ca.yml \
    -e "harbor_host=$HARBOR_HOST" -e "harbor_ca_source=/absolute/path/to/harbor-ca.crt"
)
```

Mở Harbor, đăng nhập bằng `admin`, tạo project private `microshop`. Tạo một project robot account có quyền **Pull Repository** và **Push Repository** để publish, và một robot account chỉ có quyền **Pull Repository** cho K3s.

## 3. Build và push một image

Script build từ các file đã commit tại ref chỉ định. Commit Dockerfile bundle và file ignore vào nhánh local trước lần publish đầu tiên để tag SHA xác định cả mã ứng dụng lẫn công thức build.

```bash
docker info
docker login "$HARBOR_HOST" # Dùng robot account có quyền push.
bash deploy/scripts/publish-harbor.sh "$HARBOR_HOST" HEAD
IMAGE="$HARBOR_HOST/microshop/microshop:$(git rev-parse HEAD)"
```

Kiểm tra tag đã xuất hiện trong Harbor. Có thể build thử từ working tree trước khi commit bằng `docker build --platform linux/amd64 -f infrastructure/docker/Dockerfile.bundle -t microshop:dev .`.

## 4. Tạo Secret và triển khai website

Chạy khối dưới đây sau khi tạo robot account chỉ có quyền pull. Nếu dùng lại PVC MySQL, giữ các Secret MySQL đã dùng để khởi tạo dữ liệu. Khối này tạo mật khẩu mới khi Secret tương ứng chưa tồn tại.

```bash
(
  set -euo pipefail
  umask 077
  bootstrap_dir=$(mktemp -d)
  trap 'rm -rf -- "$bootstrap_dir"' EXIT

  kubectl create namespace microshop --dry-run=client -o yaml | kubectl apply -f -
  kubectl -n microshop create secret tls microshop-tls --cert="$APP_CERT" --key="$APP_KEY" \
    --dry-run=client -o yaml | kubectl apply --server-side -f -

  if [[ -z "$(kubectl -n microshop get secret mysql-root --ignore-not-found -o name)" ]]; then
    printf 'MYSQL_ROOT_PASSWORD=%s\n' "$(openssl rand -hex 32)" > "$bootstrap_dir/root.env"
    kubectl -n microshop create secret generic mysql-root --from-env-file="$bootstrap_dir/root.env"
  fi
  if [[ -z "$(kubectl -n microshop get secret microshop-runtime --ignore-not-found -o name)" ]]; then
    printf '%s=%s\n' MYSQL_PASSWORD "$(openssl rand -hex 32)" \
      JWT_SECRET "$(openssl rand -hex 32)" INTERNAL_SERVICE_TOKEN "$(openssl rand -hex 32)" \
      > "$bootstrap_dir/runtime.env"
    kubectl -n microshop create secret generic microshop-runtime --from-env-file="$bootstrap_dir/runtime.env"
  fi

  read -rp 'Harbor pull robot username: ' pull_robot
  python3 - "$HARBOR_HOST" "$pull_robot" "$bootstrap_dir/pull.json" <<'PY'
import base64
import getpass
import json
import sys

host, username, path = sys.argv[1:]
token = getpass.getpass("Harbor pull robot token: ")
if not username or not token:
    raise SystemExit("Harbor robot username and token are required")
auth = base64.b64encode(f"{username}:{token}".encode()).decode()
with open(path, "w", encoding="utf-8") as output:
    json.dump({"auths": {host: {"auth": auth}}}, output)
PY
  kubectl -n microshop create secret generic harbor-pull \
    --type=kubernetes.io/dockerconfigjson --from-file=".dockerconfigjson=$bootstrap_dir/pull.json" \
    --dry-run=client -o yaml | kubectl apply --server-side -f -
)

bash deploy/scripts/deploy-k3s-dev.sh "$IMAGE" "$APP_HOST"
kubectl -n microshop get pods,svc,ingress,pvc -o wide
curl --fail --show-error "https://$APP_HOST/"
curl --fail --show-error "https://$APP_HOST/api/products"
```

Sau đó mở website để thử đăng nhập, xem sản phẩm và đặt hàng. Harbor và MySQL dùng lưu trữ gắn với node qua `local-path`, nên sao lưu dữ liệu trước khi thay hoặc hủy node. Khi nâng phiên bản, push SHA mới rồi chạy lại script deploy với địa chỉ image mới.
