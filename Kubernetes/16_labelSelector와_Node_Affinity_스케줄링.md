# Kubernetes 16. labelSelector와 Node Affinity를 활용한 노드 선택 및 스케줄링

## [TIL] 오늘 한 일을 한 문장으로 요약하기

Kubernetes에서 **레이블(Labels)**과 **셀렉터(LabelSelector)**를 이용해 리소스를 연결하고, `nodeSelector`, **노드 어피니티(Node Affinity)**, **Pod 어피니티(Pod Affinity)**, **Pod 안티어피니티(Pod Anti-Affinity)**로 Pod를 원하는 노드에 배치하는 스케줄링(Scheduling) 방식을 정리했다.

```plain text
노드 레이블 지정(kubectl label nodes) → Pod 스케줄링 규칙 선언(nodeSelector / Affinity / Anti-Affinity) → kube-scheduler 조건 평가 → 적합 노드 배치(또는 Pending) → kubectl get pod -o wide 검증
```

---

## 1. Labels와 LabelSelector 기본 개념

**레이블(Label)**은 노드·Pod·Service 등 모든 Kubernetes 리소스에 붙이는 `key-value` 쌍의 이름표다. Pod는 재시작하거나 교체될 때 IP가 계속 바뀌므로, 고정 IP 대신 레이블과 **셀렉터(LabelSelector)**로 서로를 찾고 연결한다.

- **Deployment → Pod 관리**: `spec.selector.matchLabels`와 `spec.template.metadata.labels`가 정확히 일치해야 해당 Pod들을 `replicas` 수만큼 관리한다.
- **Service → Pod 연결**: Service의 `selector`와 동일한 `labels`를 가진 Pod로만 트래픽을 전달한다.
- **자주 쓰는 레이블 예시**:
  - `environment`: `production`, `staging`, `development`
  - `app`: `frontend`, `backend`, `database`
  - `tier`: `web`, `cache`, `db`

```yaml
spec:
  replicas: 2
  selector:
    matchLabels:
      app: probe-demo   # app: probe-demo 레이블이 붙은 Pod만 관리
  template:
    metadata:
      labels:
        app: probe-demo # 생성되는 Pod에 붙일 레이블
```

---

## 2. 노드 레이블링과 nodeSelector

`kube-scheduler`는 기본적으로 가용한 노드에 Pod를 배치하지만, GPU 워크로드·SSD 기반 DB·운영/개발 분리·가용영역(AZ) 고정처럼 특정 노드에 배치해야 할 때 **노드 레이블링(Node Labeling)**과 `nodeSelector`를 사용한다.

### 2-1. 노드 레이블 추가·확인·제거

```bash
# 레이블 추가
kubectl label nodes <node-name> disk=ssd
kubectl label nodes <node-name> gpu=true
kubectl label nodes <node-name> environment=production

# 노드 레이블 확인
kubectl get nodes --show-labels

# 레이블 제거 (키 이름 뒤에 - 부착)
kubectl label nodes <node-name> gpu-
```

### 2-2. nodeSelector 실습

`nodeSelector`에 `gpu: "true"`를 지정하면 해당 레이블이 있는 노드에만 Pod가 스케줄링된다. 조건을 만족하는 노드가 없으면 Pod는 `Pending` 상태로 대기한다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gpu-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gpu-app
  template:
    metadata:
      labels:
        app: gpu-app
    spec:
      nodeSelector:
        gpu: "true"
      containers:
        - name: gpu-container
          image: nginx:1.25
```

레이블을 추가한 뒤 `-o wide` 옵션으로 `NODE` 컬럼을 확인해 지정한 노드에 배치되었는지 검증한다.

```bash
kubectl apply -f gpu.yaml
kubectl get pods                    # 레이블 미지정 시 Pending 확인
kubectl label nodes worker-1 gpu=true
kubectl get pod -o wide             # IP 및 NODE 컬럼(worker-1) 확인
```

### 2-3. Deployment 스케일 조정 (`replicas: 0`)

Deployment 정의는 유지한 채 실행 중인 Pod만 내리고 싶을 때 사용한다.

- **k9s**: 대상 Deployment 선택 후 `s`(Scale) → `0` 입력 → `Enter` (`READY`가 `1/1` → `0/0`으로 변경)
- **kubectl**:

```bash
kubectl scale deployment gpu-deployment --replicas=0
```

---

## 3. Node Affinity

**노드 어피니티(Node Affinity)**는 `nodeSelector`보다 유연한 표현식(`In` 등)과 필수/선호 조건을 제공한다.

| 특성 | `requiredDuringSchedulingIgnoredDuringExecution` | `preferredDuringSchedulingIgnoredDuringExecution` |
| --- | --- | --- |
| 강제성 | 조건을 반드시 만족해야 함 | 만족하도록 시도하되 필수는 아님 |
| 조건 미충족 시 | 스케줄링 실패 (`Pending`) | 다른 노드에 배치 진행 |
| 평가 시점 | 스케줄링 시점에만 평가 (실행 중 무시) | 스케줄링 시점에만 평가 (실행 중 무시) |
| 주요 사용 사례 | 특정 하드웨어(GPU, SSD) 필수 워크로드 | 가능하면 선호 노드에 배치할 때 |

### 3-1. 필수 조건(`required`) 예시

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd
```

### 3-2. 선호 조건(`preferred`) 예시

```yaml
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 1
          preference:
            matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd
```

---

## 4. Pod Affinity와 Pod Anti-Affinity

| 구분 | 목적 | 동작 | 대표 활용 사례 |
| --- | --- | --- | --- |
| `podAffinity` | Pod끼리 가깝게 배치 | 지정된 레이블의 Pod가 있는 노드(`topologyKey`)와 같은 곳에 배치 | 통신이 잦은 `frontend`와 `backend` 동시 배치 |
| `podAntiAffinity` | Pod끼리 서로 분산 배치 | 지정된 레이블의 Pod가 있는 노드를 피해 배치 | **Redis** 등 고가용성(HA) 인스턴스의 노드 분산 |

