# Kubernetes 18. NetworkPolicy를 통한 네트워크 보안 정책 설정

## [TIL] 오늘 한 일을 한 문장으로 요약하기

Kubernetes에서 동적인 Pod IP 대신 레이블과 **네임스페이스(Namespace)** 기준으로 트래픽을 제어하는 **네트워크 정책(NetworkPolicy)**의 구조와 화이트리스트(Whitelist) 동작 방식을 정리하고, `default-deny-all`과 `allow-nginx-access` 정책을 적용·검증한 뒤 네임스페이스 단위로 정리하는 과정을 실습했다.

```plain text
테스트 네임스페이스 생성 → nginx 배포 → 정책 적용 전 전체 허용(ANY OPEN) 확인 → default-deny-all 적용 → allow-nginx-access 허용 규칙 추가 → 일회용 busybox 파드로 허용/차단 검증 → 네임스페이스 삭제
```

---

## 1. NetworkPolicy가 필요한 이유와 특징

전통적인 IP 기반 방화벽 규칙은 아래 이유 때문에 Kubernetes 환경에 그대로 적용하기 어렵다.

- **동적인 Pod IP 할당**: Pod가 재시작되거나 재스케줄링될 때마다 IP가 바뀐다.
- **노드 간 통신의 추상화**: **CNI(Container Network Interface)**가 노드 간 통신을 추상화해 기존 네트워크 레벨만으로는 세밀한 제어가 어렵다.
- **동적 스케일링**: 자동 확장/축소로 새 Pod가 다른 노드에 수시로 생성된다.

### 주요 특징

- **화이트리스트(Whitelist)** 방식의 허용 정책이다.
- Pod 레벨에서 네트워크 트래픽을 제어하고, 네임스페이스 기반 격리를 지원한다.
- IP 블록(`ipBlock`), Pod 레이블(`podSelector`), 네임스페이스 레이블(`namespaceSelector`) 조합으로 세밀하게 제어한다.
- **기본 동작**: 어떤 NetworkPolicy도 없으면 모든 통신이 허용(`ANY OPEN`)되지만, 특정 Pod를 대상으로 NetworkPolicy가 하나라도 적용되면 **명시적으로 허용한 트래픽만 통과**한다.

---

## 2. NetworkPolicy 구성 요소와 주의사항

| 필드 | 역할 |
| --- | --- |
| `podSelector` | 정책을 적용할 대상 Pod를 선택한다. `{}`로 비워두면 해당 네임스페이스의 모든 Pod에 적용된다. |
| `policyTypes` | `Ingress`(들어오는 트래픽) 또는 `Egress`(나가는 트래픽) 정책 유형을 지정한다. |
| `ingress` | 들어오는 트래픽의 허용 규칙 (`from`: `podSelector`/`namespaceSelector`/`ipBlock`, `ports`: 포트·프로토콜) |
| `egress` | 나가는 트래픽의 허용 규칙 (`to`: 목적지, `ports`: 포트·프로토콜) |

### 주의사항

