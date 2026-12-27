# Kubernetes 15. Pod 라이프사이클 관리와 Graceful Shutdown 실습

## [TIL] 오늘 한 일을 한 문장으로 요약하기

Kubernetes Pod의 상태(`Phase`)와 생성·종료 생명주기(Lifecycle), **우아한 종료(Graceful Shutdown)** 동작 방식을 정리하고, FastAPI 기반 `probe-demo` 앱에 **프로브(Probe)** 3종(`Startup`, `Readiness`, `Liveness`)을 적용해 `kubectl rollout restart` 시 서비스 순단이 사라지는 원리를 실습했다.

```plain text
Pod 삭제/재시작 요청 → Endpoints 제거 → preStop 훅 → SIGTERM(Graceful Shutdown) → 새 Pod startupProbe 통과 → readinessProbe 통과 → Service/iptables 갱신 → 무중단 트래픽 전환
```

---

## 1. Pod 기본 상태(Phase)

Kubernetes는 Pod의 전체 진행 상황을 `Phase` 필드로 표현한다.

| 상태(Phase) | 설명 |
| --- | --- |
| `Pending` | Kubernetes가 Pod를 승인했지만 컨테이너 중 하나 이상이 아직 실행 준비되지 않은 상태. 이미지 풀링(Pulling)이나 볼륨 마운트 등 초기화가 진행 중일 수 있다. |
| `Running` | Pod가 노드에 바인딩되고 모든 컨테이너가 생성된 상태. 최소 하나의 컨테이너가 실행 중이거나 시작·재시작 중이다. |
| `Succeeded` | Pod 내 모든 컨테이너가 성공적으로 종료된 상태. 주로 일회성 작업(Job)에서 나타난다. |
| `Failed` | 하나 이상의 컨테이너가 오류(exit code `0` 아님)로 종료된 상태. |
| `Unknown` | Pod 상태를 확인할 수 없는 상태. 주로 노드와의 통신 장애로 발생한다. |

---

## 2. Pod 생성 및 종료 생명주기(Lifecycle)

### 2-1. Pod 생성 프로세스

```plain text
kubectl 생성 요청 → kube-apiserver 수신 → etcd 저장 → kube-scheduler 노드 선택 → kubelet 전달 → 컨테이너 런타임 생성(이미지 풀링·볼륨 마운트·프로세스 시작) → Running 상태 업데이트
```

1. API 서버가 Pod 생성 요청을 받아 `etcd`에 객체를 저장한다.
2. **스케줄러(kube-scheduler)**가 노드 리소스, 어피니티(Affinity)/안티어피니티(Anti-affinity), 테인트(Taint)/톨러레이션(Toleration) 등을 고려해 적절한 노드를 선택한다.
3. 선택된 노드의 `kubelet`이 컨테이너 런타임에 생성을 요청해 이미지 풀링, 볼륨 마운트, 컨테이너 프로세스 시작을 수행한다.
4. 생성이 완료되면 `kubelet`이 API 서버에 `Running` 상태를 업데이트한다.

### 2-2. Pod 종료 프로세스

```plain text
kubectl delete 요청 → 삭제 타임스탬프 설정 → Endpoints/LB에서 Pod 제거 → preStop 훅 실행 → SIGTERM 전송 → 유예 기간 대기(기본 30초) → SIGKILL 강제 종료 → Terminated
```

1. API 서버가 Pod 오브젝트에 삭제 타임스탬프를 설정한다.
2. 트래픽 유입을 막기 위해 Service의 `Endpoints`와 로드밸런서에서 해당 Pod를 제거한다.
3. `preStop` 훅이 정의되어 있다면 먼저 실행한 뒤 컨테이너에 `SIGTERM` 시그널을 보낸다.
4. 종료 유예 기간(기본 `30`초) 동안 정상 종료를 기다리고, 그 안에 끝나지 않으면 `SIGKILL`로 강제 종료한다.

### 2-3. SIGTERM과 Graceful Shutdown

