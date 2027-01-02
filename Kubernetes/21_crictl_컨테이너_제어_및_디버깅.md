# Kubernetes 21. crictl을 활용한 컨테이너 제어 및 장애 디버깅

## [TIL] 오늘 한 일을 한 문장으로 요약하기

`kubectl`이 동작하지 않는 장애 상황에 대비해 노드에 직접 접속한 뒤 **CRI(Container Runtime Interface)** 디버깅 도구인 `crictl`로 컨테이너·파드 상태를 조회하고, `kube-apiserver` 장애 분석 및 `etcd` 컨테이너에서 `etcdctl` 바이너리를 추출해 상태를 점검하는 실습을 정리했다.

```plain text
노드 SSH 접속 → crictl 설정(/etc/crictl.yaml) → 컨테이너/파드 조회(ps / pods / inspect) → 장애 분석(/proc/$PID) · etcdctl 추출 → etcd 상태 점검(endpoint health / status)
```

---

## 1. crictl 개념과 설치 · 설정

**`crictl`**은 노드 내부에서 `containerd`, `CRI-O` 같은 CRI 호환 컨테이너 런타임을 직접 조회·디버깅하는 CLI 도구다.

| 도구 | 실행 위치 및 대상 | 주요 용도 |
| --- | --- | --- |
| `kubectl` | `kube-apiserver` 경유 | 클러스터 전체 리소스(Pod, Deployment, Service 등) 관리 |
| `docker` | Docker 엔진 직접 제어 | 로컬 컨테이너 빌드·실행·관리 |
| `crictl` | 노드 내부 CRI 런타임 직접 제어 | 노드 단위 컨테이너·파드·이미지 조회 및 장애 디버깅 |

### 1-1. 설치 확인 및 설치

```bash
which crictl
crictl --version

VERSION="v1.31.1"
ARCH=$(uname -m)
case ${ARCH} in
    x86_64) ARCH="amd64" ;;
    aarch64) ARCH="arm64" ;;
    *) echo "Unsupported architecture: ${ARCH}"; exit 1 ;;
esac

wget https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-$VERSION-linux-${ARCH}.tar.gz
sudo tar zxvf crictl-$VERSION-linux-${ARCH}.tar.gz -C /usr/local/bin
rm -f crictl-$VERSION-linux-${ARCH}.tar.gz
```

### 1-2. containerd endpoint 설정

```bash
cat <<EOF | sudo tee /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 2
debug: false
pull-image-on-create: false
EOF

# 권한 오류 시에만 소켓 권한 확인/조정
ls -l /run/containerd/containerd.sock
sudo chmod 666 /run/containerd/containerd.sock
```

---

## 2. crictl 주요 명령어

기본 문법은 `crictl [command] [options] [arguments]`다.

- 컨테이너 관리: `ps`, `inspect`, `exec`, `logs`, `cp`
- 이미지 관리: `images`, `pull`, `rmi`
- 파드(샌드박스) 관리: `pods`, `inspectp`, `runp`, `stopp`
- 시스템 정보: `info`, `version`

### 2-1. 컨테이너 조회 및 상세 분석

```bash
# 실행 중 / 전체(종료 포함) 컨테이너 목록
crictl ps
crictl ps -a

# 필터링 옵션
crictl ps --latest
crictl ps --quiet
crictl ps --label key=value
crictl ps --name nginx
crictl ps --state running
crictl ps --state exited

# 상세 정보 조회 및 jq 추출
CONTAINER_ID=$(crictl ps -a | grep your-container-name | awk '{print $1}')
crictl inspect $CONTAINER_ID
crictl inspect --output json $CONTAINER_ID
crictl inspect --output yaml $CONTAINER_ID
crictl inspect $CONTAINER_ID | jq '.info.config.labels'
crictl inspect $CONTAINER_ID | jq '.info.runtimeSpec.mounts'
crictl inspect $(crictl ps -q)
```

### 2-2. 파드 조회 및 상세 분석

