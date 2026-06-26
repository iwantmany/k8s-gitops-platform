# GitOps 개념

## GitOps란?

Git 저장소를 **인프라와 애플리케이션의 단일 진실 공급원**으로 사용하는 운영 방식입니다.

```
모든 변경사항은 Git에서 시작
Git 상태 = 실제 인프라 상태
```

---

## 기존 방식 vs GitOps

**기존 방식:**
```
개발자 → 서버에 직접 접속 → 명령어 실행 → 배포
문제: 누가 언제 무엇을 바꿨는지 추적 어려움
```

**GitOps:**
```
개발자 → git push → 자동 배포
장점: 모든 변경이 Git 이력으로 추적 가능
```

---

## 이 환경의 GitOps 구현

```
Git (Gitea)           ← 진실의 원천
  ↓
CI (Gitea Actions)    ← 자동화 파이프라인
  ↓
Harbor                ← 이미지 저장소
  ↓
ArgoCD                ← K8s 반영
  ↓
Kubernetes            ← 실제 실행 환경
```

---

## 핵심 원칙

### 1. Git이 항상 맞다

K8s에서 직접 수정하면 ArgoCD가 되돌립니다 (selfHeal).
영구 변경은 반드시 Git에서 해야 합니다.

```bash
# 잘못된 방법
kubectl edit deployment <name>    # ArgoCD가 되돌림

# 올바른 방법
git commit → push → CI → ArgoCD
```

### 2. deploy 브랜치는 CI 전용

`deploy` 브랜치는 CI가 자동으로 force push 합니다.
사람이 직접 수정하면 다음 CI 실행 시 덮어씌워집니다.

### 3. Secret은 예외

민감한 값(비밀번호, 토큰)은 Git에 올리면 안 됩니다.
CI에서 `kubectl create secret`으로 직접 적용합니다.

---

## ArgoCD의 역할

```
deploy 브랜치 변경 감지
  → K8s 현재 상태와 Git 상태 비교
  → 차이가 있으면 자동 sync
  → selfHeal: 수동 변경 감지 시 자동 복구
  → prune: Git에서 삭제된 리소스 K8s에서도 삭제
```

---

## 배운 점

- 인프라 변경 이력이 Git에 모두 남아 감사(audit) 용이
- 롤백이 `git revert` 한 번으로 가능
- 수동 작업 실수를 ArgoCD가 자동으로 복구
- CI/CD 파이프라인이 표준화되어 누구나 동일한 방식으로 배포
