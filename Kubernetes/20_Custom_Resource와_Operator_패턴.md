# Kubernetes 20. Custom Resource(CR/CRD)와 Operator 패턴 활용

## [TIL] 오늘 한 일을 한 문장으로 요약하기

Kubernetes API를 확장하는 **커스텀 리소스(CR, Custom Resource)**와 **커스텀 리소스 정의(CRD, Custom Resource Definition)**, 이를 감시해 동작하는 **오퍼레이터(Operator)** 패턴을 정리하고, 파이썬 **Kopf** 프레임워크로 `FastApp` CR을 받아 `Deployment` · `Service` · `Ingress`를 자동 생성·수정·삭제하는 실습과 로컬 실행 오류를 정리했다.

```plain text
CRD 등록(양식 정의) → Operator 실행(Kopf Watch/RBAC) → CR 생성·수정(fastapp) → Deployment/Service/Ingress 자동 반영 → CR 삭제(@kopf.on.delete 자동 정리) → Operator/CRD 삭제
```

---

## 1. CR · CRD · Operator 개념과 관계

### 1-1. 기본 용어 구분

| 용어 | 비유 | 역할 |
| --- | --- | --- |
| **클러스터(Cluster)** | 회사 건물 전체 | 노드·Pod·네트워크가 모여 돌아가는 전체 공간 |
| **컨트롤 플레인(Control Plane)** | 경영진 · 총괄 본부 | 클러스터 기본 리소스(`Pod`, `Deployment` 등) 전체 관리 |
| **CRD(Custom Resource Definition)** | 빈 신청서 양식 | 새 `kind`, 스키마(타입·필수 값), 출력 컬럼(`additionalPrinterColumns`) 정의 |
| **CR(Custom Resource)** | 작성된 신청서 | CRD 규칙에 맞춰 실제 값을 채워 제출한 YAML 객체 |
| **오퍼레이터(Operator)** | 전담 매니저(자동화 로봇) | CR의 생성·수정·삭제 이벤트를 감시해 실제 리소스 라이프사이클을 관리하는 커스텀 컨트롤러 |

CRD만 등록한다고 리소스가 자동으로 동작하지 않는다. 반드시 뒤에 붙어 CR의 "원하는 상태(Desired State)"와 "현재 상태(Current State)"를 비교·유지하는 컨트롤러(오퍼레이터)가 함께 있어야 한다.

### 1-2. CRD 구성 요소와 예시

- `group`: API 그룹 (예: `example.com`)
- `versions`: API 버전 (`v1`, `v2beta1` 등)과 OpenAPI v3 스키마 검증 규칙
- `kind` / `names`: 리소스 타입, 복수형(`plural`), 단수형(`singular`), 축약형(`shortNames`)
- `scope`: 적용 범위 (`Namespaced` 또는 `Cluster`)

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.example.com
spec:
  group: example.com
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                version:
                  type: string
                storage:
                  type: string
                replicas:
                  type: integer
              required:
                - version
                - storage
  scope: Namespaced
  names:
    plural: databases
    singular: database
    kind: Database
    shortNames:
      - db
```

```yaml
# 위 CRD에 맞춘 CR 예시
apiVersion: example.com/v1
kind: Database
metadata:
  name: mysql-instance
spec:
  version: "5.7"
  storage: "10Gi"
  replicas: 3
```

---

## 2. Kopf 프레임워크와 FastApp Operator 구현

**Kopf(Kubernetes Operator Pythonic Framework)**는 복잡한 Go 언어 대신 파이썬 데코레이터(`@kopf.on.create`, `@kopf.on.update`, `@kopf.on.delete`)로 Watch·재시도·status 기록·이벤트 로깅을 처리할 수 있게 해주는 프레임워크다.

```bash
pip install kopf kubernetes
```

### 2-1. FastApp 스펙 정의 (`FastAppSpec`)

```python
from dataclasses import dataclass

@dataclass
class FastAppSpec:
    image: str         # 컨테이너 이미지
    replicas: int      # 레플리카 수
    port: int          # 서비스 포트
    host: str          # 인그레스 호스트
    ingressClass: str  # 인그레스 클래스