**우아한 종료(Graceful Shutdown)**는 앱이 종료 신호(`SIGTERM`)를 받았을 때 즉시 꺼지지 않고 현재 처리 중인 요청을 마무리한 뒤 안전하게 종료하는 동작이다.

- 새로운 요청 수신 중단
- 현재 처리 중인 요청 완료
- 데이터베이스 연결 및 파일 작업 안전 정리
- 임시 데이터 및 캐시 정리

최신 웹 프레임워크는 대부분 이 동작을 기본 또는 간단한 설정으로 지원한다.

- **Uvicorn(FastAPI)**: 종료 신호를 받으면 새 요청을 거절하고 현재 처리 중인 요청만 마무리한다.
- **Spring Boot**: 프로퍼티 파일에 `server.shutdown: graceful`을 설정해 활성화한다.
- **Node.js Express**: `process.on('SIGTERM')` 이벤트 핸들러로 직접 구현할 수 있다.

---

## 3. Probe 3종 개념과 동작 방식

**프로브(Probe)**는 `kubelet`이 컨테이너 상태를 주기적으로 점검해 초기화 지연, 트래픽 수신 가능 여부, 프로세스 먹통 상황을 구분해 대응하게 하는 장치다.

| 종류 | 확인 목적 | 실패 시 동작 | 핵심 특징 |
| --- | --- | --- | --- |
| `startupProbe` | 앱의 첫 구동(초기화) 완료 여부 | 설정된 임계치 초과 시 컨테이너 재시작 | 성공하기 전까지 `readinessProbe`와 `livenessProbe` 실행을 보류한다. 느린 부팅 앱에 유용하다. |
| `readinessProbe` | 요청(트래픽) 처리 준비 완료 여부 | Service `Endpoints`에서 Pod 제거 (재시작 안 함) | 다시 성공하면 `Endpoints`에 재편입한다. 일시적 부하 시 트래픽만 차단한다. |
| `livenessProbe` | 컨테이너의 정상 동작 여부 | 컨테이너 강제 재시작 | 교착 상태(Deadlock)나 무한 루프를 감지해 복구한다. |

---

## 4. probe-demo 실습: 서비스 순단과 Probe 개선

### 4-1. 실습용 FastAPI 앱과 Dockerfile

`inerplat/probe-demo:v0.0.1` 이미지는 시작 시 `10`초간 초기화 대기(`startup_event`), 종료 시 `2`초 간격의 정리 작업(`cleanup`), 그리고 `/health` 엔드포인트를 시뮬레이션한다.

```python
import asyncio
from fastapi import FastAPI
import uvicorn
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = FastAPI()

@app.on_event("startup")
async def startup_event():
    logger.info("Application is starting up...")
    await asyncio.sleep(10)
    logger.info("Startup completed")

@app.on_event("shutdown")
async def shutdown_event():
    logger.info("Application is shutting down...")
    await cleanup()

async def cleanup():
    cleanup_tasks = [
        "Closing database connections",
        "Finishing pending requests",
        "Saving application state",
        "Releasing system resources",
        "Good bye"
    ]
    for task in cleanup_tasks:
        logger.info(f"Cleanup: {task}")
        await asyncio.sleep(2)
    logger.info("Cleanup completed")

@app.get("/health")
async def health_check():
    return {"status": "healthy"}

if __name__ == "__main__":
    uvicorn.run("app:app", host="0.0.0.0", port=8000, log_level="info")
```

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir fastapi uvicorn python-multipart

COPY app.py .

EXPOSE 8000

CMD ["python", "app.py"]
```

### 4-2. Probe 미적용 상태의 롤링 재시작 테스트

Probe가 없는 Deployment(`replicas: 2`)와 `NodePort`(`30000`) Service를 배포한다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: probe-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: probe-demo
  template:
    metadata:
      labels:
        app: probe-demo
    spec:
      containers:
        - name: fastapi
          image: inerplat/probe-demo:v0.0.1
          imagePullPolicy: Always
          ports:
            - containerPort: 8000
---
apiVersion: v1
kind: Service
metadata:
  name: probe-demo
spec:
  selector:
    app: probe-demo
  ports:
    - port: 80
      targetPort: 8000
      nodePort: 30000
  type: NodePort
```

