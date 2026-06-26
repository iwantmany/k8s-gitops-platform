# Kubernetes 클러스터 구성

## 구성 특징

- control-plane 3대가 workload도 겸하는 구조
- 별도 worker node 없음 (소규모 환경)
- 노드 1대 장애 시 나머지 2대로 클러스터 유지

---

## 사전 작업 (전 노드 공통)

```bash
# swap 비활성화 (K8s 필수 요건)
swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab

# 커널 모듈 로드
cat <<EOF | tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
modprobe overlay
modprobe br_netfilter

# 네트워크 설정
cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system

# containerd 설치 및 설정
apt install -y containerd
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd

# kubeadm, kubelet, kubectl 설치
apt install -y kubeadm kubelet kubectl
```

---

## 클러스터 초기화 (첫 번째 노드)

```bash
kubeadm init \
  --control-plane-endpoint "10.77.123.110:6443" \
  --pod-network-cidr=192.168.0.0/16 \
  --upload-certs

# kubeconfig 설정
mkdir -p $HOME/.kube
cp /etc/kubernetes/admin.conf $HOME/.kube/config

# control-plane taint 제거 (workload 실행 허용)
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

---

## 나머지 노드 합류

```bash
# kubeadm init 결과에 나온 명령어 실행
kubeadm join 10.77.123.110:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <cert-key>
```

---

## Ceph CSI Driver 설치

K8s에서 Ceph PVC를 사용하기 위한 드라이버

```bash
helm repo add ceph-csi https://ceph.github.io/csi-charts
helm install ceph-csi-rbd ceph-csi/ceph-csi-rbd -n kube-system
helm install ceph-csi-cephfs ceph-csi/ceph-csi-cephfs -n kube-system
```

---

## 주요 운영 명령어

```bash
# 노드 상태 확인
kubectl get nodes -o wide
kubectl describe node <node명>

# 전체 Pod 확인
kubectl get pods -A

# 비정상 Pod만 필터
kubectl get pods -A | grep -v -E "Running|Completed"

# 리소스 사용량 (metrics-server 필요)
kubectl top nodes
kubectl top pods -A

# metrics-server 설치
wget https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
sed -i '/- --metric-resolution/a\        - --kubelet-insecure-tls' components.yaml
kubectl apply -f components.yaml
```

---

## 버전 정보

| 항목 | 버전 |
|---|---|
| Kubernetes | v1.33.1 |
| containerd | v2.2.1 |
| OS | Ubuntu 24.04.4 |
| Pod CIDR | 192.168.0.0/16 |
