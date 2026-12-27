# Kubernetes 17. 컨테이너 리소스 관리와 HPA · VPA 오토스케일링

## [TIL] 오늘 한 일을 한 문장으로 요약하기

Kubernetes 컨테이너 리소스 제어(`Request`, `Limit`, `cgroup`, `QoS`)와 `OOMKilled` 원리를 정리하고, **메트릭 서버(Metrics Server)**를 기반으로 **HPA(Horizontal Pod Autoscaler)**와 **VPA(Vertical Pod Autoscaler)**를 구성·실습·정리했다.

```plain text
Request/Limit 설정(cgroup 제한) → Metrics Server 수집(kubelet API) → HPA(Pod 수 수평 확장) / VPA(Pod 리소스 수직 조정) → 부하 테스트 및 정리(kubectl delete)
```

---

## 1. 컨테이너 리소스 관리 (Request · Limit · cgroup · QoS)

### 1-1. Request와 Limit

Kubernetes는 `resources.requests`와 `resources.limits` 필드로 컨테이너의 CPU·메모리 사용을 제어하며, 내부적으로 리눅스 **cgroup(Control Groups)**(`cpu` / `memory` subsystem)을 사용한다.

| 구분 | 의미 | 초과/부족 시 동작 |
| --- | --- | --- |
| `Request` (요청량) | 컨테이너가 보장받아야 하는 최소 리소스 양 | `kube-scheduler`가 배치 기준으로 사용. 노드 가용 자원이 부족하면 스케줄링하지 않는다. |
| `Limit` (제한량) | 컨테이너가 사용할 수 있는 최대 리소스 양 | CPU 초과 시 **스로틀링(Throttling)** 발생. 메모리 초과 시 **OOM(Out of Memory) Killer**가 Pod를 종료한다. |

### 1-2. 리소스 단위

- **CPU**: 코어 수 기준 (`1` CPU = `1000m`, `0.5` CPU = `500m`, `0.1` CPU = `100m`)
- **메모리**: 바이트 기준 (`Ki`, `Mi`, `Gi` / `1Mi` = `1024Ki`, `1Gi` = `1024Mi`)

### 1-3. OOMKilled 테스트

메모리 `limit`이 `200Mi`인 Pod에서 `250M`를 할당하면 `OOMKilled` 후 `CrashLoopBackOff`가 발생한다.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: memory-demo
spec:
  containers:
    - name: memory-demo
      image: polinux/stress
      resources:
        limits:
          memory: "200Mi"
        requests:
          memory: "100Mi"
      command: ["stress"]
      args: ["--vm", "1", "--vm-bytes", "250M", "--vm-hang", "1"]
EOF

kubectl get pod memory-demo --watch
kubectl describe pod memory-demo
```

```plain text
NAME          READY   STATUS             RESTARTS   AGE
memory-demo   0/1     OOMKilled          0          10s
memory-demo   0/1     CrashLoopBackOff   1          20s

# Events:
# Warning  OOMKilled  8s  kubelet  Container memory-demo was killed due to OOM (Out of Memory)
```

### 1-4. QoS(Quality of Service) 클래스

| QoS 클래스 | 조건 | 리소스 부족 시 우선순위 |
| --- | --- | --- |
| `Guaranteed` | 모든 컨테이너의 `Request == Limit` | 가장 높음 (가장 나중에 종료) |
| `Burstable` | `Request < Limit` (또는 일부만 설정) | 중간 |
| `BestEffort` | `Request`와 `Limit` 모두 미설정 | 가장 낮음 (가장 먼저 종료) |

- `Request`가 너무 높으면 리소스 낭비, 너무 낮으면 성능 저하가 발생한다.
- `Limit`은 피크 시간대 사용량을 고려해 설정하고, 메모리 `Limit`은 `OOMKilled` 위험이 있으므로 신중히 잡는다.

---

## 2. Metrics Server 설치와 역할

**메트릭 서버(Metrics Server)**는 각 워커 노드의 `kubelet`에서 CPU·메모리 실시간 사용량을 수집·집계해 메모리에 잠시 보관하는 컴포넌트다.

- **`kubectl top` 조회**: `kubectl top nodes`, `kubectl top pods` 실행에 필수다.
- **오토스케일링 기준 데이터**: `HPA`가 현재 CPU/메모리 사용률을 계산하는 기준 메트릭을 제공한다.
- **모니터링 도구와의 차이**: 과거 기록 장기 저장이나 그래프 대시보드 기능은 없으므로, 장기 추세 분석은 **Prometheus + Grafana**를 별도로 사용한다.

```bash
# metrics-server 설치
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 설치 확인
kubectl get deployment metrics-server -n kube-system

