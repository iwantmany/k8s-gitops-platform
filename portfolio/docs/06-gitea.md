# Gitea 구성

## Gitea란?

사내에 직접 설치하여 운영하는 Git 서버입니다.
GitHub와 동일한 기능을 폐쇄망에서 사용할 수 있습니다.

---

## 설치

```bash
# PVC 먼저 생성
kubectl apply -f Gitea/namespace.yaml
kubectl apply -f Gitea/pvc.yaml

# Helm 설치
helm repo add gitea-charts https://dl.gitea.com/charts/
helm install gitea gitea-charts/gitea \
  -n gitea \
  -f Gitea/helm-values.yaml

# Ingress 적용
kubectl apply -f Gitea/ingress.yaml
```

### 핵심 설정 (helm-values.yaml)

```yaml
gitea:
  config:
    server:
      ROOT_URL: http://10.77.123.110/gitea
    database:
      DB_TYPE: sqlite3        # 소규모 환경, 단순화
    service:
      DISABLE_REGISTRATION: true  # 회원가입 비활성화 (폐쇄망)
      REQUIRE_SIGNIN_VIEW: true   # 로그인 필수

persistence:
  existingClaim: gitea-pvc
  storageClass: ceph-rbd    # Ceph 스토리지 사용

valkey-cluster:
  enabled: true              # Redis 호환 캐시/세션
  persistence:
    storageClass: ceph-rbd
```

---

## 브랜치 전략

| 브랜치 | 역할 | 관리 주체 |
|---|---|---|
| `master` | 소스코드, Dockerfile, workflow | 개발자 |
| `deploy` | 운영 배포 manifest (이미지 태그) | CI 자동 관리 |
| `alpha-deploy` | alpha 배포 manifest | CI 자동 관리 |

**규칙:**
- 개발자는 `master`에만 push
- `deploy`, `alpha-deploy`는 CI가 force push (사람이 직접 수정 금지)

---

## Actions Runner

Gitea Actions를 실행하는 Runner를 43번 서버에 docker-compose로 구성

```yaml
# docker-compose.yml
services:
  runner1:
    image: 10.77.123.38:30003/gj-idc/gitea-runner:latest
    environment:
      GITEA_INSTANCE_URL: http://10.77.123.110/gitea
      GITEA_RUNNER_REGISTRATION_TOKEN: ${RUNNER_TOKEN}
      GITEA_RUNNER_LABELS: ubuntu-docker
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /home/testuser/.kube/config:/root/.kube/config:ro
```

**포인트:**
- Runner가 kubeconfig를 마운트 → CI에서 kubectl 직접 사용 가능
- Harbor 인증서 마운트 → CI에서 Harbor push 가능
- Runner 3개 동시 운영

```bash
# Runner 상태 확인
cd ~/Gitea-runner
docker compose ps

# Runner 재시작
docker compose down && docker compose up -d
```

---

## 확인 명령어

```bash
# Gitea Pod 상태
kubectl get pods -n gitea

# Gitea 로그
kubectl logs -n gitea -l app.kubernetes.io/name=gitea --tail=100

# Gitea PVC
kubectl get pvc -n gitea
```
