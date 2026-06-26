# ArgoCD 구성

## ArgoCD란?

Git 저장소의 상태를 Kubernetes 클러스터에 자동으로 반영하는 GitOps 도구입니다.
deploy 브랜치가 변경되면 자동으로 K8s에 배포합니다.

---

## 설치

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd \
  -n argocd \
  --create-namespace \
  -f argocd/helm-values.yaml

kubectl apply -f argocd/ingress.yaml
```

### 핵심 설정

```yaml
configs:
  params:
    server.insecure: true   # HTTP 모드 (내부망)

server:
  extraArgs:
    - --rootpath=/argocd    # /argocd 경로로 서비스
```

---

## Application 생성

새 서비스를 ArgoCD로 관리하려면 Application을 생성합니다.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: servicedesk
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://10.77.123.110/gitea/gj-idc/servicedesk.git
    targetRevision: deploy        # deploy 브랜치 감시
    path: manifests/k8s           # manifest 경로
    directory:
      exclude: secret.yaml        # Secret은 CI가 관리
  destination:
    server: https://kubernetes.default.svc
    namespace: servicedesk
  syncPolicy:
    automated:
      prune: true       # Git에서 삭제된 리소스 제거
      selfHeal: true    # 수동 변경 시 자동 복구
EOF
```

---

## Gitea Repository 등록

ArgoCD가 private Gitea repo에 접근하려면 인증 정보 등록 필요

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: <service>-repo
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: http://10.77.123.110/gitea/gj-idc/<service>.git
  username: <gitea-user>
  password: <token>
  name: <service>
  project: default
EOF
```

---

## 운영 Application 목록

| Application | 소스 | Sync |
|---|---|---|
| k8s-monitoring | k8s-setting/master | Auto, selfHeal |
| kr3-api-gate | KR3-API-GATE/deploy | Auto |
| neo2 | Neo2/deploy | Auto |
| network-monitoring | Network_monitoring/deploy | Auto |
| month-report | Month-report/deploy | Auto |
| tipsdocsindexer | TipsDocsIndexer/deploy | Auto |
| servicedesk | servicedesk/deploy | Auto, selfHeal |

---

## 확인 명령어

```bash
# Application 상태 확인
kubectl get applications -n argocd

# 특정 앱 상세
kubectl describe application <app명> -n argocd

# ArgoCD Pod 상태
kubectl get pods -n argocd
```

---

## selfHeal 주의사항

`selfHeal: true` 설정 시 kubectl로 직접 수정한 내용이 자동으로 되돌아갑니다.
영구 변경은 반드시 Git에서 해야 합니다.

```
# 잘못된 방법 (selfHeal로 되돌아감)
kubectl edit deployment <name> -n <namespace>

# 올바른 방법
git commit → git push → CI → deploy 브랜치 → ArgoCD 반영
```