```bash
crictl pods
crictl pods --name my-pod
crictl pods --namespace default
crictl pods --state ready
crictl pods --state notready

# 실시간 모니터링
watch -n 1 "crictl pods --name my-pod"

# 파드 상세 분석 및 내부 컨테이너 확인
crictl inspectp $POD_ID
crictl inspectp --output json $POD_ID | jq '.'
crictl ps --pod $POD_ID
crictl inspectp $POD_ID | grep -A 10 "metadata"
crictl inspectp $POD_ID | grep -A 10 "labels"
```

### 2-3. 긴 출력 나눠 보기 (`more` / `less`)

```bash
crictl ps | more
crictl logs $CONTAINER_ID | more
crictl inspect $CONTAINER_ID | more
```

- `Space`: 다음 페이지, `Enter`: 한 줄 내리기, `q`: 종료
- 위로 스크롤하거나 `/키워드` 검색을 쓰려면 `| less`가 더 편하다.

---

## 3. 컨테이너 접속 및 파일 작업

```bash
CONTAINER_ID=$(crictl ps | grep your-container-name | awk '{print $1}')

# 셸 접속
crictl exec -it $CONTAINER_ID sh
crictl exec -it $CONTAINER_ID bash

# 진단 명령어
crictl exec $CONTAINER_ID ps aux
crictl exec $CONTAINER_ID netstat -tulpn
crictl exec $CONTAINER_ID df -h
crictl exec $CONTAINER_ID env
crictl exec $CONTAINER_ID cat /etc/hosts
crictl exec $CONTAINER_ID cat /etc/resolv.conf

# 파일 / 디렉토리 복사
crictl cp $CONTAINER_ID:/path/to/source /path/to/destination
crictl cp /path/to/source $CONTAINER_ID:/path/to/destination
crictl cp -r $CONTAINER_ID:/app/logs ./container-logs
crictl cp -r ./config $CONTAINER_ID:/app/

# 대용량 파일 및 용량 점검
crictl exec $CONTAINER_ID find / -type f -size +100M
crictl exec $CONTAINER_ID du -sh /*
```

---

## 4. 장애 디버깅 시나리오 1: kube-apiserver

`kubectl`이 응답하지 않을 때 노드에서 직접 `kube-apiserver` 컨테이너와 리눅스 `/proc/$PID`를 분석한다.

```bash
# 1. 컨테이너 상태 및 로그 확인
CONTAINER_ID=$(crictl ps -a | grep kube-apiserver | awk 'NR==1{print $1}')
crictl ps -a | grep kube-apiserver
crictl logs $CONTAINER_ID

# 2. 프로세스 및 네트워크 상태 확인
PID=$(crictl inspect $CONTAINER_ID | jq '.info.pid')
ls -la /proc/$PID/fd/
cat /proc/$PID/limits
netstat -nplt | grep $PID

# 3. 메모리 · CPU · OOM 상태 분석
cat /proc/$PID/status
cat /proc/$PID/stack
cat /proc/$PID/oom_score
cat /proc/$PID/oom_score_adj

# 4. 환경변수 · 시스템 콜 · 네임스페이스 분석
cat /proc/$PID/environ
strace -p $PID
ls -la /proc/$PID/ns/
```

---

## 5. 장애 디버깅 시나리오 2: etcdctl 추출과 상태 점검

노드에 `etcdctl`이 따로 설치되어 있지 않을 때, 실행 중인 `etcd` 컨테이너의 루트 파일시스템(`/proc/$ETCD_PID/root/...`)에서 바이너리를 호스트로 꺼내 사용한다.

```bash
# 1. etcd 컨테이너 ID 조회 (root 권한 권장)
ETCD_CONTAINER=$(crictl ps | grep etcd | awk '{print $1}')

# 2. etcdctl 바이너리 추출
mkdir -p /tmp/etcd-tools
ETCD_PID=$(crictl inspect $ETCD_CONTAINER | jq '.info.pid')
cp /proc/$ETCD_PID/root/usr/local/bin/etcdctl /tmp/etcd-tools/

# 3. 복사 확인
ls -l /tmp/etcd-tools/etcdctl
/tmp/etcd-tools/etcdctl version

# 4. 인증서 · 엔드포인트 환경변수 설정
export ETCDCTL_API=3
export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key
export ETCDCTL_ENDPOINTS=https://127.0.0.1:2379

# 5. etcd 클러스터 상태 확인
/tmp/etcd-tools/etcdctl endpoint health
/tmp/etcd-tools/etcdctl member list
/tmp/etcd-tools/etcdctl endpoint status --write-out=table
```