```

### 2-2. Kopf 초기 설정

클러스터 내부 Pod 실행 시에는 `load_incluster_config()`, 로컬 개발 환경에서는 `load_kube_config()`를 불러온다.

```python
import kopf
from kopf import AnnotationsDiffBaseStorage
from kubernetes import client, config
import urllib3

urllib3.disable_warnings()

try:
    config.load_incluster_config()
    print("In-cluster configuration loaded.")
except config.ConfigException:
    config.load_kube_config()
    print("Kubeconfig loaded.")

@kopf.on.startup()
def configure(settings: kopf.OperatorSettings, **_):
    settings.persistence.finalizer = "fastcampus.com/finalizer"
    settings.persistence.diffbase_storage = AnnotationsDiffBaseStorage()
```

### 2-3. Deployment · Service · Ingress 관리 모듈 (`module/create_update.py`)

각 함수는 먼저 `read_*`로 존재 여부를 확인해 있으면 `replace_*`, `404`면 `create_*`를 호출한다.

```python
def create_or_update_deployment(client, api_apps, name, namespace, cr_spec):
    container = client.V1Container(
        name=name,
        image=cr_spec.image,
        ports=[client.V1ContainerPort(container_port=cr_spec.port)],
    )
    pod_template = client.V1PodTemplateSpec(
        metadata=client.V1ObjectMeta(labels={"app": name}),
        spec=client.V1PodSpec(containers=[container]),
    )
    deployment = client.V1Deployment(
        metadata=client.V1ObjectMeta(name=name, namespace=namespace),
        spec=client.V1DeploymentSpec(
            replicas=cr_spec.replicas,
            selector=client.V1LabelSelector(match_labels={"app": name}),
            template=pod_template,
        ),
    )
    try:
        api_apps.read_namespaced_deployment(name=name, namespace=namespace)
        api_apps.replace_namespaced_deployment(namespace=namespace, name=name, body=deployment)
        print(f"Updated Deployment: {name}")
    except client.exceptions.ApiException as e:
        if e.status == 404:
            api_apps.create_namespaced_deployment(namespace=namespace, body=deployment)
            print(f"Created Deployment: {name}")


def create_or_update_service(client, api_core, name, namespace, cr_spec):
    service = client.V1Service(
        metadata=client.V1ObjectMeta(name=name, namespace=namespace),
        spec=client.V1ServiceSpec(
            selector={"app": name},
            ports=[client.V1ServicePort(port=cr_spec.port, target_port=cr_spec.port)],
        ),
    )
    try:
        api_core.read_namespaced_service(name=name, namespace=namespace)
        api_core.replace_namespaced_service(namespace=namespace, name=name, body=service)
        print(f"Updated Service: {name}")
    except client.exceptions.ApiException as e:
        if e.status == 404:
            api_core.create_namespaced_service(namespace=namespace, body=service)
            print(f"Created Service: {name}")


def create_or_update_ingress(client, api_networking, name, namespace, cr_spec):
    ingress_path = client.V1HTTPIngressPath(
        path="/",
        path_type="Prefix",
        backend=client.V1IngressBackend(
            service=client.V1IngressServiceBackend(
                name=name,
                port=client.V1ServiceBackendPort(number=cr_spec.port),
            ),
        ),
    )
    ingress_rule = client.V1IngressRule(
        host=cr_spec.host,
        http=client.V1HTTPIngressRuleValue(paths=[ingress_path]),
    )
    ingress = client.V1Ingress(
        metadata=client.V1ObjectMeta(name=name, namespace=namespace),
        spec=client.V1IngressSpec(
            rules=[ingress_rule],
            ingress_class_name=cr_spec.ingressClass,
        ),
    )
    try:
        api_networking.read_namespaced_ingress(name=name, namespace=namespace)
        api_networking.replace_namespaced_ingress(namespace=namespace, name=name, body=ingress)
        print(f"Updated Ingress: {name}")
    except client.exceptions.ApiException as e:
        if e.status == 404:
            api_networking.create_namespaced_ingress(namespace=namespace, body=ingress)
            print(f"Created Ingress: {name}")
```

### 2-4. CR 이벤트 핸들러 및 실행 (`main.py`)

```python
from module.create_update import (
    create_or_update_deployment,
    create_or_update_service,
    create_or_update_ingress,
)

