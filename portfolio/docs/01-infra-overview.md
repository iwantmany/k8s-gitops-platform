# 전체 인프라 구조

## 물리 계층

| 서버 | IP | 역할 |
|---|---|---|
| pve01 | 10.77.123.41 | Proxmox 호스트 1 |
| pve02 | 10.77.123.42 | Proxmox 호스트 2 |
| pve03 | 10.77.123.45 | Proxmox 호스트 3 |

## VM 계층

| VM | IP | 역할 | 위치 |
|---|---|---|---|
| k8s-01 | 10.77.123.38 | K8s node1, Harbor NodePort | pve01 |
| k8s-02 | 10.77.123.39 | K8s node2 | pve02 |
| k8s-03 | 10.77.123.40 | K8s node3 | pve01 |
| Runner | 10.77.123.43 | Gitea Actions Runner x3 | pve03 |
| 레거시 | 10.77.123.44 | 테스트/레거시 서버 | pve03 |

## K8s 서비스 계층

| Namespace | 서비스 | 접근 경로 |
|---|---|---|
| gitea | Gitea | /gitea |
| harbor | Harbor | NodePort :30003 |
| argocd | ArgoCD | /argocd |
| ingress-nginx | ingress-nginx | MetalLB VIP |
| monitoring | Prometheus, Grafana, Loki | /grafana |
| kr3-api-gate | API Gateway (12개) | /dooray-cal-api 등 |
| neo2 | Neo2 워커 | - |
| network-monitoring | 네트워크 모니터링 | /network-monitoring |
| month-report | 월간보고 웹앱 | /month-report |
| tipsdocsindexer | TIPS 문서 인덱서 | /tips-docs |
| servicedesk | 출입 알림 봇 | - |
| idc-weather-alert-bot | 날씨 알림 봇 | - |

## 네트워크 진입점

```
외부 요청
  → MetalLB VIP 10.77.123.110 (HTTP/HTTPS)
  → ingress-nginx
  → path 기반 라우팅 → 각 서비스

Harbor 접근
  → 10.77.123.38:30003 (HTTPS NodePort)
  → ingress 거치지 않음
```

## 스토리지 계층

```
Proxmox Ceph
  → ceph-pool
  → K8s CSI Driver
    → StorageClass: ceph-rbd (Block, RWO)
    → StorageClass: ceph-fs (FileSystem, RWX)
    → PVC → Pod
```

| StorageClass | 유형 | 용도 |
|---|---|---|
| ceph-rbd | Block, RWO | DB, 단일 Pod 데이터 |
| ceph-fs | FileSystem, RWX | Gitea 저장소 |
