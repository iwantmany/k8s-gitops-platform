# Kubernetes 기본 개념

## Kubernetes란?

컨테이너(Docker)를 여러 서버에 자동으로 배포하고 관리하는 시스템입니다.

```
Docker    = 컨테이너 하나를 실행
Kubernetes = 컨테이너 수백 개를 여러 서버에서 자동 관리
```

---

## 핵심 개념

### Pod
가장 작은 배포 단위. 보통 컨테이너 1개입니다.

```bash
kubectl get pods -n <namespace>
kubectl describe pod <pod명> -n <namespace>
kubectl logs <pod명> -n <namespace>
```

### Deployment
Pod를 관리하는 상위 개념. replica 수, 이미지 버전 등을 정의합니다.

```bash
kubectl get deployment -n <namespace>
kubectl rollout restart deployment/<name> -n <namespace>
```

### Service
Pod에 접근하기 위한 네트워크 엔드포인트입니다.

```bash
kubectl get svc -n <namespace>
```

### Ingress
외부에서 들어오는 HTTP 요청을 Service로 라우팅합니다.

```bash
kubectl get ingress -A
```

### Namespace
서비스를 논리적으로 분리하는 공간입니다.

```bash
kubectl get namespace
kubectl create namespace <name>
```

### PVC (PersistentVolumeClaim)
Pod가 사용하는 저장 공간 요청입니다.

```bash
kubectl get pvc -A
kubectl describe pvc <name> -n <namespace>
```

### Secret
민감한 정보(비밀번호, 토큰 등)를 안전하게 저장합니다.

```bash
kubectl get secret -n <namespace>
kubectl create secret generic <name> \
  --from-literal=KEY=VALUE \
  -n <namespace>
```

### ConfigMap
일반 설정값을 저장합니다.

```bash
kubectl get configmap -n <namespace>
```

---

## 이 환경의 특징

**control-plane이 workload를 겸함**

일반적인 K8s:
```
마스터 노드 (클러스터 관리만)
워커 노드 (앱 실행만)
```

이 환경:
```
node1, node2, node3 (클러스터 관리 + 앱 실행 동시)
```

서버 수를 줄이기 위한 선택으로, 노드 1대가 죽어도 나머지 2대로 운영됩니다.

---

## 자주 쓰는 패턴

```bash
# 특정 namespace의 모든 리소스
kubectl get all -n <namespace>

# Pod 이름 자동으로 가져오기
kubectl get pod -n <namespace> -o jsonpath='{.items[0].metadata.name}'

# Pod 재시작
kubectl rollout restart deployment/<name> -n <namespace>

# Secret 값 확인
kubectl get secret <name> -n <namespace> \
  -o jsonpath='{.data.<key>}' | base64 -d
```