# 자체 서명 인증서 환경용 insecure TLS 패치 적용
kubectl patch deployment metrics-server -n kube-system \
  --type='json' \
  -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'
```

---

## 3. HPA(Horizontal Pod Autoscaler) 실습

**HPA**는 `metrics-server`에서 수집한 메트릭과 목표치를 비교해 Pod의 **개수(`replicas`)**를 자동으로 조절한다.

```plain text
metrics-server 수집 → 목표 CPU 사용률 비교 → 필요 replicas 계산 → Deployment 자동 스케일링
```

### 3-1. 대상 Deployment와 Service 배포

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
spec:
  selector:
    matchLabels:
      run: nginx-app
  replicas: 1
  template:
    metadata:
      labels:
        run: nginx-app
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
          resources:
            limits:
              cpu: 300m
            requests:
              cpu: 100m
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-app
spec:
  selector:
    run: nginx-app
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

### 3-2. HPA 생성 명령어 해석

```bash
kubectl autoscale deployment nginx-app --cpu-percent=15 --min=1 --max=10
kubectl get hpa
```

- `--cpu-percent=15`: `requests.cpu` 대비 평균 CPU 사용률이 `15%`를 넘으면 늘리고 낮아지면 줄인다.
- `--min=1` / `--max=10`: 트래픽이 없어도 최소 `1`개, 몰려도 최대 `10`개 범위 안에서 조절한다.

### 3-3. 부하 테스트와 스케일 다운

`busybox` 기반 `load-generator`(`replicas: 10`)로 요청 부하를 주어 HPA 확장을 관찰한다.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: load-generator
spec:
  replicas: 10
  selector:
    matchLabels:
      app: load-generator
  template:
    metadata:
      labels:
        app: load-generator
    spec:
      containers:
        - name: load-generator
          image: busybox
          command: ["/bin/sh"]
          args:
            - -c
            - "while sleep 0.01; do wget -q -O- http://nginx-app; done"
EOF

kubectl get hpa nginx-app --watch
```

부하를 내리려면 `k9s`에서 `load-generator` 선택 후 `s → 0` 또는 아래 명령어로 스케일 다운한다.

```bash
kubectl scale deployment load-generator --replicas=0
```

`load-generator`를 `0`개로 줄이면 CPU 사용률이 내려가고, 기본 쿨다운 시간(약 `5`분) 뒤 `nginx-app`도 자동으로 `min=1`까지 축소된다.

---

## 4. VPA(Vertical Pod Autoscaler) 실습

**VPA**는 Pod의 개수가 아니라 Pod `1`개의 **CPU·메모리 스펙(`requests`/`limits`)**을 사용 패턴에 맞게 추천하거나 자동 조정한다. 별도 설치가 필요하다.

### 4-1. VPA 설치

```bash
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler/
./hack/vpa-up.sh
```

### 4-2. VPA updateMode 종류

| `updateMode` | 동작 방식 |
| --- | --- |
| `Off` | Pod를 재시작하지 않고 적정 CPU/메모리 추천값만 계산·조회한다. |
| `Initial` | 이미 실행 중인 Pod는 유지하고, 새로 생성되는 Pod에만 추천값을 적용한다. |
| `Auto` (deprecated) / `Recreate` | 실행 중인 Pod를 종료하고 새 스펙으로 재생성한다. |
| `InPlace` / `InPlaceOrRecreate` | 가능하면 재시작 없이 제자리에서 스펙 변경을 시도한다. |

### 4-3. VPA 적용 예시

HPA와 CPU/메모리 기준으로 충돌하지 않도록 기존 HPA를 먼저 제거한다.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: nginx-app-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: nginx-app
  updatePolicy:
    updateMode: "Auto"   # 신규 환경에서는 Recreate, Initial, Off 등 명시 권장
  resourcePolicy:
    containerPolicies:
      - containerName: '*'
        minAllowed:
          cpu: 50m
          memory: 50Mi
        maxAllowed:
          cpu: 200m
          memory: 500Mi
