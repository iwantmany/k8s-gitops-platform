# 운영 명령어 모음

## K8s 기본 확인

```bash
# 전체 Pod 상태
kubectl get pods -A

# 비정상 Pod만
kubectl get pods -A | grep -v -E "Running|Completed"

# 노드 상태
kubectl get nodes -o wide

# 리소스 사용량
kubectl top nodes
kubectl top pods -A

# 전체 이벤트 (장애 원인 파악)
kubectl get events -A --sort-by='.lastTimestamp' | tail -30

# PVC 상태
kubectl get pvc -A

# Ingress 경로 확인
kubectl get ingress -A

# ArgoCD Application 상태
kubectl get applications -n argocd
```

---

## 특정 서비스 점검

```bash
# 서비스 전체 리소스
kubectl get all -n <namespace>

# Pod 상세 (이벤트, 재시작 원인)
kubectl describe pod <pod명> -n <namespace>

# 현재 로그
kubectl logs <pod명> -n <namespace> --tail=200

# 이전 컨테이너 로그 (재시작된 경우)
kubectl logs <pod명> -n <namespace> -p --tail=200

# 실시간 로그
kubectl logs <pod명> -n <namespace> -f

# Pod 환경변수 확인
kubectl exec -n <namespace> <pod명> -- env

# Pod 안으로 접속
kubectl exec -it -n <namespace> <pod명> -- sh
```

---

## Secret 확인

```bash
# Secret 목록
kubectl get secret -n <namespace>

# Secret 값 확인 (base64 디코딩)
kubectl get secret <secret명> -n <namespace> \
  -o jsonpath='{.data.<key>}' | base64 -d
```

---

## 장애 상황별 확인 순서

### 배포가 안 될 때
```bash
# 1. Pod 상태
kubectl get pods -A | grep -v Running
# 2. Pod 이벤트
kubectl describe pod <pod> -n <ns>
# 3. 이전 로그
kubectl logs <pod> -n <ns> -p
# 4. Namespace 이벤트
kubectl get events -n <ns>
```

### CI가 실패할 때
```bash
# 1. Gitea Actions 탭에서 실패 step 확인
# 2. Runner 로그
cd ~/Gitea-runner && docker compose logs --tail=50
# 3. Runner 컨테이너 상태
docker compose ps
```

### 서비스 접속이 안 될 때
```bash
# 1. ingress-nginx 상태
kubectl get pods -n ingress-nginx
# 2. MetalLB VIP 할당 확인
kubectl get svc -n ingress-nginx
# 3. Ingress 경로 확인
kubectl get ingress -A
# 4. ingress-nginx 로그
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
```

### PVC/스토리지 문제
```bash
# 1. PVC 상태
kubectl get pvc -A
# 2. Ceph 상태 (Proxmox에서)
ceph status
ceph health detail
# 3. PVC 이벤트
kubectl describe pvc <pvc명> -n <ns>
```

---

## Proxmox 명령어

```bash
# VM 목록
qm list

# LXC 컨테이너 목록
pct list

# VM 설정 확인
qm config <vmid>

# VM 시작/중지
qm start <vmid>
qm stop <vmid>

# VM 스냅샷
qm snapshot <vmid> <snapshot명>
qm rollback <vmid> <snapshot명>

# Ceph 상태
ceph status
ceph health detail
ceph df
ceph osd tree
```

---

## Runner 서버 (43번) 명령어

```bash
# Runner 상태
cd ~/Gitea-runner
docker compose ps
docker compose logs --tail=50

# Runner 재시작
docker compose down
docker compose up -d

# Docker 용량 정리
docker system prune -f
docker system df
```

---

## 시스템 기본 명령어

```bash
# 메모리/CPU
free -h
htop

# 디스크 용량
df -h

# 열린 포트 확인
ss -tlnp

# 방화벽 상태
sudo ufw status verbose

# 시스템 로그
journalctl -xe --since "1 hour ago"

# 커널 로그 (하드웨어 이상)
dmesg | grep -i error
```

---

## Pod 이름 자동 조회

```bash
# 첫 번째 Pod 자동 조회해서 로그 보기
kubectl logs -n <namespace> \
  $(kubectl get pod -n <namespace> -o jsonpath='{.items[0].metadata.name}')

# Pod 안으로 자동 접속
kubectl exec -it -n <namespace> \
  $(kubectl get pod -n <namespace> -o jsonpath='{.items[0].metadata.name}') -- sh
```
