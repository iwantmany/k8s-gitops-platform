# 모니터링 스택

## 구성 요소

| 컴포넌트 | 역할 | 버전 |
|---|---|---|
| Prometheus | 메트릭 수집 및 저장 | v3.12.0 |
| Grafana | 대시보드 및 조회 UI | 12.0.2 |
| Loki | 로그 저장 | 2.9.3 |
| Promtail | 각 노드 로그 수집 | 3.0.0 |
| AlertManager | 알림 라우팅 (Dooray Webhook) | v0.33.0 |
| kube-state-metrics | K8s 리소스 상태 메트릭 | v2.19.1 |
| node-exporter | 노드 CPU/메모리/디스크 메트릭 | v1.11.1 |

---

## 데이터 흐름

```
node-exporter → Prometheus → Grafana (메트릭)
kube-state-metrics → Prometheus → Grafana (K8s 상태)
Promtail → Loki → Grafana (로그)
Prometheus alert rules → AlertManager → Dooray Webhook (알림)
```

---

## 설치 (ArgoCD로 관리)

모니터링 스택은 ArgoCD가 k8s-setting 레포의 master 브랜치를 직접 추적합니다.

```bash
# ArgoCD Application 생성
cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: k8s-monitoring
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://10.77.123.110/gitea/gj-idc/k8s-setting.git
    targetRevision: master
    path: k8s-monitoring
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
```

---

## 핵심 설정

### Loki (로그 저장)

```yaml
loki:
  deploymentMode: SingleBinary   # 단일 프로세스 (소규모)
  loki:
    storage:
      type: filesystem           # 단순 파일 저장
    limits_config:
      retention_period: 168h     # 7일 보존
  singleBinary:
    persistence:
      storageClass: ceph-rbd
      size: 20Gi
```

### AlertManager (Dooray 알림)

```yaml
alertmanager:
  config:
    receivers:
      - name: webhook
        webhook_configs:
          - url: "<dooray-webhook-url>"
            send_resolved: true
    route:
      receiver: webhook
      repeat_interval: 12h
```

### Prometheus

```yaml
prometheus:
  prometheusSpec:
    retention: 7d              # 7일 보존
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: ceph-rbd
          resources:
            requests:
              storage: 20Gi
```

---

## 확인 명령어

```bash
# 모니터링 Pod 상태
kubectl get pods -n monitoring

# Prometheus Pod
kubectl get pods -n monitoring -l app.kubernetes.io/name=prometheus

# Loki Pod
kubectl get pods -n monitoring -l app.kubernetes.io/name=loki

# Promtail (각 노드에 1개씩)
kubectl get pods -n monitoring | grep promtail

# PVC 용량 확인
kubectl get pvc -n monitoring
```

---

## Grafana 대시보드

| 대시보드 | 내용 |
|---|---|
| k8s-logs | K8s Pod 로그 (Loki) |
| k8s-prometheus | K8s 메트릭 (Prometheus) |
| proxmox-flux | Proxmox 호스트 메트릭 |
