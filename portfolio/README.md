# GJ-IDC Kubernetes GitOps Platform

> NHN 광주IDC 사내 인프라 플랫폼 구축 및 운영 포트폴리오

---

## 소개

사내 IDC(데이터센터)에서 Kubernetes 기반 GitOps 플랫폼을 구축하고 운영한 경험을 정리한 레포지토리입니다.

물리 서버 관리(Proxmox)부터 Kubernetes 클러스터 구성, GitOps 파이프라인 구축, 서비스 배포, 모니터링까지 전 과정을 담았습니다.

---

## 전체 구조

```
물리 서버 (Proxmox 3대)
├── pve01 ── K8s node1 (control-plane + workload)
│         └── K8s node3 (control-plane + workload)
├── pve02 ── K8s node2 (control-plane + workload)
└── pve03 ── Gitea Actions Runner
           └── 테스트/레거시 서버

K8s 클러스터
├── ingress-nginx (MetalLB VIP 단일 진입점)
├── Gitea (SCM + CI)
├── Harbor (Container Registry)
├── ArgoCD (GitOps)
├── Prometheus / Grafana / Loki (Monitoring)
└── 서비스들 (KR3-API-GATE, Neo2, servicedesk 등)

스토리지
└── Ceph (Proxmox 레벨) → K8s CSI → PVC
```

---

## 기술 스택

| 분류 | 기술 |
|---|---|
| **가상화** | Proxmox VE |
| **스토리지** | Ceph RBD, Ceph FS, CSI Driver |
| **컨테이너** | Kubernetes v1.33, containerd |
| **네트워크** | Calico CNI, kube-vip, MetalLB, ingress-nginx |
| **SCM/CI** | Gitea, Gitea Actions |
| **레지스트리** | Harbor |
| **GitOps** | ArgoCD |
| **모니터링** | Prometheus, Grafana, Loki, AlertManager |
| **패키지** | Helm |

---

## 문서 목록

### 인프라 구축
- [전체 인프라 구조](docs/01-infra-overview.md)
- [Proxmox + Ceph 구성](docs/02-proxmox-ceph.md)
- [Kubernetes 클러스터 구성](docs/03-kubernetes.md)
- [네트워크 구성](docs/04-network.md)
- [Harbor 구성](docs/05-harbor.md)
- [Gitea 구성](docs/06-gitea.md)
- [ArgoCD 구성](docs/07-argocd.md)
- [모니터링 스택](docs/08-monitoring.md)
- [GitOps 파이프라인](docs/09-gitops-pipeline.md)
- [서비스 온보딩 절차](docs/10-service-onboarding.md)
- [운영 명령어 모음](docs/11-operations.md)

### 프로젝트
- [Servicedesk Bot 배포](projects/servicedesk-bot.md)
- [레거시 인프라 분석](projects/infra-discovery.md)

### 개념 정리
- [Git / Gitea 개념](concepts/git-gitea.md)
- [Kubernetes 기본 개념](concepts/kubernetes-basics.md)
- [Helm 개념](concepts/helm.md)
- [GitOps 개념](concepts/gitops.md)

---

## 배포 파이프라인 요약

```
git push (master)
  → Gitea Actions (CI)
    → K8s Secret/ConfigMap 생성
    → Docker 이미지 빌드
    → Harbor push
    → deploy 브랜치 이미지 태그 업데이트
  → ArgoCD 감지
  → Kubernetes 자동 배포
```
