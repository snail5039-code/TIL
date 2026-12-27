# Kubernetes 19. Dynamic Admission Controller와 Webhook 보안·정책 관리

## [TIL] 오늘 한 일을 한 문장으로 요약하기

Kubernetes API 서버(`kube-apiserver`)가 요청을 처리하는 과정에서 **동적 어드미션 컨트롤러(Dynamic Admission Controller)**가 `AdmissionReview` 객체를 웹훅 서버로 전송해 리소스를 검증·수정하는 구조를 정리하고, Self-Signed TLS 인증서, FastAPI 기반 **Validating Webhook**과 **Mutating Webhook** 구현 및 `~/.kube/config`의 `ca.crt` 누락 오류 복구 과정을 정리했다.

```plain text
kubectl apply 요청 → kube-apiserver(인증·인가) → Mutating Webhook(/mutate, JSONPatch 수정) → Validating Webhook(/validate, 허용/거부) → etcd 저장 및 Pod 생성
```

---

## 1. Dynamic Admission Controller와 동작 방식

**어드미션 컨트롤러(Admission Controller)**는 `kube-apiserver`로 들어오는 요청을 가로채 객체를 수정하거나 유효성을 검사하는 플러그인이다. **동적 어드미션 컨트롤러(Dynamic Admission Controller)**는 클러스터 관리자가 외부 웹훅(Webhook) 서버를 작성해 `ValidatingWebhookConfiguration` 또는 `MutatingWebhookConfiguration`으로 연결하는 방식이다.

1. `kube-apiserver`가 검증/수정이 필요한 리소스 정보(`uid`, 객체 스펙, 사용자 정보 등)를 담은 **`AdmissionReview`** 객체를 웹훅 서버로 전송한다.
2. 웹훅 서버가 자체 로직으로 요청을 검증하거나 수정 패치(`JSONPatch`)를 만든다.
3. 웹훅 서버가 `AdmissionReview` 응답을 반환한다.
   - `allowed`: 요청 허용 여부 (`true`/`false`)
   - `patch` / `patchType`: 리소스 수정 사항 (`Mutating` 웹훅에서 사용)
   - `status`: 거부 사유 메시지 등의 상태 정보

| 구분 | `ValidatingWebhookConfiguration` | `MutatingWebhookConfiguration` |
| --- | --- | --- |
| 역할 | 리소스 유효성 검사 (통과/거부만 결정) | 리소스 내용 자동 수정(기본값 삽입·값 변경) |
| 실행 순서 | `Mutating` 이후 실행 | `Validating` 이전 실행 |
| 핵심 응답 필드 | `allowed`, `status` | `allowed`, `patchType: "JSONPatch"`, `patch` |

---

## 2. Self-Signed 인증서 및 TLS Secret 생성

`kube-apiserver`와 웹훅 서버 간 통신은 중간자 공격(Man-in-the-Middle Attack) 방지를 위해 **HTTPS 통신만 지원**한다. 실습에서는 Self-Signed 인증서를 만들어 Kubernetes `Secret`으로 등록한다.

```bash
# 1. 개인키 생성
openssl genrsa -out webhook-server-tls.key 2048

# 2. CSR(Certificate Signing Request) 생성
openssl req -new -key webhook-server-tls.key -out webhook-server-tls.csr \
  -subj "/CN=practice-webhook.default.svc" \
  -addext "subjectAltName = DNS:practice-webhook.default.svc"

# 3. Self-signed 인증서 생성
openssl x509 -req -in webhook-server-tls.csr \
  -signkey webhook-server-tls.key \
  -out webhook-server-tls.crt \
  -days 365 \
  -extfile <(printf "subjectAltName=DNS:practice-webhook.default.svc")

# 4. Kubernetes TLS Secret 생성
kubectl create secret tls webhook-server-tls \
  --cert=webhook-server-tls.crt \
  --key=webhook-server-tls.key \
  -n default

# 5. Webhook 설정에 넣을 CA Bundle 추출
export CA_BUNDLE=$(kubectl get secret webhook-server-tls -o jsonpath='{.data.tls\.crt}' | tr -d '\n')
echo $CA_BUNDLE
```

---

