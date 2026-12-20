# Python으로 Kubernetes 제어하기, 쉽게 이해하기

## 한 줄 요약

> `kubectl`이나 YAML로 하던 Kubernetes 작업을 Python 코드로 실행해보는 실습이다.

## 무엇을 만드는 실습일까?

이 코드는 Kubernetes 클러스터 자체를 새로 만드는 코드가 아니다.

이미 만들어진 Kubernetes 클러스터 안에서 다음 작업을 한다.

- Pod 목록 조회
- Deployment 생성
- Pod 생성 및 관리
- Kubernetes 자원 수정과 삭제

```text
클러스터 생성       → kubeadm, EKS 등으로 수행
클러스터 내부 제어  → kubectl, curl, Python 등으로 수행
```

## kubectl, curl, Python의 관계

세 방법 모두 결국 Kubernetes API 서버에 요청을 보낸다.

```text
kubectl 명령 ─┐
curl 요청    ─┼→ kube-apiserver → Kubernetes 제어
Python 코드  ─┘
```

쉽게 비유하면 주문 방법만 다른 것이다.

```text
kubectl = 직원에게 말로 주문
curl    = 주문 내용을 직접 HTTP로 작성
Python  = 프로그램이 자동으로 주문
```

세 방법 모두 최종적으로 같은 kube-apiserver에 요청한다.

## kube-apiserver란?

kube-apiserver는 Kubernetes가 명령을 받는 입구다.

```text
사용자 또는 프로그램
        ↓
   kube-apiserver
        ↓
Control Plane이 판단
        ↓
Worker에서 Pod 실행
```

예를 들어 Python 코드에서 “nginx Pod 3개를 만들어줘”라고 요청하면 API 서버가 요청을 받고 Kubernetes가 Worker에 Pod를 배치한다.

## Python Kubernetes 라이브러리

Python에서 Kubernetes API를 쉽게 사용하려면 `kubernetes` 라이브러리를 설치한다.

```bash
pip install kubernetes
```

이 라이브러리가 HTTP 요청, 인증, Kubernetes 객체 변환 등을 대신 처리해준다.

```text
내 Python 코드
      ↓
kubernetes 라이브러리
      ↓
kube-apiserver
```

## 1. Kubernetes 접속 준비

```python
from kubernetes import client, config
from kubernetes.client.rest import ApiException

config.load_kube_config(context="practice-context")

apps_v1_api = client.AppsV1Api()
core_v1_api = client.CoreV1Api()
```

각 코드의 의미는 다음과 같다.

```text
load_kube_config() → kubeconfig에서 서버 주소와 인증 정보 읽기
CoreV1Api()        → Pod, Service 같은 기본 자원 제어 준비
AppsV1Api()        → Deployment 같은 앱 자원 제어 준비
```

쉽게 말하면 Python이 `kubectl`과 같은 접속 정보를 사용하도록 준비하는 과정이다.

## 2. Python으로 Pod 조회

```python
pods = core_v1_api.list_namespaced_pod(
    namespace="kube-system"
)
```

이 코드는 다음 명령과 비슷하다.

```bash
kubectl get pods -n kube-system
```

차이는 출력된 문자열을 보는 대신 Python 객체로 결과를 받는다는 점이다.

```python
for pod in pods.items:
    print(pod.metadata.name, pod.status.phase)
```

이렇게 원하는 정보만 골라서 사용할 수 있다.

```text
pod.metadata.name → Pod 이름
pod.status.phase  → Running, Pending 같은 Pod 상태
```

## Pod 이름을 골라서 조회하는 함수

```python
def get_pods_by_prefix(api_instance, namespace="default", name_prefix=""):
    pod_list = []

    try:
        pods = api_instance.list_namespaced_pod(
            namespace=namespace
        )

        for pod in pods.items:
            if pod.metadata.name.startswith(name_prefix):
                pod_list.append({
                    "name": pod.metadata.name,
                    "phase": pod.status.phase
                })

        return pod_list

    except ApiException as e:
        print(f"Pod 조회 실패: {e}")
        return pod_list
```

이 함수는 다음 순서로 작동한다.

```text
네임스페이스의 Pod 전체 조회
           ↓
원하는 이름으로 시작하는 Pod만 선택
           ↓
Pod 이름과 상태만 저장
           ↓
결과 반환
```

사용 예시는 다음과 같다.

```python
pods = get_pods_by_prefix(
    api_instance=core_v1_api,
    namespace="kube-system",
    name_prefix="cilium"
)

print(*pods, sep="\n")
```

이 코드는 `kube-system`에서 이름이 `cilium`으로 시작하는 Pod만 보여준다.

## 3. Python으로 Deployment 생성

Python으로 다음 내용을 정의한다.

```text
Deployment 이름: my-nginx
컨테이너 이미지: nginx:1.25
Pod 개수: 3개
컨테이너 포트: 80
```

