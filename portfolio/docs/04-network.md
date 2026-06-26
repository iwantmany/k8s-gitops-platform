# 네트워크 구성

## 구성 요소

| 컴포넌트 | 역할 | 버전 |
|---|---|---|
| Calico | Pod 네트워크 (CNI) | v3.29.1 |
| kube-vip | control-plane HA VIP | v0.8.4 |
| MetalLB | 서비스 외부 IP 할당 | v0.14.9 |
| ingress-nginx | HTTP 경로 기반 라우팅 | v1.15.1 |

---

## Calico CNI

Pod 간 통신을 위한 네트워크 플러그인

```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

- Pod CIDR: 192.168.0.0/16
- BGP 기반 라우팅

---

## kube-vip

control-plane 3대의 apiserver에 단일 VIP를 제공합니다.
노드 1대가 죽어도 VIP는 다른 노드로 이동합니다.

```bash
# DaemonSet 방식으로 설치
kubectl apply -f kube-vip-ds.yaml
```

- VIP: 10.77.123.110 (6443 포트로 apiserver 접근)

---

## MetalLB

온프레미스 K8s에서 LoadBalancer 타입 Service에 외부 IP를 할당합니다.
클라우드의 Load Balancer 역할을 대신합니다.

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.9/config/manifests/metallb-native.yaml

# IP Pool 설정
cat <<EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-pool
  namespace: metallb-system
spec:
  addresses:
  - 10.77.123.110/32
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: default
  namespace: metallb-system
EOF
```

- L2 모드 사용
- 단일 IP(10.77.123.110)를 ingress-nginx Service에 할당

---

## ingress-nginx

단일 VIP로 들어오는 요청을 URL 경로 기반으로 각 서비스에 분배합니다.

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  -n ingress-nginx \
  --create-namespace \
  -f ingress-nginx-values.yaml
```

### 경로 라우팅 구조

```
10.77.123.110 (MetalLB VIP)
  → ingress-nginx
    /gitea              → Gitea
    /argocd             → ArgoCD
    /grafana            → Grafana
    /month-report       → Month-report
    /network-monitoring → Network monitoring
    /tips-docs          → TipsDocsIndexer
    /dooray-cal-api     → KR3-API-GATE
    ...
```

### 확인 명령어

```bash
# ingress-nginx 상태
kubectl get svc -n ingress-nginx
kubectl get pods -n ingress-nginx

# 전체 ingress 경로 확인
kubectl get ingress -A

# ingress-nginx 로그
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=100
```

---

## 장애 시나리오

| 증상 | 원인 | 확인 |
|---|---|---|
| 모든 서비스 접속 불가 | MetalLB VIP 문제 | `kubectl get svc -n ingress-nginx` |
| 특정 경로만 안됨 | Ingress 설정 오류 | `kubectl get ingress -A` |
| Harbor 접속 불가 | NodePort 문제 | Harbor는 ingress 거치지 않음 |