---

## 6. 실습 오류와 헷갈린 점

- **`crictl exec -it $CONTAINER_ID bash` 실패 (`executable file not found in $PATH`)**: `cilium-operator`(`6cc64d98045a8`) 같은 시스템 컴포넌트는 보안·용량 이유로 `bash`가 없는 경량(distroless/scratch) 이미지를 쓴다. 먼저 `sh`로 시도하고, `sh`도 없으면 `crictl logs $CONTAINER_ID | more` · `crictl inspect $CONTAINER_ID | more`로 확인한다. (`exec` 실습이 목적이면 `cilium-agent`, `istio-proxy`, `kube-proxy` 등 셸이 포함된 컨테이너를 선택한다.)
- **`echo $ETCD+PID`가 `ID`만 출력**: 언더바(`_`) 대신 `+`를 입력한 오타였다. `echo $ETCD_PID`로 확인한다.
- **`cp: cannot stat '/proc//root/usr/local/bin/etcdctl': No such file or directory`**: `sudo -i`로 `root` 셸에 들어가면 이전 `ubuntu` 셸에 저장한 `ETCD_CONTAINER`, `ETCD_PID` 변수가 초기화된다. 그래서 `$ETCD_PID`가 빈 값으로 들어가 경로가 깨진 것이다. **`sudo -i` 이후에 변수를 다시 지정**해야 한다.
- **`cp` 실행 후 아무 메시지도 안 뜨는 이유**: 리눅스에서 `cp`는 성공하면 별도 메시지를 출력하지 않는다. `ls -l /tmp/etcd-tools/etcdctl` 또는 `/tmp/etcd-tools/etcdctl version`으로 정상 복사 여부를 확인한다.

---

## 오늘 배운 것 정리

- **`crictl`**은 `kube-apiserver`가 죽어 `kubectl`이 안 될 때 노드 내부 CRI 런타임(`containerd` 등)을 직접 조회하는 디버깅 도구다.
- `/etc/crictl.yaml`에 `runtime-endpoint`와 `image-endpoint`로 `unix:///run/containerd/containerd.sock`을 지정한다.
- 긴 출력은 `| more` 또는 `| less`로 끊어 본다.
- 경량 시스템 컨테이너(`cilium-operator`, `coredns`, `kube-apiserver` 등)에는 `bash`가 없는 경우가 많아 `sh`나 `logs`/`inspect`를 써야 한다.
- `crictl inspect <ID> | jq '.info.pid'`로 컨테이너의 호스트 PID를 구하면 `/proc/$PID/`에서 파일 디스크립터, 리소스 제한, OOM 점수, 컨테이너 내부 파일시스템(`root/`)에 직접 접근할 수 있다.
- `sudo -i`로 `root` 셸을 전환하면 기존 셸 환경변수가 초기화되므로, `ETCD_CONTAINER`와 `ETCD_PID`를 `root` 셸 안에서 다시 잡아줘야 한다.
- `/proc/$ETCD_PID/root/usr/local/bin/etcdctl`에서 바이너리를 추출해 `etcd` 인증서·키 환경변수와 함께 실행하면 `endpoint health`, `member list`, `endpoint status`를 점검할 수 있다.
- `cp`는 성공 시 무출력이며, `ls -l`이나 `version` 명령으로 결과를 검증한다.

```plain text
kubectl 장애 → 노드 SSH(sudo -i) → crictl ps / inspect(jq '.info.pid') → /proc/$PID 분석 또는 etcdctl 추출 → etcdctl endpoint health / status 확인
```