전체 흐름은 다음과 같다.

```text
컨테이너 설정 생성
       ↓
Pod 설계도 생성
       ↓
Deployment 설계도 생성
       ↓
kube-apiserver에 생성 요청
       ↓
Worker에서 nginx Pod 3개 실행
```

### 컨테이너 정의

```python
container = client.V1Container(
    name="my-nginx",
    image="nginx:1.25",
    ports=[client.V1ContainerPort(container_port=80)]
)
```

어떤 컨테이너를 실행할지 정한다.

### Pod 설계도 정의

```python
pod_template = client.V1PodTemplateSpec(
    metadata=client.V1ObjectMeta(
        labels={"app": "my-nginx"}
    ),
    spec=client.V1PodSpec(
        containers=[container]
    )
)
```

앞에서 만든 컨테이너를 어떤 Pod에 넣을지 정한다.

### Deployment 정의

```python
spec = client.V1DeploymentSpec(
    replicas=3,
    selector=client.V1LabelSelector(
        match_labels={"app": "my-nginx"}
    ),
    template=pod_template
)
```

같은 Pod를 3개 유지하도록 설정한다.

```text
replicas=3 → nginx Pod를 항상 3개 유지
```

### API 서버에 생성 요청

```python
apps_v1_api.create_namespaced_deployment(
    namespace="default",
    body=deployment
)
```

완성한 Deployment 객체를 kube-apiserver에 보내 실제로 생성한다.

## YAML과 Python 비교

다음 YAML을 작성하고 `kubectl apply`하는 것과 비슷하다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-nginx
spec:
  replicas: 3
```

```text
YAML 방식
Deployment YAML 작성
        ↓
kubectl apply
        ↓
kube-apiserver

Python 방식
Deployment 객체 작성
        ↓
Python 라이브러리 호출
        ↓
kube-apiserver
```

결과는 같고 작성 방법만 다르다.

## 왜 Python으로 제어할까?

한두 번 실행하는 작업은 `kubectl`이 편하다. 하지만 조건에 따라 반복하거나 자동으로 처리하려면 Python이 유용하다.

예를 들면:

- 특정 이름의 Pod만 자동 조회
- 장애가 발생한 Pod 찾기
- 여러 Deployment 반복 생성
- 상태를 확인하고 자동 복구 작업 실행
- 운영 도구나 웹 서비스에서 Kubernetes 제어

```text
간단한 수동 작업 → kubectl
반복·조건·자동화 → Python
```

## 이번 실습의 전체 흐름

```text
1. Python 프로젝트와 가상환경 생성
2. kubernetes 라이브러리 설치
3. kubeconfig와 practice-context 불러오기
4. Python으로 Pod 목록 조회
5. Python 객체로 Deployment 정의
6. API 서버에 Deployment 생성 요청
7. Worker에서 nginx Pod 3개 실행
```

## 최종 정리

```text
kubectl = 명령어로 Kubernetes 제어
curl    = HTTP 요청으로 Kubernetes 제어
Python  = 코드로 Kubernetes 제어 및 자동화
```

세 방법 모두 kube-apiserver에 요청한다.

> 이 실습은 Kubernetes를 새로 만드는 것이 아니라, 이미 만든 Kubernetes 안의 Pod와 Deployment를 Python 코드로 조회하고 생성하는 과정이다.

---

## 실습 오류와 헷갈린 점

### 1. 전역 Python과 .venv

처음에는 전역 Python 경로에 `kubernetes` 패키지를 설치했다. 강의와 같은 독립 환경을 만들기 위해 프로젝트 안에 `.venv`를 만들고 다시 설치했다.

```text
전역 Python = 모든 프로젝트가 함께 사용
.venv       = apiserver-practice 프로젝트 전용 환경
```

```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install kubernetes ipykernel
```

### 2. 함수 매개변수 이름 불일치

강의 코드의 함수 정의는 `core_v1_api`를 받았지만 호출할 때는 `api_instance`라는 이름을 사용했다.

| 현상 | 원인 | 대응 | 결과 |
|---|---|---|---|
| `unexpected keyword argument 'api_instance'` | 함수 정의와 호출의 키워드 이름이 다름 | 함수와 호출을 `api_instance`로 통일 | Pod 목록 조회 가능 |

```python
def get_pods_by_prefix(api_instance, namespace="default", name_prefix=""):
    pods = api_instance.list_namespaced_pod(namespace=namespace)
```

Notebook에서는 함수 셀을 수정한 뒤 그 셀부터 다시 실행해야 새 정의가 반영된다.

### 배운 점

- Python Client는 클러스터를 새로 만드는 것이 아니라 기존 클러스터 내부 자원을 제어한다.
- Notebook 함수 정의를 수정하면 해당 셀을 다시 실행해야 한다.