## 3. Validating Webhook 구현 및 검증

`production` 네임스페이스에서 Pod를 생성할 때 다음 3가지 보안 규칙을 검사해 위반 시 생성을 거부한다.

1. `securityContext.privileged: true` 사용 금지
2. 이미지 `:latest` 태그 사용 금지
3. `resources` 설정 필수

### 3-1. 데이터 모델 (`model.py`)

```python
from typing import Optional, Dict, Any
from dataclasses import dataclass, asdict

@dataclass
class Container:
    image: str
    security_context: Optional[Dict[str, Any]]
    resources: Optional[Dict[str, Any]]

@dataclass
class AdmissionRequest:
    uid: str
    object: Dict[str, Any]
    namespace: str

@dataclass
class AdmissionResponse:
    uid: str
    allowed: bool
    patchType: str = None
    patch: str = None
    status: Optional[Dict[str, str]] = None

@dataclass
class AdmissionReview:
    apiVersion: str = "admission.k8s.io/v1"
    kind: str = "AdmissionReview"
    response: Optional[AdmissionResponse] = None

    def to_dict(self):
        return asdict(self)
```

### 3-2. 웹훅 서버 (`app.py`, `/validate`)

```python
from model import *
from fastapi import FastAPI, Request
import uvicorn
import ssl
import base64
import json

app = FastAPI()

def validate_pod(pod: Dict[str, Any], namespace: str) -> tuple[bool, str]:
    if namespace == 'production':
        for container in pod['spec']['containers']:
            if container.get('securityContext', {}).get('privileged', False):
                return False, "프로덕션 환경에서는 privileged 컨테이너를 사용할 수 없습니다"
            if ':latest' in container['image']:
                return False, "프로덕션 환경에서는 latest 태그를 사용할 수 없습니다"
            if 'resources' not in container:
                return False, "프로덕션 환경에서는 리소스 제한을 반드시 설정해야 합니다"
    return True, ""

@app.post("/validate")
async def validate(request: Request):
    admission_review = await request.json()
    try:
        admission_request = AdmissionRequest(
            uid=admission_review['request']['uid'],
            object=admission_review['request']['object'],
            namespace=admission_review['request']['namespace']
        )
        is_valid, message = validate_pod(admission_request.object, admission_request.namespace)
        response = AdmissionResponse(
            uid=admission_request.uid,
            allowed=is_valid,
            status={'message': message} if not is_valid else None
        )
        return AdmissionReview(response=response).to_dict()
    except Exception as e:
        response = AdmissionResponse(
            uid=admission_review['request']['uid'],
            allowed=False,
            status={'message': f"검증 중 오류 발생: {str(e)}"}
        )
        return AdmissionReview(response=response).to_dict()

if __name__ == "__main__":
    ssl_context = ssl.create_default_context(ssl.Purpose.CLIENT_AUTH)
    ssl_context.load_cert_chain(certfile="/certs/tls.crt", keyfile="/certs/tls.key")
    uvicorn.run(
        app,
        host="0.0.0.0",
        port=8443,
        ssl_certfile="/certs/tls.crt",
        ssl_keyfile="/certs/tls.key"
    )
```

### 3-3. Dockerfile 및 웹훅 서버 배포

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN pip install --no-cache-dir fastapi uvicorn python-multipart pydantic

COPY model.py .
COPY app.py .

EXPOSE 8443

CMD ["python", "app.py"]
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: practice-webhook
  labels:
    app: practice-webhook
spec:
  replicas: 2
  selector:
    matchLabels:
      app: practice-webhook
  template:
    metadata:
      labels:
        app: practice-webhook
    spec:
      containers:
        - name: webhook-server
          image: inerplat/practice-webhook:v0.0.1
          ports:
            - containerPort: 8443
          volumeMounts:
            - name: webhook-tls
              mountPath: "/certs"
              readOnly: true
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
      volumes:
        - name: webhook-tls
          secret:
            secretName: webhook-server-tls
---
apiVersion: v1
kind: Service
metadata:
  name: practice-webhook
spec:
  selector:
    app: practice-webhook
  ports:
    - port: 443
      targetPort: 8443