@kopf.on.create('fastcampus.com', 'v1', 'fastapp')
@kopf.on.update('fastcampus.com', 'v1', 'fastapp')
def create_or_update_handler(spec, name, namespace, status, **kwargs):
    print(f"Processing FastApp: {name}")
    cr_spec = FastAppSpec(**spec)
    namespace = namespace or "default"

    api_apps = client.AppsV1Api()
    api_core = client.CoreV1Api()
    api_networking = client.NetworkingV1Api()

    create_or_update_deployment(client, api_apps, name, namespace, cr_spec)
    create_or_update_service(client, api_core, name, namespace, cr_spec)
    create_or_update_ingress(client, api_networking, name, namespace, cr_spec)

    return {"message": f"Ingress, Service, and Deployment processed in namespace {namespace} for {name}."}


@kopf.on.delete('fastcampus.com', 'v1', 'fastapp')
def delete_handler(name, namespace, **kwargs):
    print(f"Deleting FastApp: {name}")

    api_apps = client.AppsV1Api()
    api_core = client.CoreV1Api()
    api_networking = client.NetworkingV1Api()

    try:
        api_apps.delete_namespaced_deployment(name=name, namespace=namespace)
        api_core.delete_namespaced_service(name=name, namespace=namespace)
        api_networking.delete_namespaced_ingress(name=name, namespace=namespace)
    except client.exceptions.ApiException as e:
        if e.status == 404:
            print(f"Resource not found: {name}")

    return {"message": f"Deleted Ingress, Service, and Deployment in namespace {namespace} for {name}."}


if __name__ == "__main__":
    kopf.run(clusterwide=True)
```

---

## 3. Kubernetes Operator 배포 매니페스트

오퍼레이터가 클러스터 내부에서 실행되며 `Deployment` · `Service` · `Ingress` · `FastApp` CR을 조작할 수 있도록 `ServiceAccount`, `ClusterRole`, `ClusterRoleBinding`을 함께 정의한다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastapp-operator
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: fastapp-operator
  template:
    metadata:
      labels:
        app: fastapp-operator
    spec:
      serviceAccountName: fastapp-operator-sa
      containers:
        - name: fastapp-operator
          image: inerplat/practice-fastapp-operator:v0.0.1
          resources:
            limits:
              memory: "256Mi"
            requests:
              cpu: "200m"
              memory: "256Mi"
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: fastapp-operator-sa
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: fastapp-operator-role
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "namespaces"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: ["fastcampus.com"]
    resources: ["fastapps"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: [""]
    resources: ["events"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apiextensions.k8s.io"]
    resources: ["customresourcedefinitions"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: fastapp-operator-rolebinding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: fastapp-operator-role
subjects:
  - kind: ServiceAccount
    name: fastapp-operator-sa
    namespace: default
```

---

## 4. 실습 리소스 삭제 순서

오퍼레이터가 살아 있는 상태에서 **CR을 먼저 삭제**해야 `@kopf.on.delete` 핸들러가 실행되어 함께 생성된 `Deployment`, `Service`, `Ingress`가 자동으로 정리된다.

```bash
# 1. CR 삭제 (파일 또는 이름으로 삭제)
kubectl delete -f cr.yaml
# 또는 kubectl delete fastapp <생성한-fastapp-이름>

# 2. Operator 및 RBAC 리소스 삭제
kubectl delete -f <operator-manifest.yaml>
# 파일이 없을 경우:
# kubectl delete deployment fastapp-operator -n default
# kubectl delete serviceaccount fastapp-operator-sa -n default
# kubectl delete clusterrolebinding fastapp-operator-rolebinding
# kubectl delete clusterrole fastapp-operator-role

# 3. CRD 삭제
kubectl delete -f crd.yaml
# 또는 kubectl delete crd fastapps.fastcampus.com

# 4. 잔여 리소스 확인
kubectl get fastapp,deploy,svc,ingress
```

---

## 5. 실습 오류와 헷갈린 점

