# Proxmox + Ceph 구성

## Proxmox란?

Proxmox VE는 오픈소스 가상화 플랫폼으로, KVM 기반 VM과 LXC 컨테이너를 관리합니다.
물리 서버 위에 설치하여 여러 VM을 생성하고 관리할 수 있습니다.

---

## Proxmox 클러스터 구성

물리 서버 3대를 하나의 클러스터로 묶어 중앙에서 관리합니다.

```bash
# 첫 번째 노드(pve01)에서 클러스터 생성
pvecm create gj-cluster

# 나머지 노드에서 합류
pvecm add 10.77.123.41

# 클러스터 상태 확인
pvecm status
pvecm nodes
```

---

## VM 생성

Cloud-init 기반 Ubuntu 템플릿을 만들고 복제하여 VM을 생성했습니다.

```bash
# Ubuntu cloud image 다운로드
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img

# 템플릿 VM 생성 (VMID 100)
qm create 100 --name ubuntu --memory 4096 --cores 2 --net0 virtio,bridge=vmbr0
qm importdisk 100 noble-server-cloudimg-amd64.img ceph-pool
qm set 100 --scsihw virtio-scsi-pci --scsi0 ceph-pool:vm-100-disk-0
qm set 100 --ide2 ceph-pool:cloudinit
qm set 100 --boot c --bootdisk scsi0
qm template 100

# K8s 노드 VM 복제 (예: k8s-01)
qm clone 100 107 --name k8s-01 --full
qm set 107 --cores 8 --memory 16384
qm set 107 --ipconfig0 ip=10.77.123.38/24,gw=10.77.123.1
qm set 107 --ciuser root --cipassword <password>
qm resize 107 scsi0 30G
qm start 107
```

### 주요 VM 관리 명령어

```bash
# VM 목록 확인
qm list

# VM 상태 확인
qm status <vmid>

# VM 설정 확인 (IP 등)
qm config <vmid>

# VM 시작/중지
qm start <vmid>
qm stop <vmid>

# VM 스냅샷 (작업 전 백업)
qm snapshot <vmid> <snapshot명>
qm rollback <vmid> <snapshot명>

# LXC 컨테이너 목록
pct list
```

---

## Ceph 스토리지

Ceph는 분산 스토리지 시스템입니다.
Proxmox 내장 Ceph를 활용하여 K8s PVC 스토리지로 사용했습니다.

### Ceph 구성

```bash
# 각 노드에서 Ceph 설치
pveceph install

# 초기화 (첫 번째 노드)
pveceph init --network 10.77.123.0/24

# Monitor 생성 (각 노드)
pveceph createmon

# OSD 생성 (스토리지 디스크 등록)
pveceph createosd /dev/sdb

# 스토리지 풀 생성
pveceph createpool ceph-pool --size 3
```

### Ceph 상태 확인

```bash
# 전체 상태 (가장 중요)
ceph status

# 상세 오류 확인
ceph health detail

# OSD 트리 (디스크 구성)
ceph osd tree

# 용량 확인
ceph df
```

### Ceph가 K8s와 연결되는 방식

```
Proxmox Ceph
  → CSI Driver (K8s에 설치)
  → StorageClass (ceph-rbd, ceph-fs)
  → PVC (Pod에서 요청)
  → PV (자동 생성)
  → Pod에 마운트
```

---

## 장애 포인트

| 증상 | 원인 | 확인 방법 |
|---|---|---|
| PVC Pending | Ceph 이상 | `ceph status` |
| Pod I/O 오류 | Ceph OSD 문제 | `ceph health detail` |
| 용량 부족 | PVC 가득 참 | `ceph df` |