```

### 3-4. ValidatingWebhookConfiguration 등록 및 테스트

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: practice-webhook
webhooks:
  - name: practice-webhook.default.svc.cluster.local
    admissionReviewVersions: ["v1"]
    sideEffects: None
    failurePolicy: Fail
    clientConfig:
      service:
        name: practice-webhook
        namespace: default
        path: "/validate"
      caBundle: ${CA_BUNDLE}
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["pods"]
        scope: "Namespaced"
```

```yaml
# 테스트 Pod (production에서 nginx:latest 사용 시 거부 확인)
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
  namespace: production
spec:
  containers:
    - name: nginx
      image: nginx:latest
      resources:
        limits:
          memory: "128Mi"
          cpu: "500m"
```

---

## 4. Mutating Webhook 구현 및 검증

Pod 생성 시 컨테이너 `resources.limits.memory`가 `2Gi`를 초과하면 강제로 `2Gi`로 수정하고, `requests.memory`도 `2Gi`를 초과하면 동일하게 `2Gi`로 낮춘다.

### 4-1. `/mutate` 엔드포인트 코드

```python
def create_memory_patch(pod: Dict[str, Any]) -> str:
    patches = []

    for i, container in enumerate(pod['spec']['containers']):
        resources = container.get('resources', {})
        limits = resources.get('limits', {})
        requests = resources.get('requests', {})

        memory_limit = limits.get('memory', '0')
        memory_request = requests.get('memory', '0')

        limit_value = int(memory_limit.rstrip('Gi')) if memory_limit.endswith('Gi') else 0
        request_value = int(memory_request.rstrip('Gi')) if memory_request.endswith('Gi') else 0

        if limit_value > 2:
            patches.append({
                "op": "replace",
                "path": f"/spec/containers/{i}/resources/limits/memory",
                "value": "2Gi"
            })
            if request_value > 2:
                patches.append({
                    "op": "replace",
                    "path": f"/spec/containers/{i}/resources/requests/memory",
                    "value": "2Gi"
                })

    return base64.b64encode(json.dumps(patches).encode()).decode()

@app.post("/mutate")
async def mutate(request: Request):
    admission_review = await request.json()
    try:
        admission_request = AdmissionRequest(
            uid=admission_review['request']['uid'],
            object=admission_review['request']['object'],
            namespace=admission_review['request']['namespace']
        )
        patch = create_memory_patch(admission_request.object)
        response = AdmissionResponse(
            uid=admission_request.uid,
            allowed=True,
            patchType="JSONPatch",
            patch=patch
        )
        return AdmissionReview(response=response).to_dict()
    except Exception as e:
        response = AdmissionResponse(
            uid=admission_review['request']['uid'],
            allowed=False,
            status={'message': f"변경 중 오류 발생: {str(e)}"}
        )
        return AdmissionReview(response=response).to_dict()
```

### 4-2. MutatingWebhookConfiguration 등록 및 필드 설명

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: practice-mutate-webhook
webhooks:
  - name: practice-mutate-webhook.default.svc.cluster.local
    admissionReviewVersions: ["v1"]
    sideEffects: None
    failurePolicy: Fail
    clientConfig:
      service:
        name: practice-webhook
        namespace: default
        path: "/mutate"
      caBundle: ${CA_BUNDLE}
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["pods"]
        scope: "Namespaced"
```

- `rules`: `CREATE` 시점의 `pods` 리소스에만 개입한다.
- `clientConfig.service`: `default` 네임스페이스 `practice-webhook` 서비스의 `/mutate` 경로로 요청을 보낸다.
- `caBundle`: `${CA_BUNDLE}` 자리에 Base64 인코딩된 CA 인증서를 넣어 HTTPS 신뢰를 검증한다.
- `failurePolicy: Fail`: 웹훅 서버 장애 시 Pod 생성을 거부한다. (`Ignore`이면 오류를 무시하고 그대로 생성한다.)

### 4-3. 테스트 및 결과 확인

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: memory-test-pod
  namespace: production
spec:
  containers:
    - name: nginx
      image: nginx:1.19
      resources:
        limits:
          memory: "4Gi"
          cpu: "500m"
        requests:
          memory: "3Gi"
          cpu: "200m"
```