```

```bash
kubectl delete hpa nginx-app
kubectl apply -f vpa.yaml
kubectl describe vpa nginx-app-vpa
```

### 4-4. HPA와 VPA 비교

| 특성 | HPA (수평 확장) | VPA (수직 확장) |
| --- | --- | --- |
| 조절 대상 | Pod 개수 (`replicas`) | Pod 1개의 CPU/메모리 (`requests`/`limits`) |
| 적합한 워크로드 | 웹·API 서버 등 분산 쉬운 앱 | DB·배치 등 개수 확장이 어려운 앱 |
| 장점 | 부하 분산에 효과적 | 리소스 효율성 향상 |
| 단점 | 리소스 낭비 가능 | 기본적으로 Pod 재시작 필요 |

---

## 5. 실습 리소스 정리(삭제) 명령어

```bash
# 실습 앱 및 오토스케일링 리소스 삭제
kubectl delete vpa nginx-app-vpa
kubectl delete hpa nginx-app
kubectl delete deploy nginx-app load-generator
kubectl delete svc nginx-app
kubectl delete pod memory-demo

# 정리 확인
kubectl get deploy,svc,hpa,vpa,pod
```

선택적으로 VPA와 Metrics Server까지 제거하려면 아래 명령어를 사용한다.

```bash
# VPA 제거 (autoscaler/vertical-pod-autoscaler 디렉토리에서 실행)
./hack/vpa-down.sh

# Metrics Server 제거
kubectl delete -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

---

## 6. 실습 경고와 헷갈린 점

- **`kubectl autoscale` 후 `<unknown>/15%`로 표시되는 이유**: `metrics-server`가 미설치되어 있거나, 대상 Deployment에 `resources.requests.cpu`가 빠져 있어 사용률(%) 계산이 불가능한 경우다.
- **`nginx-app`을 수동으로 줄여도 다시 늘어나는 이유**: `load-generator`가 계속 부하를 주는 동안 HPA가 목표치(`15%`)를 유지하려 다시 확장한다. 먼저 `load-generator`를 `0`으로 스케일 다운하면 약 `5`분 쿨다운 뒤 자동으로 `1`개로 줄어든다.
- **`updateMode: "Auto"` 경고 메시지**:

```plain text
Warning: spec.updatePolicy: "Auto" mode is deprecated and will be removed in a future API version.
Use explicit update modes like: [InPlace InPlaceOrRecreate Initial Off Recreate].
```

  - 에러가 아니라 단순 경고이며 `verticalpodautoscaler.autoscaling.k8s.io/nginx-app-vpa created`로 정상 생성되었다. 경고를 없애려면 `updateMode`를 `"Recreate"` 등 명시적 모드로 변경해 다시 `apply`한다.
- **HPA와 VPA 동시 사용 시 충돌**: CPU 사용률이 오를 때 HPA는 개수를 늘리고 VPA는 크기를 키우려 해 충돌한다. 함께 쓰려면 VPA를 `Off` 모드로 추천값만 조회하거나, HPA 기준을 커스텀 지표(트래픽 수 등)로 분리한다.

---

## 오늘 배운 것 정리

- 컨테이너 리소스는 `Request`(최소 보장량, 스케줄링 기준)와 `Limit`(최대 제한량, 초과 시 CPU 스로틀링·메모리 `OOMKilled`)으로 제어하며, 내부적으로 리눅스 `cgroup`을 사용한다.
- `Request`/`Limit` 설정 조합에 따라 Pod의 `QoS` 클래스는 `Guaranteed`, `Burstable`, `BestEffort` 3단계로 결정된다.
- **Metrics Server**는 실시간 CPU/메모리 사용량을 수집해 `kubectl top`과 `HPA`에 제공하며, 장기 저장/시각화는 Prometheus + Grafana를 쓴다.
- `kubectl autoscale`이 정상 동작하려면 `metrics-server`와 `resources.requests.cpu`가 모두 필요하다.
- **HPA**는 Pod 개수(`replicas`)를 수평 조절하고, **VPA**는 Pod `1`개의 리소스 크기를 수직 조절하거나 추천한다.
- VPA의 `updateMode: "Auto"`는 deprecated 경고가 뜨며, `Off`, `Initial`, `Recreate`, `InPlace`, `InPlaceOrRecreate` 중 명시적 모드 사용이 권장된다.
- HPA와 VPA를 동일 CPU/메모리 지표로 동시에 쓰면 충돌하므로 모드를 `Off`로 두거나 지표를 분리해야 한다.
- 부하 테스트 후에는 `load-generator`를 먼저 스케일 다운하고, 최종적으로 `kubectl delete`로 실습 리소스를 정리한다.

```plain text
Request/Limit 설정 → Metrics Server 설치(--kubelet-insecure-tls) → HPA(autoscale + load-generator) → HPA 삭제 → VPA(vpa-up.sh + vpa.yaml) → 리소스 삭제 정리
```
