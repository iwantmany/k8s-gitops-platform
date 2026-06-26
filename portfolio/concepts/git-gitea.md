# Git / Gitea 개념

## Git이란?

코드의 변경 이력을 저장하고 관리하는 도구입니다.

```bash
# 기본 흐름
git add .                    # 변경된 파일 스테이징
git commit -m "변경 내용"    # 변경 이력 저장
git push origin master       # 원격 저장소에 업로드
```

**왜 쓰나?**
- 누가 언제 무엇을 바꿨는지 추적 가능
- 문제 생기면 이전 시점으로 롤백 가능
- 여러 명이 동시에 작업 가능 (브랜치)

---

## Gitea란?

GitHub와 동일한 기능을 사내에 직접 설치하여 운영하는 Git 서버입니다.

| | GitHub | Gitea |
|---|---|---|
| 위치 | 인터넷 | 사내 서버 |
| 비용 | 유료/무료 | 무료 오픈소스 |
| 보안 | 외부 | 폐쇄망 운영 가능 |

---

## 브랜치란?

코드의 평행 세계입니다. 원본을 건드리지 않고 작업할 수 있습니다.

```bash
# 브랜치 목록
git branch

# 새 브랜치 생성
git checkout -b feature/new-function

# 브랜치 전환
git checkout master

# 브랜치 이름 변경
git branch -m master main
```

**이 플랫폼의 브랜치 전략:**

```
master      ← 개발자가 push하는 브랜치 (소스코드)
deploy      ← CI가 자동으로 관리 (배포용 manifest)
alpha-deploy ← CI가 자동으로 관리 (alpha 환경)
```

---

## 이 환경에서 Git의 역할

단순한 코드 저장소가 아니라 **배포의 시작점**입니다.

```
git push (master)
  → Gitea Actions 자동 실행
  → 이미지 빌드
  → Harbor push
  → K8s 배포
```

`git push` 하나로 배포까지 자동화됩니다.

---

## 주요 명령어

```bash
# 저장소 초기화
git init

# 원격 저장소 연결
git remote add origin <url>

# 현재 상태 확인
git status

# 변경 이력 확인
git log --oneline

# 원격 저장소에서 가져오기
git pull origin master

# 빈 커밋 (CI 트리거용)
git commit --allow-empty -m "trigger ci"

# 강제 push (주의해서 사용)
git push --force origin master
```
