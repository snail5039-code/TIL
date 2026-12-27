# Kubernetes 13. AWS ALB Controller와 Ingress 설정

## [TIL] 오늘 한 일을 한 문장으로 요약하기

Kubernetes의 `Ingress` 규칙을 해석해 AWS **애플리케이션 로드밸런서(ALB)**를 자동 생성·관리하는 **AWS Load Balancer Controller**의 트래픽 전달 모드(`instance` vs `ip`), 서브넷 자동 검색 태그, Helm 설치, `Pod Identity` 권한 연결, `IngressGroup` 기반 비용 절감 구조를 정리했다.

```plain text
External Client → AWS ALB (L7) → Target Group / Listener / Rule → [ip 모드: Pod IP 직접 전달 | instance 모드: NodePort 경유] → Pod
```

---

## 1. Ingress와 AWS Load Balancer Controller

`Ingress`는 도메인이나 URL 경로(`/api`, `/web`)에 따라 어느 `Service`로 보낼지 적어 둔 규칙표(YAML)일 뿐, 스스로 외부 트래픽을 받지 못한다. **AWS Load Balancer Controller**가 이 `Ingress`를 해석해 AWS에 실제 **ALB(Application Load Balancer)**, **Target Group**, **Listener**, **Rule**을 자동으로 생성·재조정한다.

### 1-1. Service(`LoadBalancer`) vs Ingress + AWS LB Controller

| 구분 | Service (`type: LoadBalancer`) | Ingress + AWS LB Controller |
| --- | --- | --- |
| 생성되는 AWS 장비 | NLB (또는 구버전 CLB) — L4 | ALB — L7 (HTTP/HTTPS) |
| 서비스 10개 기준 개수 | 로드밸런서 10개 생성 (비용 증가) | ALB 1개 통합 생성 (비용 절감) |
| 라우팅 기준 | IP 주소, 포트 번호 | URL 경로, 도메인, HTTP 헤더 |

### 1-2. ALB와 NLB 비교

| 구분 | ALB (Application Load Balancer) | NLB (Network Load Balancer) |
| --- | --- | --- |
| 동작 계층 | L7 (HTTP / HTTPS) | L4 (TCP / UDP / TLS) |
| 고정 IP (EIP) | 기본 미지원 (도메인 접속) | 지원 (외부 방화벽 화이트리스트 유리) |
| 성능 / 특징 | 경로·도메인·헤더 기반 유연한 분기 | 초고속·초저지연 대규모 트래픽 처리 |
| 주요 조합 | `Ingress` + AWS LB Controller | `Service(LoadBalancer)` + AWS LB Controller |

---

## 2. 트래픽 전달 모드: Instance 모드 vs IP 모드

컨트롤러는 ALB에서 Pod로 트래픽을 전달할 때 두 가지 타깃 모드(`alb.ingress.kubernetes.io/target-type`)를 지원한다.

- **Instance 모드 (`instance`)**: `ALB → 노드의 NodePort → Pod` 순서로 전달한다. `Ingress`가 참조하는 `Service`가 `NodePort` 타입이거나 `NodePort`를 통해 접근 가능해야 한다.
- **IP 모드 (`ip`)**: ALB가 **Pod IP로 직접** 트래픽을 전달한다. Amazon VPC CNI처럼 Pod에 VPC 내에서 직접 접근 가능한 IP를 부여해야 하며, 중간 홉이 줄어 네트워크 지연(Latency)과 오버헤드가 감소한다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ip
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - pathType: Prefix
            path: /ip
            backend:
              service:
                name: nginx-ip
                port:
                  number: 80
```

참고 문서:
- [kubernetes-sigs/aws-load-balancer-controller](https://github.com/kubernetes-sigs/aws-load-balancer-controller)
- [AWS Load Balancer Controller Ingress Annotations](https://kubernetes-sigs.github.io/aws-load-balancer-controller/v2.2/guide/ingress/annotations/)

---

## 3. 컨트롤러 구성 시 중요 사항

### 3-1. Subnet Auto Discovery (서브넷 자동 검색)

ALB는 **최소 2개 이상의 가용영역(AZ)**에 걸친 서브넷이 필요하며, 각 가용영역에서 사전순 첫 번째 서브넷을 선택한다. 자동 검색을 위해 서브넷에 아래 태그가 있어야 한다.

- **퍼블릭 서브넷**: `kubernetes.io/role/elb=1`
- **프라이빗 서브넷**: `kubernetes.io/role/internal-elb=1`
- **공통 태그**: `kubernetes.io/cluster/${cluster-name}=owned` 또는 `shared`

### 3-2. Helm으로 컨트롤러 수동 설치

AWS Load Balancer Controller는 EKS 기본 Add-on으로 제공되지 않으므로 Helm Chart로 직접 설치한다.

```bash
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  --set clusterName=dev-cacoabank-cluster \
  -n kube-system \
  --set serviceAccount.create=true \
  --set replicaCount=1 \
  --version 1.10.1