노드 IP를 확인하고 `0.5`초 간격으로 `/health` 요청을 반복하면서 롤링 재시작을 실행한다.

```bash
kubectl get nodes -o wide
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')

while true; do
  curl -m 1 http://$NODE_IP:30000/health
  echo ""
  sleep 0.5
done
```

```bash
kubectl rollout restart deployment probe-demo
```

Probe가 없으면 앱 초기화(`10`초)가 끝나기 전에도 새 Pod가 트래픽을 받기 때문에 아래처럼 연결 실패(서비스 순단)가 발생한다.

```plain text
{"status":"healthy"}
{"status":"healthy"}
{"status":"healthy"}
curl: (7) Failed to connect to 192.168.64.31 port 30000 after 0 ms: Couldn't connect to server
curl: (7) Failed to connect to 192.168.64.31 port 30000 after 0 ms: Couldn't connect to server
{"status":"healthy"}
{"status":"healthy"}
curl: (7) Failed to connect to 192.168.64.31 port 30000 after 3 ms: Couldn't connect to server
```

### 4-3. Probe 적용 후 개선 결과

3가지 Probe를 모두 적용한 Deployment 매니페스트로 개선한다. (원본 강의 노트의 `- name: fastapi`, `- containerPort: 8000` 들여쓰기를 YAML 규칙에 맞게 수정해 두었다.)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: probe-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: probe-demo
  template:
    metadata:
      labels:
        app: probe-demo
    spec:
      containers:
        - name: fastapi
          image: inerplat/probe-demo:v0.0.1
          ports:
            - containerPort: 8000
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 3
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15
            failureThreshold: 10
            periodSeconds: 20
          startupProbe:
            httpGet:
              path: /health
              port: 8000
            failureThreshold: 30
            periodSeconds: 10
```

각 설정값이 안정적인 응답을 보장하는 이유는 다음과 같다.

- `startupProbe`: `10`초 × `30`회 = 최대 `300`초 동안 초기 부팅을 기다린다. 통과 전까지 나머지 Probe를 실행하지 않아 `CrashLoopBackOff`를 막는다.
- `readinessProbe`: `3`초 간격으로 확인하고 `3`회 연속(`9`초) 실패하면 Pod를 죽이지 않고 트래픽만 잠시 차단한다.
- `livenessProbe`: `20`초 × `10`회 = 최대 `200`초 연속 실패해야만 재시작하므로 순간적인 부하 지연으로 억울하게 재시작되는 일을 방지한다.

동일하게 `kubectl rollout restart deployment probe-demo`를 실행해 비교한 결과는 아래와 같다.

| 구분 | Probe 미적용 | Probe 적용 |
| --- | --- | --- |
| 트래픽 수신 시점 | 준비 여부와 무관하게 즉시 수신 | `startupProbe` · `readinessProbe` 통과 후 수신 |
| 재시작 시 기존 Pod | 순단 발생 및 요청 실패 | 새 Pod가 준비될 때까지 기존 Pod가 요청 처리 후 종료 |
| 결과 | 간헐적 `Couldn't connect to server` 발생 | 무중단 서비스 유지 |

---

## 5. 파드가 재시작되어도 연결이 유지되는 원리

Pod가 삭제되고 새로 뜨면 Pod IP가 바뀌지만, 아래 3가지 장치가 함께 동작하기 때문에 서비스 연결이 끊기지 않는다.