- **정책 결합 방식**: 동일한 Pod에 여러 NetworkPolicy가 적용되면 모든 허용 규칙이 **`OR` 조건**으로 결합된다.
- **네임스페이스 범위**: NetworkPolicy는 항상 네임스페이스 단위로 적용된다. 다른 네임스페이스 Pod와 통신하려면 명시적 규칙이 필요하다.
- **CNI 지원 여부**: NetworkPolicy는 CNI 구현체가 지원해야 동작한다. EKS VPC CNI(활성화 시), **Cilium**, **Calico** 등이 지원한다.
- **시각화 도구**: Isovalent의 [NetworkPolicy Editor](https://editor.networkpolicy.io/)를 사용하면 GUI로 정책을 설계할 수 있다.

---

## 3. 실습 환경 구성

테스트용 네임스페이스(`network-policy-test`)를 만들고 `nginx` Deployment(`replicas: 2`)와 Service를 배포한다.

```bash
kubectl create namespace network-policy-test
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: network-policy-test
spec:
  selector:
    matchLabels:
      app: nginx
  replicas: 2
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx
  namespace: network-policy-test
spec:
  ports:
    - port: 80
      protocol: TCP
      targetPort: 80
  selector:
    app: nginx
```

---

## 4. NetworkPolicy 적용 및 검증

### 4-1. 정책 적용 전 통신 확인 (ANY OPEN)

정책이 없는 상태에서는 레이블 유무와 관계없이 두 요청 모두 성공한다.

```bash
# 허용 대상 테스트 Pod (access=allowed 레이블)
kubectl run -n network-policy-test test-allowed \
  --image=busybox --labels="access=allowed" --rm -i --restart=Never \
  -- wget -O- http://nginx

# 거부 대상 테스트 Pod (레이블 없음)
kubectl run -n network-policy-test test-denied \
  --image=busybox --rm -i --restart=Never \
  -- wget -O- http://nginx
```

### 4-2. 기본 전체 차단 정책 (`default-deny-all`)

`podSelector: {}`와 `policyTypes: [Ingress]`만 두고 `ingress` 허용 규칙을 비워두면, 해당 네임스페이스 내 모든 Pod로 들어오는 `Ingress` 트래픽이 차단된다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: network-policy-test
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

### 4-3. 특정 레이블 Pod만 허용 (`allow-nginx-access`)

`access=allowed` 레이블을 가진 Pod에서 오는 `TCP 80` 포트 트래픽만 허용한다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-nginx-access
  namespace: network-policy-test
spec:
  podSelector: {}
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              access: allowed
      ports:
        - protocol: TCP
          port: 80
```

### 4-4. 정책 적용 후 재검증

동일한 두 `kubectl run` 명령어를 다시 실행하면 결과가 나뉜다.

- `test-allowed` (`--labels="access=allowed"`): `nginx` 응답 HTML이 정상 출력된다.
- `test-denied` (레이블 없음): 방화벽에 막혀 연결 실패(타임아웃 등)가 발생한다.

---

## 5. 실습 리소스 정리

테스트에 사용한 `test-allowed`, `test-denied` 파드는 `--rm` 옵션으로 자동 삭제되었다. 나머지 리소스는 네임스페이스 자체를 삭제하면 한 번에 정리된다.

```bash
kubectl delete namespace network-policy-test
kubectl get ns
```

함께 삭제되는 리소스:

- `nginx` Deployment 및 하위 Pod `2`개
- `nginx` Service
- `default-deny-all` NetworkPolicy
- `allow-nginx-access` NetworkPolicy

---

## 6. 헷갈린 점

- **`kubectl run ... --rm -i --restart=Never -- wget -O- http://nginx` 명령어 의미**: 임시 `busybox` 파드를 한 번 띄워 `http://nginx`로 접속 결과를 터미널에 출력한 뒤(`-i`), 재시작 없이(`--restart=Never`) 즉시 자동 삭제(`--rm`)하는 일회용 테스트 명령어다.
- **`default-deny-all`이 있는데 `allow-nginx-access`가 어떻게 동작하는가**: 같은 Pod에 여러 NetworkPolicy가 적용되면 **`OR` 조건**으로 결합된다. 따라서 `default-deny-all`로 기본을 막아둔 상태에서 `allow-nginx-access`의 조건(`access=allowed`, TCP `80`)을 만족하는 트래픽만 예외적으로 허용된다.
- **`kubectl delete namespace`로 Deployment까지 전부 지워지는 이유**: 네임스페이스는 리소스를 묶는 격리 공간(폴더)이므로, 네임스페이스를 삭제하면 그 안에 속한 Deployment, Service, NetworkPolicy가 모두 함께 삭제된다. (`default` 네임스페이스에서 진행한 HPA/VPA 실습은 별도 네임스페이스를 만들지 않아 리소스를 개별 삭제했다.)

---

## 오늘 배운 것 정리

- Kubernetes 환경은 Pod IP가 수시로 바뀌므로 IP 기반 방화벽 대신 **레이블과 네임스페이스 기반의 NetworkPolicy**로 통신을 제어한다.
- NetworkPolicy는 **화이트리스트** 방식이며, 정책이 전혀 없으면 `ANY OPEN`, 하나라도 적용되면 명시적으로 허용한 트래픽만 통과한다.
- 동일 Pod에 여러 NetworkPolicy가 적용되면 허용 규칙이 **`OR` 조건**으로 합쳐진다.
- `default-deny-all`은 `podSelector: {}`와 `policyTypes: [Ingress]`로 네임스페이스 내 모든 인바운드 트래픽을 차단한다.
- `NetworkPolicy`는 사용하는 **CNI**(Cilium, Calico, EKS VPC CNI 등)가 해당 기능을 지원해야 실제로 적용된다.
- `kubectl run --rm -i --restart=Never` 조합은 접속 검증용 일회용 Pod를 실행하고 자동 정리할 때 유용하다.
- 실습 전용 네임스페이스를 만들어 두면 종료 시 `kubectl delete namespace <이름>` 한 줄로 하위 리소스를 깔끔하게 삭제할 수 있다.

```plain text
ANY OPEN(정책 없음) → default-deny-all(전체 Ingress 차단) → allow-nginx-access(OR 결합: access=allowed, TCP 80 허용) → busybox 일회용 검증 → 네임스페이스 삭제
```