```bash
kubectl get pod memory-test-pod -n production -o jsonpath='{.spec.containers[0].resources}'
```

배포 후 `limits.memory`와 `requests.memory`가 모두 `2Gi`로 자동 수정된다.

---

## 5. 실습 리소스 정리

```bash
kubectl delete pod -n production memory-test-pod test-pod
kubectl delete deployment practice-webhook
kubectl delete service practice-webhook
kubectl delete ValidatingWebhookConfiguration practice-webhook
kubectl delete MutatingWebhookConfiguration practice-mutate-webhook
kubectl delete secret webhook-server-tls
```

---

## 6. 실습 오류와 헷갈린 점

- **`kubectl` 접속 시 `ca.crt` 파일 없음 오류**: `~/.kube/config`의 `practice-cluster`가 윈도우 임시 폴더 상대 경로(`..\AppData\Local\Temp\ca.crt`)를 가리키는데, 재부팅이나 임시 파일 정리로 해당 파일이 삭제되어 발생한 오류다.
  - **임시 우회**: `kubectl config set-cluster practice-cluster --insecure-skip-tls-verify=true`와 `kubectl config unset clusters.practice-cluster.certificate-authority`를 실행한다. 이때 HTTPS 암호화와 사용자 인증은 유지되지만 **서버 진위 검증만 생략**된다.
  - **정석 복구 (`--embed-certs=true`)**: `control-plane-1` SSH 세션에서 원본 인증서를 복사해 홈 폴더에 저장한 뒤 config 내부에 Base64로 직접 내장한다.

```bash
# 1. control-plane-1에서 원본 ca.crt 출력
sudo cat /etc/kubernetes/pki/ca.crt

# 2. 로컬 PC에서 안전한 경로에 저장 (~/.kube/practice-ca.crt)
# 3. config에 등록 및 내장
kubectl config set-cluster practice-cluster \
  --certificate-authority="C:\Users\snail\.kube\practice-ca.crt" \
  --embed-certs=true

kubectl get nodes
```

- **오류 발생 시 수정 대상 혼동**: `ca.crt` 오류는 클러스터에 배포할 `practice-webhook` YAML이 아니라 로컬 PC의 `kubectl` 접속 설정 파일(`~/.kube/config`)이 원인이다.
- **YAML 들여쓰기 주의**: 강의 원본 매니페스트에서 `- name`, `- containerPort`, `- port` 등 리스트 항목의 들여쓰기가 어긋나 있으므로 적용 전 스페이스 `2`칸 단위로 맞춰야 한다.

---

## 오늘 배운 것 정리

- **Dynamic Admission Controller**는 `kube-apiserver`로 들어오는 요청을 웹훅 서버로 보내 검증(`Validating`)하거나 수정(`Mutating`)한다.
- 웹훅 통신은 반드시 HTTPS를 사용하므로 Self-Signed 인증서와 `tls` Secret, `caBundle` 설정이 필요하다.
- `Validating` 웹훅은 `allowed`와 `status`로 통과/거부만 결정하고, `Mutating` 웹훅은 `patchType: "JSONPatch"`와 Base64 인코딩된 `patch`로 스펙을 자동 수정한다.
- `failurePolicy: Fail`은 웹훅 장애 시 리소스 생성을 차단해 보안 정책 우회를 막는다.
- `~/.kube/config`에 임시 폴더(`Temp`)나 상대 경로의 `ca.crt`를 지정하면 파일 삭제 시 접속 오류가 난다.
- 원본 `ca.crt`를 `--embed-certs=true` 옵션으로 `kubeconfig`에 내장하면 파일이 지워져도 안정적으로 서버 인증서 검증을 유지할 수 있다.
- 실습 종료 후 `ValidatingWebhookConfiguration`과 `MutatingWebhookConfiguration`까지 함께 삭제해야 이후 `CREATE pod` 요청이 막히지 않는다.

```plain text
OpenSSL 인증서/Secret 생성 → Webhook 서버 배포(HTTPS 8443) → WebhookConfiguration(caBundle/rules/failurePolicy) 등록 → CREATE pod 가로채기(/mutate → /validate) → 리소스 정리
```
