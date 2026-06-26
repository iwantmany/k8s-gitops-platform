# Helm 개념

## Helm이란?

Kubernetes 애플리케이션의 패키지 매니저입니다.
복잡한 K8s yaml 파일들을 직접 만들지 않고 간단하게 설치할 수 있습니다.

```
npm     = Node.js 패키지 매니저
apt     = Ubuntu 패키지 매니저
Helm    = Kubernetes 패키지 매니저
```

---

## 작동 방식

```
Helm Chart (패키지)
  + values.yaml (커스텀 설정)
  → Kubernetes yaml 자동 생성
  → kubectl apply 자동 실행
```

---

## 주요 명령어

```bash
# Helm 저장소 추가
helm repo add <이름> <url>
helm repo update

# 기본 설정값 확인
helm show values <chart>

# 설치
helm install <release명> <chart> \
  -n <namespace> \
  --create-namespace \
  -f values.yaml

# 업그레이드
helm upgrade <release명> <chart> -f values.yaml

# 설치된 목록 확인
helm list -A

# 삭제
helm uninstall <release명> -n <namespace>
```

---

## 이 환경에서 Helm으로 설치한 것들

| 서비스 | Chart |
|---|---|
| Harbor | harbor/harbor |
| Gitea | gitea-charts/gitea |
| ArgoCD | argo/argo-cd |
| ingress-nginx | ingress-nginx/ingress-nginx |
| MetalLB | metallb/metallb |
| Ceph CSI | ceph-csi/ceph-csi-rbd |
| 모니터링 | k8s-monitoring (커스텀) |

**k8s-setting 레포에 있는 파일들이 전부 values.yaml입니다.**
Helm이 이 값들을 받아 실제 K8s 리소스를 생성합니다.