1. **Service (고정 대표 주소)**: 클라이언트와 내부 앱은 바뀌는 Pod IP가 아니라 고정된 `Service` 주소로 요청을 보낸다.
2. **kube-proxy와 iptables (실시간 규칙 갱신)**: 새 Pod가 `readinessProbe`를 통과해 준비 완료되면 `kube-proxy`가 각 노드의 `iptables` 규칙을 즉시 갱신해 새 Pod IP로 트래픽을 연결한다.
3. **`replicas: 2` (교대 처리)**: Pod A가 재시작 중인 동안 `readinessProbe`가 Pod A로 가는 경로만 차단하고, 살아 있는 Pod B가 전체 트래픽을 받아준다. Pod A가 복구되면 다시 둘이 나눠서 처리한다.

---

## 6. 헷갈린 점

- **`ssh ./id_rsa ubuntu@<IP>` 오류 (`Could not resolve hostname ./id_rsa`)**: 개인키 파일을 지정하는 `-i`(identity file) 옵션이 빠지면 터미널이 `./id_rsa`를 접속할 호스트명으로 오인한다. `ssh -i ./id_rsa ubuntu@<IP>`로 실행해야 하며, Git Bash에서 `Permissions ... are too open` 오류가 나면 `chmod 400 ./id_rsa`로 키 권한을 줄인다.
- **`echo $NODE_IP`가 빈 값으로 나오는 문제**: 현재 터미널 세션에 `NODE_IP` 환경 변수가 저장되지 않은 상태다. `kubectl get nodes -o wide`로 IP를 확인해 `export NODE_IP=172.31.11.132`처럼 직접 지정하거나, `export NODE_IP=$(kubectl get node worker-1 -o jsonpath='{.status.addresses[?(@.type=="InternalIP")].address}')`로 자동 추출한다.
- **Probe를 설정하면 왜 응답이 계속 `healthy`로 오는가**: 부팅 시간(`startupProbe`, 최대 `300`초)을 벌어주고, 준비된 Pod에만 트래픽을 넘기며(`readinessProbe`), 일시 지연으로 바로 재시작하지 않게(`livenessProbe`, 최대 `200`초) 설정했기 때문이다.
- **재시작 중 Pod IP가 바뀌어도 연결이 안 끊기는 이유**: `replicas: 2`로 두 Pod가 교대하면서 트래픽을 받아주고, 새 Pod가 `readinessProbe`를 통과하는 순간 `Service`와 `kube-proxy`/`iptables`가 자동으로 라우팅 대상을 갱신하기 때문이다.

---

## 오늘 배운 것 정리

- Pod의 상태는 `Pending`, `Running`, `Succeeded`, `Failed`, `Unknown` 5단계 `Phase`로 관리된다.
- Pod 종료는 `Endpoints` 제거 → `preStop` 훅 → `SIGTERM` → 유예 기간(기본 `30`초) → `SIGKILL` 순서로 진행된다.
- `Graceful Shutdown`은 `SIGTERM` 수신 후 새 요청을 차단하고 기존 요청과 리소스 정리를 마친 뒤 종료하는 패턴이다.
- `startupProbe`는 초기 부팅 대기, `readinessProbe`는 트래픽 유입 제어, `livenessProbe`는 먹통 컨테이너 재시작을 담당한다.
- `startupProbe`가 통과하기 전에는 `readinessProbe`와 `livenessProbe`가 실행되지 않는다.
- `probe-demo`처럼 초기화 지연(`10`초)이 있는 앱에 Probe가 없으면 롤링 재시작 중 `Couldn't connect to server` 순단이 발생한다.
- `replicas: 2`, `readinessProbe`, `Service`, `kube-proxy`/`iptables`가 함께 동작해 Pod IP가 바뀌어도 무중단으로 교대할 수 있다.
- SSH 접속 시 개인키 파일 지정에는 `-i` 옵션이 필수이며, 셸 변수 `$NODE_IP`는 세션마다 `export`로 설정해야 한다.

```plain text
새 Pod 생성 → startupProbe 통과(최대 300초) → readinessProbe 통과 → Service/iptables에 새 Pod 추가 → 기존 Pod Endpoints 제거 → SIGTERM(Graceful Shutdown) → 무중단 교체 완료
```
