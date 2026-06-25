# 레거시 인프라 분석 및 문서화

## 개요

인수인계 없이 운영 중인 플랫폼을 파악하고 문서화했습니다.
서버 접속 정보만 받은 상태에서 실제 구조를 역으로 분석했습니다.

---

## 분석 과정

### 1. 서버 역할 파악

접속 가능한 서버 목록(8대)에서 각 서버의 역할을 파악했습니다.

```bash
# Proxmox 여부 확인
pveversion

# OS 확인
cat /etc/os-release

# 실행 중인 컨테이너 확인
docker ps

# K8s 노드 여부 확인
kubectl get nodes
```

**파악 결과:**

| IP | 역할 |
|---|---|
| .41, .42, .45 | Proxmox 호스트 (물리 서버) |
| .38, .39, .40 | K8s 노드 (control-plane + workload) |
| .43 | Gitea Actions Runner |
| .44 | 레거시/테스트 서버 |

### 2. Proxmox VM 구조 파악

```bash
# 각 Proxmox 호스트에서
qm list    # VM 목록
pct list   # LXC 컨테이너 목록

# VM 상세 설정 (IP 확인)
qm config <vmid>
```

**파악 결과:**
- K8s VM 3대가 Proxmox 3대에 분산 배치 (HA 고려)
- Cloud-init 기반 Ubuntu VM
- Ceph pool 스토리지 사용

### 3. K8s 클러스터 현황 파악

```bash
kubectl get pods -A           # 전체 Pod 현황
kubectl get nodes -o wide     # 노드 상태
kubectl get pvc -A            # 스토리지 현황
kubectl get ingress -A        # 서비스 노출 현황
kubectl get applications -n argocd  # 배포 앱 목록
```

### 4. GitOps 파이프라인 파악

k8s-setting 레포지토리 분석을 통해 실제 구축 방식을 역으로 파악했습니다.

- Helm values 파일로 각 컴포넌트 설정 확인
- ArgoCD Application 구성 파악
- CI workflow 분석

---

## 발견한 이슈

### 문서-실제 환경 불일치

문서에는 Gitea가 K8s 내부에서 운영된다고 명시되어 있었으나, 실제로는 44번 VM에 docker-compose로 별도 운영 중인 레거시 Gitea도 존재했습니다.

→ 실제 CI Runner가 어느 Gitea를 바라보는지 직접 확인하여 파악

```bash
# Runner docker-compose.yml 확인
cat ~/Gitea-runner/docker-compose.yml
# GITEA_INSTANCE_URL: http://<VIP>/gitea
# → K8s 내부 Gitea가 실제 운영
```

### 레거시 서버 현황

44번 테스트 서버에 K8s로 이전된 서비스들이 그대로 남아 동작 중인 것을 확인했습니다.

- KR3-API-GATE (K8s에도 있고 여기도 있음)
- WeatherAlertBot (동일)
- Gitea 레거시

→ 테스트 서버로 분류, 정리 계획 필요

---

## 최종 인프라 구조도

```
물리 계층 (Proxmox)
├── pve01 (.41)
│   ├── k8s-01 VM (.38) ← K8s node1, Harbor NodePort
│   └── k8s-03 VM (.40) ← K8s node3
├── pve02 (.42)
│   └── k8s-02 VM (.39) ← K8s node2
└── pve03 (.45)
    ├── Runner VM (.43) ← Gitea Actions Runner x3
    └── 기타 개인 VM들

K8s 클러스터 (.38, .39, .40)
├── ingress-nginx ← MetalLB VIP
├── gitea ← /gitea
├── harbor ← NodePort :30003
├── argocd ← /argocd
├── monitoring ← Prometheus, Grafana, Loki
└── 서비스들 ← kr3-api-gate, neo2, network-monitoring 등

Ceph (Proxmox 레벨)
└── ceph-pool → K8s StorageClass (ceph-rbd, ceph-fs)
```

---

## 작성한 문서

플랫폼 파악 후 다음 문서들을 작성했습니다.

- 인프라 전체 구조 문서
- 플랫폼 구축 가이드 (구축자 시점)
- 서비스 온보딩 절차
- 장애 대응 가이드
- 운영 명령어 모음
