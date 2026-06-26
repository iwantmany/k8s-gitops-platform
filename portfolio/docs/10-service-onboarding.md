# 서비스 온보딩 절차

## 개요

새 서비스를 플랫폼에 올리는 표준 절차입니다.

---

## 1. Gitea Repository 생성

Gitea UI → gj-idc 조직 → New Repository

---

## 2. 레포지토리 구성

```
<service>/
├── 소스코드
├── Dockerfile
├── package.json / requirements.txt
├── .gitignore
├── manifests/
│   └── k8s/
│       ├── deployment.yaml
│       └── configmap.yaml
└── .gitea/
    └── workflows/
        └── ci.yaml
```

---

## 3. K8s 사전 준비

```bash
# Namespace 생성
kubectl create namespace <service>

# Harbor pull secret 생성
kubectl create secret docker-registry harbor-pull-secret \
  --docker-server=10.77.123.38:30003 \
  --docker-username=admin \
  --docker-password=<password> \
  -n <service>
```

---

## 4. Gitea Actions Secrets 등록

Repository → Settings → Actions → Secrets

```
CI_GITEA_TOKEN    : Gitea 토큰
HARBOR_USERNAME   : Harbor 계정
HARBOR_PASSWORD   : Harbor 비밀번호
<서비스별 Secret> : 환경변수 값들
```

---

## 5. ArgoCD Repository 등록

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
  username: <user>
  password: <token>
  name: <service>
  project: default
EOF
```

---

## 6. ArgoCD Application 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <service>
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://10.77.123.110/gitea/gj-idc/<service>.git
    targetRevision: deploy
    path: manifests/k8s
    directory:
      exclude: secret.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: <service>
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
```

---

## 7. 첫 배포

```bash
git add .
git commit -m "first commit"
git push origin master
```

→ CI 자동 실행 → ArgoCD Sync → Pod 배포 확인

---

## 8. 배포 확인

```bash
# Pod 상태
kubectl get pods -n <service>

# 로그 확인
kubectl logs -n <service> <pod명>

# 환경변수 확인
kubectl exec -n <service> <pod명> -- env
```

---

## HTTP 서비스 추가 설정

HTTP 서비스라면 Service, Ingress도 추가합니다.

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: <service>
  namespace: <service>
spec:
  selector:
    app: <service>
  ports:
    - port: 80
      targetPort: 8080

---
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <service>
  namespace: <service>
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /<service>(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: <service>
                port:
                  number: 80
```
