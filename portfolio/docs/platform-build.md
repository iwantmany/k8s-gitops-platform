# K8s GitOps 플랫폼 구축

## 개요

사내 IDC에 Kubernetes 기반 GitOps 플랫폼을 구축했습니다.
물리 서버 3대(Proxmox)를 기반으로 K8s 클러스터를 구성하고, Gitea → Harbor → ArgoCD로 이어지는 GitOps 파이프라인을 구현했습니다.

---

## 구축 환경

| 항목 | 내용 |
|---|---|
| 물리 서버 | 3대 (Proxmox VE) |
| K8s 노드 | 3대 (control-plane 겸 workload) |
| K8s 버전 | v1.33.1 |
| OS | Ubuntu 24.04 |
| 컨테이너 런타임 | containerd v2.2.1 |

---

## 구축 순서

### 1. Proxmox 클러스터 구성

물리 서버 3대에 Proxmox VE를 설치하고 클러스터를 구성했습니다.

```bash
# 첫 번째 노드에서 클러스터 생성
pvecm create gj-cluster

# 나머지 노드에서 합류
pvecm add <pve01-ip>

# 상태 확인
pvecm status
```

### 2. Ceph 스토리지 구성

Proxmox 내장 Ceph를 활용해 분산 스토리지를 구성했습니다.

```bash
pveceph install
pveceph init --network <storage-network>
pveceph createmon
pveceph createosd /dev/sdb
pveceph createpool ceph-pool
```

**StorageClass 두 종류:**
- `ceph-rbd` : Block 스토리지, ReadWriteOnce (DB, 단일 Pod)
- `ceph-fs` : File 스토리지, ReadWriteMany (Gitea 저장소 등)

### 3. K8s 클러스터 구성 (kubeadm)

Cloud-init 기반 Ubuntu VM 3대를 생성하고 kubeadm으로 K8s 클러스터를 구성했습니다.

```bash
# 사전 작업 (전 노드)
swapoff -a
modprobe overlay && modprobe br_netfilter

# 클러스터 초기화 (첫 번째 노드)
kubeadm init \
  --control-plane-endpoint "<VIP>:6443" \
  --pod-network-cidr=192.168.0.0/16 \
  --upload-certs

# 나머지 노드 합류
kubeadm join <VIP>:6443 \
  --control-plane \
  --token <token> \
  --certificate-key <cert-key>

# control-plane taint 제거 (workload 실행 허용)
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

### 4. 네트워크 구성

```bash
# Calico CNI
kubectl apply -f calico.yaml

# kube-vip (control-plane HA)
kubectl apply -f kube-vip-ds.yaml

# MetalLB (단일 VIP)
kubectl apply -f metallb.yaml
kubectl apply -f ipaddresspool.yaml

# ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  -n ingress-nginx \
  -f ingress-nginx-values.yaml
```

**설계 포인트:**
- MetalLB L2 모드로 단일 VIP 할당
- ingress-nginx가 path 기반 라우팅 처리
- 모든 HTTP 서비스가 하나의 IP로 진입

### 5. Ceph CSI Driver

K8s에서 Ceph PVC를 사용하기 위한 CSI Driver를 설치했습니다.

```bash
helm install ceph-csi-rbd ceph-csi/ceph-csi-rbd -n kube-system
helm install ceph-csi-cephfs ceph-csi/ceph-csi-cephfs -n kube-system
```

### 6. Harbor (Container Registry)

self-signed TLS로 NodePort 방식으로 노출했습니다.

```bash
helm install harbor harbor/harbor \
  -n harbor \
  -f harbor-values.yaml
```

**설계 포인트:**
- ingress-nginx 대신 NodePort 직접 노출 (TLS 처리 때문)
- Ceph RBD PVC로 이미지 레이어 저장 (50Gi)
- 자동 생성 self-signed 인증서 사용

### 7. Gitea (SCM + CI)

사내 Git 서버 겸 CI 실행 환경입니다.

```bash
kubectl apply -f Gitea/namespace.yaml
kubectl apply -f Gitea/pvc.yaml
helm install gitea gitea-charts/gitea \
  -n gitea \
  -f Gitea/helm-values.yaml
kubectl apply -f Gitea/ingress.yaml
```

**설계 포인트:**
- SQLite DB 사용 (소규모 환경, 단순화)
- Valkey(Redis) cluster로 세션/캐시 분리
- 회원가입 비활성화 (폐쇄망 운영)

### 8. ArgoCD (GitOps)

deploy 브랜치를 감시해서 K8s에 자동 반영합니다.

```bash
helm install argocd argo/argo-cd \
  -n argocd \
  -f argocd/helm-values.yaml
kubectl apply -f argocd/ingress.yaml
```

**설계 포인트:**
- HTTP insecure 모드 (내부망)
- `/argocd` sub-path로 서비스
- selfHeal + prune 활성화

### 9. 모니터링 스택

ArgoCD로 관리하는 모니터링 스택입니다.

**구성 요소:**
- Prometheus (메트릭 수집, 7일 보존)
- Grafana (대시보드)
- Loki (로그 수집, 7일 보존)
- Promtail (노드 로그 수집)
- AlertManager (Dooray Webhook 알림)

```bash
# ArgoCD Application으로 관리
kubectl apply -f k8s-monitoring-app.yaml
```

### 10. Gitea Actions Runner

43번 VM에 docker-compose로 Runner 3개를 실행했습니다.

```yaml
# docker-compose.yml 핵심
services:
  runner1:
    image: <harbor>/gitea-runner:latest
    environment:
      GITEA_INSTANCE_URL: http://<VIP>/gitea
      GITEA_RUNNER_LABELS: ubuntu-docker
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /root/.kube/config:/root/.kube/config:ro  # CI에서 kubectl 사용
```

**설계 포인트:**
- Runner가 kubeconfig를 마운트해서 CI에서 K8s 직접 제어 가능
- Harbor 인증서를 `/etc/docker/certs.d`에 등록

---

## GitOps 배포 흐름

```
master 브랜치 push
  → Gitea Actions 실행
  → K8s Secret/ConfigMap 생성 (kubectl)
  → Docker 이미지 빌드
  → Harbor push
  → deploy 브랜치 이미지 태그 업데이트
  → ArgoCD 감지
  → K8s 자동 배포
```

---

## 트러블슈팅 경험

### Harbor self-signed 인증서

Runner에서 Harbor로 push 시 인증서 오류 발생.
→ Harbor CA 인증서를 `/etc/docker/certs.d/`에 등록하여 해결

### ArgoCD selfHeal과 Secret 충돌

CI에서 K8s Secret을 업데이트해도 ArgoCD selfHeal이 git의 값으로 덮어쓰는 문제 발생.
→ ArgoCD Application에서 `secret.yaml` exclude 설정으로 해결

```yaml
source:
  directory:
    exclude: secret.yaml
```

### Gitea Actions Checkout 방식

`actions/checkout`이 동작하지 않음.
→ 기존 서비스들과 동일하게 `git clone + 토큰` 방식으로 변경

---

## 배운 점

- Helm chart의 values 파일만으로 복잡한 서비스를 간단하게 배포할 수 있음
- GitOps 패턴은 배포 이력 추적과 롤백이 용이함
- control-plane이 workload를 겸하는 구성의 장단점
- Ceph CSI를 통한 K8s 스토리지 연동 방식
- ArgoCD selfHeal과 CI의 책임 경계 설정의 중요성