### 4-1. Pod Affinity 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - backend
          topologyKey: kubernetes.io/hostname
```

### 4-2. Pod Anti-Affinity 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: redis
  labels:
    app: redis
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - redis
          topologyKey: kubernetes.io/hostname
```

참고로 **레디스(Redis)**는 데이터를 메모리(RAM)에 저장하는 초고속 `Key-Value` 저장소로 캐싱·세션 저장·실시간 랭킹에 쓰인다. 기본 설정은 Pod 종료 시 데이터가 초기화되지만, 디스크 영속성 옵션인 **RDB**(주기적 스냅샷)나 **AOF**(명령어 로그 기록)를 `PV`/`PVC`와 함께 설정하면 재시작 후에도 데이터를 복구할 수 있다.

---

## 5. Node Affinity 실습 (disktype=ssd 기반 MySQL Pod)

노드별 디스크 타입 레이블을 지정한 뒤 `disktype=ssd` 노드에만 `db-pod`를 배치한다.

```bash
kubectl get nodes
kubectl label nodes worker-1 disktype=ssd
kubectl label nodes worker-2 disktype=hdd
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: db-pod
  labels:
    app: database
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd
  containers:
    - name: db
      image: mysql:5.7
      env:
        - name: MYSQL_ALLOW_EMPTY_PASSWORD
          value: "yes"
```

```bash
kubectl apply -f db-pod.yaml
kubectl get pod -o wide
kubectl describe pod db-pod
```

---

## 6. 실습 오류와 헷갈린 점

- **`nodeSelector: gpu: "true"`는 실제 GPU 유무를 검사하는가**: 아니다. `kube-scheduler`는 물리적 하드웨어를 확인하지 않고 노드에 붙은 `gpu=true` 레이블 문자열만 확인해 배치한다. 레이블이 없는 노드만 있으면 `Pending`으로 대기하고, 일반 노드에 잘못 붙여두면 그대로 배치된다.
- **`kubectl get pod -o wide`를 쓰는 이유**: 기본 `kubectl get pod`는 어느 노드에 배치되었는지 보여주지 않는다. `-o wide` 옵션을 붙여야 `NODE` 컬럼에서 실제로 `worker-1`에 떴는지 검증할 수 있다.
- **`db-pod` (`mysql:5.7`)가 `Error` → `CrashLoopBackOff`로 떨어진 원인**: `worker-1` 노드에 정상 스케줄링된 뒤 컨테이너가 실행 직후 종료된 상태였다. `kubectl logs db-pod --previous`로 확인한 결과 아래 메시지가 출력되었다.

```plain text
[ERROR] [Entrypoint]: Database is uninitialized and password option is not specified
You need to specify one of the following as an environment variable:
- MYSQL_ROOT_PASSWORD
- MYSQL_ALLOW_EMPTY_PASSWORD
- MYSQL_RANDOM_ROOT_PASSWORD
```

- **해결 방법**: `db-pod.yaml`의 컨테이너 `spec.containers[].env`에 `MYSQL_ROOT_PASSWORD` 또는 실습용 `MYSQL_ALLOW_EMPTY_PASSWORD: "yes"`를 **새로 추가**한 뒤 `kubectl delete -f db-pod.yaml && kubectl apply -f db-pod.yaml`로 재생성하면 `1/1 Running` 상태가 된다. (`"yes"`는 반드시 큰따옴표로 감싼다.)
- **Redis는 서버가 꺼지면 항상 초기화되는가**: 기본 인메모리 설정에서는 초기화되지만, `RDB`(스냅샷) 또는 `AOF`(작업 로그) 백업 옵션과 `PV`/`PVC`를 함께 구성하면 데이터를 유지할 수 있다.

---

## 오늘 배운 것 정리

- **Label**은 리소스에 붙이는 `key-value` 이름표, **LabelSelector**는 해당 이름표를 기준으로 대상 리소스를 고르는 필터다.
- `kubectl label nodes <노드명> 키=값`으로 레이블을 붙이고, `키-`로 제거한다.
- `nodeSelector`는 실제 하드웨어 존재 여부가 아니라 노드의 **레이블 일치 여부**만 평가해 배치하며, 일치 노드가 없으면 `Pending`으로 남는다.
- `Node Affinity`의 `required`는 필수 조건(미충족 시 `Pending`), `preferred`는 선호 조건(미충족 시 다른 노드 배치 가능)이며 둘 다 스케줄링 시점에만 평가된다.
- `podAffinity`는 통신이 잦은 Pod를 같은 노드에 모을 때, `podAntiAffinity`는 HA가 필요한 Pod(예: Redis)를 서로 다른 노드에 분산할 때 사용한다.
- Pod 배치 결과 검증은 `kubectl get pod -o wide`의 `NODE` 컬럼으로 확인한다.
- `Deployment` 리소스는 유지한 채 Pod만 내리려면 `k9s`의 `s → 0` 또는 `kubectl scale deployment <이름> --replicas=0`을 사용한다.
- MySQL 컨테이너가 `CrashLoopBackOff`로 죽을 때는 `kubectl logs <파드> --previous`로 원인을 먼저 확인하고, 필수 환경변수(`MYSQL_ROOT_PASSWORD` 등)를 추가해 해결한다.

```plain text
노드 레이블 부여(kubectl label) → 스케줄링 규칙 정의(nodeSelector / Affinity / Anti-Affinity) → 조건 평가(Pending 또는 배치) → 컨테이너 실행 확인(logs --previous / -o wide)
```
