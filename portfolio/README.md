# GJ-IDC Kubernetes GitOps Platform

> NHN 광주IDC 사내 인프라 플랫폼 구축 및 운영 포트폴리오

---

## 소개

사내 IDC(데이터센터)에서 Kubernetes 기반 GitOps 플랫폼을 구축하고 운영한 경험을 정리한 레포지토리입니다.

물리 서버 관리부터 Kubernetes 클러스터 구성, GitOps 파이프라인 구축, 서비스 배포까지 전 과정을 담았습니다.

---

## 인프라 구성

```
물리 서버 (Proxmox 3대)
├── pve01 ── K8s node1 (control-plane)
│         └── K8s node3 (control-plane)
├── pve02 ── K8s node2 (control-plane)
└── pve03 ── Gitea Actions Runner
           └── 테스트/레거시 서버

K8s 클러스터
├── ingress-nginx (MetalLB VIP)
├── Gitea (SCM + CI)
├── Harbor (Container Registry)
├── ArgoCD (GitOps)
└── Prometheus / Grafana / Loki (Monitoring)
```

---

## 기술 스택

| 분류 | 기술 |
|---|---|
| **인프라** | Proxmox VE, Ceph, Ubuntu 24.04 |
| **컨테이너** | Kubernetes v1.33, containerd |
| **네트워크** | Calico CNI, kube-vip, MetalLB, ingress-nginx |
| **스토리지** | Ceph RBD, Ceph FS, CSI Driver |
| **CI/CD** | Gitea, Gitea Actions, Harbor, ArgoCD |
| **모니터링** | Prometheus, Grafana, Loki, AlertManager |
| **패키지** | Helm |

---

## 프로젝트 목록

| 프로젝트 | 설명 | 링크 |
|---|---|---|
| 플랫폼 구축 | K8s GitOps 플랫폼 전체 구축 과정 | [바로가기](docs/platform-build.md) |
| Servicedesk Bot | 데이터센터 출입 인원 자동 알림 봇 | [바로가기](projects/servicedesk-bot.md) |
| 인프라 구조 파악 | 레거시 환경 분석 및 문서화 | [바로가기](docs/infra-discovery.md) |

---

## 배포 파이프라인

```
코드 작성 (로컬)
  → git push (Gitea)
  → Gitea Actions (CI)
    → Docker 이미지 빌드
    → Harbor 이미지 push
    → deploy 브랜치 업데이트
  → ArgoCD 감지
  → Kubernetes 자동 배포
```
