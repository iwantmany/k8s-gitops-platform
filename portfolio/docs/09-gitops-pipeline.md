# GitOps 파이프라인

## 전체 흐름

```
개발자
  → git push (master 브랜치)
  → Gitea Actions 트리거
  → ubuntu-docker Runner (43번 서버)
    → K8s Secret/ConfigMap 생성 (kubectl apply)
    → Docker 이미지 빌드
    → Harbor push
    → deploy 브랜치 이미지 태그 업데이트
    → deploy 브랜치 force push
  → ArgoCD 감지 (deploy 브랜치 변경)
  → K8s 자동 배포
  → Pod rollout 완료
  → ingress-nginx로 서비스 노출
```

---

## CI workflow 표준 구조

```yaml
name: CI
on:
  push:
    branches: [master]
    paths-ignore: ['manifests/**']  # manifest 변경은 트리거 안 함

jobs:
  build-and-deploy:
    runs-on: ubuntu-docker           # Runner 라벨

    steps:
      # 1. 코드 체크아웃 (토큰 방식)
      - name: Checkout
        run: |
          TOKEN=$(echo "$CI_GITEA_TOKEN" | tr -d '[:space:]')
          git clone "http://<user>:${TOKEN}@<gitea>/${GITHUB_REPOSITORY}.git" .
          git checkout "${GITHUB_SHA}"
        env:
          CI_GITEA_TOKEN: ${{ secrets.CI_GITEA_TOKEN }}

      # 2. K8s 리소스 생성/갱신
      - name: Apply K8s resources
        run: |
          kubectl create namespace <service> --dry-run=client -o yaml | kubectl apply -f -
          kubectl create secret generic <service>-secret \
            -n <service> \
            --from-literal=KEY='${{ secrets.KEY }}' \
            --dry-run=client -o yaml | kubectl apply -f -
          kubectl create secret docker-registry harbor-pull-secret \
            -n <service> \
            --docker-server='<harbor>' \
            --docker-username='${{ secrets.HARBOR_USERNAME }}' \
            --docker-password='${{ secrets.HARBOR_PASSWORD }}' \
            --dry-run=client -o yaml | kubectl apply -f -

      # 3. Harbor 로그인
      - name: Harbor login
        run: |
          echo "${{ secrets.HARBOR_PASSWORD }}" | \
            docker login <harbor> -u "${{ secrets.HARBOR_USERNAME }}" --password-stdin

      # 4. 이미지 빌드 & push
      - name: Build & Push
        run: |
          SHA=$(echo $GITHUB_SHA | cut -c1-7)
          docker build -t <harbor>/gj-idc/<service>:${SHA} .
          docker push <harbor>/gj-idc/<service>:${SHA}

      # 5. manifest 이미지 태그 업데이트
      - name: Update manifest
        run: |
          SHA=$(echo $GITHUB_SHA | cut -c1-7)
          sed -i "s|<service>:.*|<service>:${SHA}|g" manifests/k8s/deployment.yaml

      # 6. deploy 브랜치 push
      - name: Push to deploy branch
        run: |
          TOKEN=$(echo "$CI_GITEA_TOKEN" | tr -d '[:space:]')
          git config user.name "gitea-actions"
          git config user.email "gitea-actions@local"
          git add manifests/k8s/deployment.yaml
          git commit -m "ci: deploy ${SHA} [skip ci]"
          git push --force \
            "http://<user>:${TOKEN}@<gitea>/${GITHUB_REPOSITORY}.git" \
            HEAD:refs/heads/deploy
        env:
          CI_GITEA_TOKEN: ${{ secrets.CI_GITEA_TOKEN }}
```

---

## Gitea Actions Secrets 관리

각 서비스 repository → Settings → Actions → Secrets

| Secret | 용도 |
|---|---|
| `CI_GITEA_TOKEN` | Gitea checkout/push 인증 |
| `HARBOR_USERNAME` | Harbor 로그인 |
| `HARBOR_PASSWORD` | Harbor 로그인 |
| 서비스별 Secret | 환경변수 값 |

---

## 표준 레포지토리 구조

```
<service>/
├── index.js (또는 main.py 등)  ← 서비스 코드
├── Dockerfile                  ← 이미지 빌드
├── package.json                ← 의존성
├── .gitignore
├── manifests/
│   └── k8s/
│       ├── deployment.yaml     ← K8s 배포 설정
│       └── configmap.yaml      ← 일반 설정
└── .gitea/
    └── workflows/
        └── ci.yaml             ← CI 파이프라인
```

**책임 분리:**
- 개발자: 소스코드, Dockerfile
- 플랫폼 운영자: manifests/, .gitea/workflows/

---

## 트러블슈팅 경험

### actions/checkout 미동작

기존 플랫폼은 `actions/checkout` 대신 `git clone + 토큰` 방식 사용.
→ 동일한 방식으로 변경하여 해결

### 토큰 개행문자 문제

Gitea Secret 저장 시 개행문자 포함되어 URL 파싱 오류 발생.
```bash
TOKEN=$(echo "$CI_GITEA_TOKEN" | tr -d '[:space:]')
```

### deploy 브랜치 refspec 오류

```bash
# 오류
git push origin HEAD:deploy

# 해결
git push origin HEAD:refs/heads/deploy
```

### ArgoCD selfHeal Secret 덮어쓰기

CI가 적용한 Secret을 ArgoCD가 git placeholder로 덮어쓰는 문제.
```yaml
# ArgoCD Application에 exclude 추가
source:
  directory:
    exclude: secret.yaml
```
