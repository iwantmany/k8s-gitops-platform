# Servicedesk Bot

## 개요

데이터센터 출입 인원을 자동으로 파악하여 Dooray 메신저로 전송하는 봇 서비스입니다.
기존에 수동으로 확인하던 출입 현황을 자동화했습니다.

---

## 기술 스택

| 항목 | 기술 |
|---|---|
| 언어 | Node.js |
| 스케줄러 | node-cron |
| HTTP 클라이언트 | axios |
| 배포 환경 | Kubernetes |
| CI/CD | Gitea Actions → Harbor → ArgoCD |

---

## 기능

- **일일 출입명단**: 평일 오전 9시, 당일 출입 예정 인원을 회사별로 정리하여 전송
- **주간 출입 요약**: 금요일 오전 11시, 해당 주 전체 출입 인원 요약 전송
- **IDC 투어 별도 안내**: 주간 요약 시 IDC 투어 방문자 별도 전송

---

## 아키텍처

```
node-cron 스케줄러
  → 사내 Servicedesk API 호출 (출입 데이터 조회)
  → 데이터 파싱 및 포맷팅
  → Dooray Incoming Webhook 전송
```

**K8s 구성:**
- HTTP 서버 없음 (순수 워커)
- Deployment 1 replica
- Ingress/Service 불필요

---

## 주요 작업 내용

### 1. 환경변수 분리

기존 코드에 하드코딩된 설정값을 환경변수로 분리했습니다.

```javascript
// 변경 전
const CONFIG = {
  API_URL: 'https://api-servicedesk.example.com/...',
  DOORAY_WEBHOOK_URL: 'https://dooray.example.com/...',
};

// 변경 후
const CONFIG = {
  API_URL: process.env.API_URL,
  DOORAY_WEBHOOK_URL: process.env.DOORAY_WEBHOOK_URL,
  VISIT_PLACE: process.env.VISIT_PLACE || 'PBC22',
  CRON_DAILY: process.env.CRON_DAILY || '0 9 * * 1-5',
  CRON_WEEKLY: process.env.CRON_WEEKLY || '0 11 * * 5',
};
```

### 2. Dockerfile 작성

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY index.js .
CMD ["node", "index.js"]
```

### 3. K8s 매니페스트 작성

**Secret (민감 정보):**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: servicedesk-secret
  namespace: servicedesk
type: Opaque
stringData:
  API_URL: "<servicedesk-api-url>"
  DOORAY_WEBHOOK_URL: "<dooray-webhook-url>"
```

**ConfigMap (일반 설정):**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: servicedesk-config
  namespace: servicedesk
data:
  VISIT_PLACE: "PBC22"
  CRON_DAILY: "0 9 * * 1-5"
  CRON_WEEKLY: "0 11 * * 5"
```

**Deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: servicedesk-bot
  namespace: servicedesk
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: servicedesk-bot
          image: <harbor>/gj-idc/servicedesk-bot:<tag>
          envFrom:
            - secretRef:
                name: servicedesk-secret
            - configMapRef:
                name: servicedesk-config
```

### 4. CI workflow 작성

```yaml
name: CI
on:
  push:
    branches: [master]
    paths-ignore: ['manifests/**']

jobs:
  build-and-deploy:
    runs-on: ubuntu-docker
    steps:
      - name: Checkout
        run: |
          TOKEN=$(echo "$CI_GITEA_TOKEN" | tr -d '[:space:]')
          git clone "http://<user>:${TOKEN}@<gitea-url>/${GITHUB_REPOSITORY}.git" .
          git checkout "${GITHUB_SHA}"
        env:
          CI_GITEA_TOKEN: ${{ secrets.CI_GITEA_TOKEN }}

      - name: Apply K8s resources
        run: |
          kubectl create namespace servicedesk --dry-run=client -o yaml | kubectl apply -f -
          kubectl create secret generic servicedesk-secret \
            -n servicedesk \
            --from-literal=API_URL='${{ secrets.API_URL }}' \
            --from-literal=DOORAY_WEBHOOK_URL='${{ secrets.DOORAY_WEBHOOK_URL }}' \
            --dry-run=client -o yaml | kubectl apply -f -

      - name: Build & Push
        run: |
          docker build -t <harbor>/gj-idc/servicedesk-bot:${SHA} .
          docker push <harbor>/gj-idc/servicedesk-bot:${SHA}

      - name: Update manifest & Push to deploy branch
        run: |
          sed -i "s|servicedesk-bot:.*|servicedesk-bot:${SHA}|g" manifests/k8s/deployment.yaml
          git push --force "<gitea-url>" HEAD:refs/heads/deploy
```

---

## 트러블슈팅

### CI Checkout 실패

`actions/checkout` 사용 시 인증 오류 발생.
→ 기존 플랫폼 방식인 `git clone + 토큰` 방식으로 변경

### Gitea Secret 개행문자 문제

토큰 값에 개행문자가 포함되어 URL 파싱 오류 발생.
```bash
# tr -d '[:space:]'로 해결
TOKEN=$(echo "$CI_GITEA_TOKEN" | tr -d '[:space:]')
```

### ArgoCD selfHeal Secret 덮어쓰기

CI에서 적용한 Secret을 ArgoCD가 git의 placeholder 값으로 덮어쓰는 문제.
→ ArgoCD Application에서 secret.yaml exclude 처리

### deploy 브랜치 push 실패

`HEAD:deploy` refspec 오류 발생.
→ `HEAD:refs/heads/deploy`로 변경하여 해결

---

## 배포 결과

```
✅ 일일 스케줄 등록 완료 [0 9 * * 1-5] - 평일 오전 9시
✅ 주간 스케줄 등록 완료 [0 11 * * 5] - 금요일 오전 11시
```

- Pod Running 상태 확인
- 환경변수 정상 주입 확인
- API 호출 성공 (`isSuccessful: true`)
- Dooray 출입명단 메시지 전송 확인

---

## 운영 정보

| 항목 | 내용 |
|---|---|
| 일일 실행 | 평일 오전 9시 |
| 주간 실행 | 금요일 오전 11시 |
| Namespace | servicedesk |
| 이미지 | Harbor 내부 레지스트리 |