- **CRD는 컬럼만 지정하는가**: 단순 화면 출력 컬럼(`additionalPrinterColumns`)뿐 아니라 새로운 `kind` 이름, `spec` 스키마·타입·필수 값 규칙을 정의한다. 실제 동작은 CRD가 아니라 뒤에서 CR을 감시하는 오퍼레이터(컨트롤러)가 처리한다.
- **Ingress와 `Service(type: LoadBalancer)` 차이**: `LoadBalancer`는 서비스마다 별도 LB를 만들어 비용이 커지지만, `Ingress` + 컨트롤러(예: AWS ALB Controller)는 여러 서비스를 LB 1개로 통합해 도메인·경로(`/api`, `/web`)별로 라우팅한다.
- **`127.0.0.1:58584` 연결 거부 오류**: 로컬 클러스터(`minikube`, Docker Desktop)가 꺼져 있거나 컨텍스트가 잘못 지정된 상태다. `kubectl config current-context`와 `kubectl config get-contexts`로 확인하고 원격 컨텍스트로 전환하거나 로컬 클러스터를 시작한다.
- **VS Code `ModuleNotFoundError: No module named 'kopf'`**: 기본 파이썬으로 실행된 경우다. `Ctrl + Shift + P` → `Python: Select Interpreter`에서 `.venv\Scripts\python.exe`를 선택하거나, PowerShell에서 `.venv\Scripts\activate` 후 실행한다.
- **`kopf run fastapp/main.py` 실행 시 `ModuleNotFoundError: No module named 'fastapp'`**: 현재 경로가 `sys.path`에 포함되지 않은 상태다. PowerShell에서 `$env:PYTHONPATH="."; kopf run fastapp/main.py`로 실행하거나, `main.py`의 임포트를 `from module.create_update import ...`로 수정한다. (VS Code에서 `Ctrl + .`로 자동 임포트할 수 있으며, `create_update.py`를 먼저 저장해야 한다.)
- **`ssh -i /.ssh id_rsa ubuntu@54.116.94.48` 오타**: 슬래시(`/`) 대신 띄어쓰기가 들어가 `id_rsa`를 호스트명으로 오인한 경우다. 현재 폴더가 `~/.ssh`라면 `ssh -i ./id_rsa ubuntu@54.116.94.48`로 실행하고, 권한 오류가 나면 `chmod 400 ./id_rsa`를 먼저 적용한다.

---

## 오늘 배운 것 정리

- **CRD**는 새로운 리소스 `kind`와 스키마를 정의하는 설계도, **CR**은 그 양식을 채운 YAML, **Operator**는 CR을 감시해 실제 리소스를 제어하는 컨트롤러다.
- **클러스터**는 전체 실행 공간, **컨트롤 플레인**은 기본 리소스 총괄, **오퍼레이터**는 특정 앱(예: DB, FastApp)의 라이프사이클을 전담한다.
- **Kopf**를 쓰면 파이썬 데코레이터(`@kopf.on.create`, `@kopf.on.update`, `@kopf.on.delete`)로 Watch·재시도·status 기록을 갖춘 오퍼레이터를 구현할 수 있다.
- `FastApp` 오퍼레이터는 `create_or_update_*` 함수로 `Deployment`, `Service`, `Ingress`를 조회 후 있으면 `replace`, `404`면 `create`한다.
- 클러스터 내부 배포 시 `ServiceAccount` · `ClusterRole` · `ClusterRoleBinding`으로 필요한 리소스 권한을 부여해야 한다.
- 실습 정리 시에는 **CR → Operator/RBAC → CRD** 역순으로 삭제해야 `@kopf.on.delete`가 하위 리소스를 자동 정리한다.
- 로컬에서 `kopf run` 실행 시 `.venv` 활성화와 `PYTHONPATH` 또는 상대 임포트 경로(`from module.create_update import ...`)를 맞춰야 한다.
- `127.0.0.1` 연결 거부 오류는 `kubectl config get-contexts`로 현재 컨텍스트가 꺼진 로컬 클러스터를 가리키는지 먼저 확인한다.

```plain text
CRD 정의(양식) → RBAC + Operator 배포(Kopf) → CR(fastapp) 생성·수정 → 하위 리소스 자동 관리(Deployment/Service/Ingress) → CR 삭제(@kopf.on.delete) → Operator · CRD 정리
```
