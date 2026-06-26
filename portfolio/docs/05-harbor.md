# Harbor 구성

## Harbor란?

컨테이너 이미지를 저장하고 관리하는 사내 레지스트리입니다.
Docker Hub 대신 사내에서 직접 운영합니다.

---

## 설치

```bash
helm repo add harbor https://helm.goharbor.io
helm install harbor harbor/harbor \
  -n harbor \
  --create-namespace \
  -f Harbor/harbor-values.yaml
```

### 핵심 설정 (harbor-values.yaml)

```yaml
expose:
  type: nodePort          # ingress 대신 NodePort 직접 노출
  tls:
    enabled: true
    certSource: auto      # 자체 서명 인증서 자동 생성
  nodePort:
    ports:
      https:
        nodePort: 30003   # HTTPS 접근 포트

externalURL: https://10.77.123.38:30003

persistence:
  persistentVolumeClaim:
    registry:
      storageClass: ceph-rbd
      size: 50Gi          # 이미지 저장 공간
```

**NodePort 방식을 선택한 이유:**
- self-signed TLS 인증서를 ingress-nginx가 처리하기 복잡함
- Harbor 자체 nginx가 TLS 종료 처리

---

## 인증서 등록

Harbor self-signed 인증서를 Docker가 신뢰하도록 각 서버에 등록

```bash
# Harbor CA 인증서 추출
kubectl get secret harbor-nginx -n harbor \
  -o jsonpath='{.data.ca\.crt}' | base64 -d > harbor-ca.crt

# Runner 서버(43번)에 등록
mkdir -p /etc/docker/certs.d/10.77.123.38:30003
cp harbor-ca.crt /etc/docker/certs.d/10.77.123.38:30003/ca.crt
```

---

## 이미지 명명 규칙

```
10.77.123.38:30003/gj-idc/{서비스명}:{short-sha}

예시:
10.77.123.38:30003/gj-idc/servicedesk-bot:cdeeef4
10.77.123.38:30003/gj-idc/gitea-runner:latest
```

---

## 확인 명령어

```bash
# Harbor Pod 상태
kubectl get pods -n harbor

# Harbor PVC 확인
kubectl get pvc -n harbor

# Harbor 로그
kubectl logs -n harbor -l app=harbor,component=core --tail=100
kubectl logs -n harbor -l app=harbor,component=registry --tail=100
```