```

- `helm repo add`: AWS 공식 Helm 저장소(`eks`)를 등록한다.
- `--set clusterName=...`: 관리 대상 EKS 클러스터 이름을 지정한다.
- `-n kube-system`: 시스템 네임스페이스에 설치한다.
- `--set serviceAccount.create=true`: 컨트롤러가 사용할 ServiceAccount를 자동 생성한다.
- `--set replicaCount=1`: 실습 비용/리소스 절약을 위해 파드 1개만 실행한다.
- `--version 1.10.1`: 차트 버전을 고정한다.

설치 상태 확인:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller
```

### 3-3. IAM 권한 부여 (EKS Pod Identity 권장)

컨트롤러 Pod가 AWS API로 ALB와 Target Group을 생성·삭제하려면 IAM 권한이 필요하다([iam_policy.json](https://github.com/kubernetes-sigs/aws-load-balancer-controller/blob/main/docs/install/iam_policy.json)).

| 구분 | IRSA (기존 방식) | EKS Pod Identity (최신 방식) |
| --- | --- | --- |
| 핵심 원리 | OIDC Provider 인증서 연동 | `eks-pod-identity-agent` 애드온 자동 처리 |
| 신뢰 정책(Trust Policy) | 클러스터 ID·OIDC URL·네임스페이스·SA 명시 | `pods.eks.amazonaws.com` 단일 지정 |
| 확장성 | 클러스터 추가 시 신뢰 정책 수정 필요 | 하나의 IAM Role을 여러 클러스터에서 재사용 |

동작 순서: `eks-pod-identity-agent` 애드온 설치 → `ServiceAccount`와 IAM Role 연결(Association) → Pod 실행 시 임시 보안 자격 증명 자동 주입.

### 3-4. Namespace Scope와 `IngressGroup` 비용 절감

`Ingress`는 **네임스페이스(Namespace) 범위 리소스**이므로 기본적으로 같은 네임스페이스의 `Service`만 참조하며, 여러 네임스페이스에 `Ingress`를 배포하면 ALB가 중복 생성되어 시간당 과금이 늘어난다.

모든 대상 `Ingress`에 동일한 그룹 어노테이션을 지정하면 네임스페이스를 분리하면서도 **ALB 1개**로 통합할 수 있다.

```yaml
alb.ingress.kubernetes.io/group.name: myapp
```

---

## 4. EKS 관련 Mutating Webhook 3종

k9s 등에서 보이는 아래 3개는 리소스 생성·수정 시 자동으로 검증 및 설정 주입을 수행하는 **변이 웹훅(Mutating Webhook)**이다.

- **`aws-load-balancer-webhook`**: `Ingress`나 `Service(LoadBalancer)` 생성·수정 시 설정을 검증하고 기본값을 채운다.
- **`pod-identity-webhook`**: IAM 권한이 연결된 `ServiceAccount`를 사용하는 Pod에 임시 자격 증명 볼륨과 환경 변수를 자동 주입한다.
- **`vpc-resource-mutating-webhook`**: VPC CNI / 보안 그룹(Security Group for Pods) 사용 시 필요한 네트워크 리소스 요청 정보(`vpc.amazonaws.com/pod-eni` 등)를 자동으로 추가한다.

---

## 5. 헷갈린 점

- **Ingress와 LoadBalancer의 관계**: `Ingress` 자체는 규칙표일 뿐 트래픽을 직접 받지 못한다. 실제 AWS ALB를 만들고 라우팅 규칙을 적용하는 주체가 `AWS Load Balancer Controller`다.
- **비용 차이**: `type: LoadBalancer`만 쓰면 서비스 개수만큼 NLB/CLB가 생성되지만, `Ingress`와 `group.name` 어노테이션을 쓰면 여러 네임스페이스의 서비스를 ALB 1개로 묶어 비용을 줄일 수 있다.
- **클러스터 삭제 후 `helm install`**: `helm repo add`는 로컬에 저장소만 등록하므로 실행되지만, `helm install`은 실제 EKS 클러스터가 떠 있어야 동작한다. 이미 `terraform destroy`로 네트워크와 클러스터를 지웠다면 개념 확인만 하고 넘어가는 것이 비용상 유리하다.

---

## 오늘 배운 것 정리

- AWS Load Balancer Controller는 `Ingress` YAML을 해석해 ALB, Target Group, Listener, Rule을 자동 구성한다.
- 트래픽 전달 모드는 `instance`(NodePort 경유)와 `ip`(Pod IP 직접 전달) 두 가지를 지원한다.
- ALB 자동 서브넷 검색을 위해 최소 2개 AZ 서브넷에 `elb`/`internal-elb` 및 `cluster` 태그가 필요하다.
- 컨트롤러는 EKS Add-on이 아니므로 Helm으로 수동 설치하고, `Pod Identity`로 IAM 권한을 부여하는 것이 권장된다.
- `Ingress`는 Namespace 범위 리소스이며, `alb.ingress.kubernetes.io/group.name`으로 여러 네임스페이스를 ALB 1개로 통합할 수 있다.
- `aws-load-balancer-webhook`, `pod-identity-webhook`, `vpc-resource-mutating-webhook`은 각각 LB 검증, IAM 자격 증명 주입, Pod 네트워크 리소스 설정을 자동화한다.

```plain text
Helm 설치 + Pod Identity 권한 부여 → Ingress(group.name, target-type) 배포 → ALB 자동 생성(2개 이상 AZ 서브넷) → Pod IP 또는 NodePort로 트래픽 전달
```
