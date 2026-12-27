# Kubernetes 12. Kubernetes Service 오브젝트와 로드밸런서

## [TIL] 오늘 한 일을 한 문장으로 요약하기

Kubernetes에서 IP가 수시로 바뀌는 Pod 집합에 고정 엔드포인트를 제공하는 **서비스(Service)** 오브젝트의 타입(`ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName`)과 `kube-proxy` 기반 `iptables` DNAT 동작 원리, AWS 환경의 로드밸런서(CLB/NLB) 및 컨트롤러 연동, 그리고 `terraform destroy` 역순 삭제 규칙을 정리했다.

```plain text
External Client → LoadBalancer(CLB/NLB) → NodePort(30000~32767) → iptables(DNAT) → ClusterIP → Pod
```

---

## 1. Service 오브젝트 타입별 특징

Kubernetes에서 **노드(Node)**는 애플리케이션이 실행되는 서버이고, **파드(Pod)**는 언제든 생성·삭제·재시작되며 IP가 바뀌는 실행 단위다. **서비스(Service)**는 이렇게 IP가 바뀌는 Pod 집합을 레이블 셀렉터(Label Selector)로 묶어 단일 고정 네트워크 엔드포인트(가상 IP 및 DNS)를 제공한다.

| 타입 | 노출 범위 | 핵심 특징 | 주요 사용 예시 |
| --- | --- | --- | --- |
| `ClusterIP` (기본값) | 클러스터 내부 | 내부 전용 가상 IP 할당, 외부 직접 접근 불가, CoreDNS(`my-service.my-namespace.svc.cluster.local`)로 접근 | 내부 API, DB, 내부용 서버 |
| `NodePort` | 모든 노드 특정 포트 | 모든 노드의 `30000~32767` 범위 포트를 개방하며 `ClusterIP`를 자동 생성, 포트 관리 및 보안 부담 증가 | 간단한 테스트, PoC 환경 |
| `LoadBalancer` | 클라우드 외부 공인 IP/DNS | 클라우드 벤더(AWS, GCP, Azure)의 L4 로드밸런서를 자동 프로비저닝하며 `NodePort`와 `ClusterIP`를 연계 | 상용 웹 서비스, 외부 노출 API |
| `ExternalName` | 외부 DNS 연결 | 내부 IP를 할당하지 않고 지정한 외부 DNS 도메인(CNAME)으로 연결 | 클러스터 외부 DB나 API 참조 |

### 1-1. 트래픽 흐름(Traffic Flow)

`LoadBalancer` 타입 서비스를 생성하면 상위 타입이 하위 타입을 포함하는 계층 구조로 트래픽이 전달된다.

```plain text
1. 외부 요청 유입 → 클라우드 LoadBalancer (퍼블릭 IP / DNS)
2. 노드 포트 유입 → NodePort (Node IP : 30000~32767)
3. 내부 라우팅    → ClusterIP (클러스터 내부 고정 가상 IP)
4. 최종 전달      → Pod (실제 애플리케이션 컨테이너)
```

1. **LoadBalancer 프로비저닝**: 클러스터 외부에 노출되는 로드밸런서(AWS ELB, GCP LB 등)가 생성되고, 내부적으로 각 노드의 `NodePort`로 트래픽을 전달한다.
2. **NodePort 계층**: `LoadBalancer` 서비스는 내부적으로 `NodePort`를 포함한다. 노드 IP와 `30000~32767` 범위 내 할당된 포트를 통해 트래픽이 클러스터 내부로 들어온다.
3. **ClusterIP 계층**: `NodePort`로 들어온 트래픽은 다시 `ClusterIP`로 라우팅되며, 고정된 가상 IP를 기준으로 백엔드 Pod에 로드밸런싱된다.
4. **Pod 전달**: 최종적으로 선택된 백엔드 Pod 중 하나로 요청이 전달되고 응답을 반환한다.

*(온프레미스 환경에서는 기본적으로 외부 IP가 할당되지 않으므로 MetalLB 같은 별도 도구를 사용한다.)*

---

## 2. NodePort와 kube-proxy · iptables 동작 원리

각 노드에서 실행되는 `kube-proxy`는 Service와 Pod의 변경 사항을 감지해 리눅스 커널의 `iptables` 규칙을 동적으로 업데이트한다. `NodePort` 타입 서비스가 생성되면 노드 레벨에서 특정 포트(`30000~32767`)에 대한 **목적지 주소 변환(DNAT)** 규칙이 `KUBE-NODEPORTS` 체인에 설정된다.

아래 명령어는 노드에서 `KUBE-NODEPORTS` 체인에 등록된 NAT 규칙을 조회한다.

```bash
iptables -t nat -L KUBE-NODEPORTS
```

실행 결과 예시:

```plain text
target                      prot opt source    destination
KUBE-EXT-DGF4DYD76GVPC5GH   tcp  --  anywhere  anywhere     /* default/nginx-nodeport-service */ tcp dpt:30080
```

- **주의점**: 운영체제(OS) 레벨에서 해당 포트(예: `30080`)를 직접 리스닝(Listen)하는 프로세스는 존재하지 않는다. `NodePort`는 프로세스 소켓 바인딩이 아니라 커널 네트워킹 레벨의 `iptables` 규칙으로 처리되므로, `netstat -tulnp` 같은 명령어로는 `LISTEN` 상태를 확인할 수 없다.
- 대규모 환경에서는 `iptables` 규칙이 길어져 성능이 저하될 수 있으므로 IPVS나 eBPF(Cilium) 모드로 대체하기도 한다.

---

## 3. LoadBalancer(CLB vs NLB)와 AWS 컨트롤러

### 3-1. CLB와 NLB 비교

AWS EKS에서 `type: LoadBalancer`를 별도 어노테이션 없이 생성하면 구버전인 **클래식 로드밸런서(CLB)**가 생성될 수 있다. 실무에서는 **네트워크 로드밸런서(NLB)**를 지정해 사용하는 것이 권장된다.

| 구분 | CLB (Classic Load Balancer) | NLB (Network Load Balancer) |
| --- | --- | --- |
| 세대 | 구세대 (레거시) | 최신 세대 (L4 로드밸런서) |
| 성능/속도 | 보통 | 초고속 (저지연, 대규모 트래픽 처리) |
| 고정 IP | 미지원 (도메인으로 접속) | 고정 IP(Elastic IP) 지원 |
| 동작 계층 | L4(TCP) + L7(HTTP/HTTPS) 혼재 | 순수 L4(TCP/UDP/TLS) |
| EKS 권장 여부 | 신규 사용 비권장 | 실무 표준 권장 |

### 3-2. 기본 동작 원리와 AWS 컨트롤러

1. **Service 리소스 생성**: `type: LoadBalancer`로 서비스를 배포하면 Control Plane의 컨트롤러 또는 별도 설치된 컨트롤러가 이를 감지한다.
2. **클라우드 제공업체 연동**: 컨트롤러가 클라우드 API를 호출해 로드밸런서를 생성·관리한다.
3. **외부 IP/DNS 할당**: 생성된 로드밸런서에 퍼블릭 IP 또는 DNS 이름이 부여된다.
4. **Annotation 기반 설정 관리**: 로드밸런서의 세부 옵션은 Service 매니페스트의 `metadata.annotations`로 제어한다.

EKS 클러스터를 기본 구성하면 Control Plane에 `cloud-provider-aws`가 자동 포함되지만, 실무에서는 별도의 `aws-load-balancer-controller`를 설치해 사용하는 것이 권장된다.

- [kubernetes/cloud-provider-aws](https://github.com/kubernetes/cloud-provider-aws)
- [kubernetes-sigs/aws-load-balancer-controller](https://github.com/kubernetes-sigs/aws-load-balancer-controller)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
  # annotations:
  #   service.beta.kubernetes.io/aws-load-balancer-connection-idle-timeout: "60"
  #   service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
  #   service.beta.kubernetes.io/aws-load-balancer-additional-resource-tags: "environment=prod,owner=devops"
  #   service.beta.kubernetes.io/aws-load-balancer-healthcheck-healthy-threshold: ""
  #   service.beta.kubernetes.io/aws-load-balancer-healthcheck-unhealthy-threshold: "3"
  #   service.beta.kubernetes.io/aws-load-balancer-healthcheck-interval: "20"
  #   service.beta.kubernetes.io/aws-load-balancer-healthcheck-timeout: "5"
  #   service.beta.kubernetes.io/aws-load-balancer-security-groups: "sg-53fae93f"
  #   service.beta.kubernetes.io/aws-load-balancer-extra-security-groups: "sg-53fae93f,sg-42efd82e"
  #   service.beta.kubernetes.io/aws-load-balancer-target-node-labels: "ingress-gw,gw-name=public-api"
```

---

## 4. Ingress 단일 진입점과 보안 계층

`Ingress`는 하나의 외부 `LoadBalancer`로 여러 내부 서비스를 도메인·경로별로 분기하므로 비용을 줄이지만, 단일 진입점 보안을 위해 앞단과 내부에 다중 방어 계층을 둔다.

- **앞단 차단**: `AWS WAF` 같은 웹 방화벽으로 비정상 요청을 차단하고, 관리자 경로는 IP 화이트리스트나 VPN으로 제한한다.
- **내부 격리**: **네트워크 정책(NetworkPolicy)**으로 Pod 간 허용 통신을 제한하고, 민감한 서비스는 별도 `Namespace`와 내부용 `Ingress`로 분리한다.
- **관리자 접근**: 프라이빗 서브넷의 클러스터·워커 노드에 접근할 때는 **베스천 호스트(Bastion Host)**를 경유해 외부 직접 노출을 막는다.

---

## 5. 헷갈린 점 및 실습 오류 정리

- **Service가 연결하는 대상**: 노드를 직접 묶는 것이 아니라 IP가 수시로 바뀌는 Pod 집합에 고정 엔드포인트를 제공하는 것이 핵심이다. 노드 IP·포트를 여는 것은 외부 진입을 위한 `NodePort`의 역할이다.
- **NodePort 포트 확인 방식**: `30080` 같은 포트는 OS 프로세스가 바인딩한 소켓이 아니므로 `netstat -tulnp`에 나오지 않는다. `iptables -t nat -L KUBE-NODEPORTS`로 커널 NAT 규칙을 확인해야 한다.
- **리소스 삭제 순서(의존성)**: EKS 실습 환경에서 `terraform destroy`를 `network`부터 실행하면, 남아 있는 로드밸런서(CLB/NLB/ALB)나 ENI가 서브넷과 IGW를 점유하고 있어 삭제가 멈춘다. 반드시 `쿠버네티스 내부 LoadBalancer/Ingress → EKS → Network` 역순으로 삭제해야 한다.
- **`data.terraform_remote_state.network.outputs` 속성 없음 오류**: `network`의 `terraform destroy`를 먼저 실행하다 중단하면 `outputs`(`vpc_id`, `private_subnets`, `public_subnets`)가 state에서 비어 버려 `eks` 폴더에서 `Unsupported attribute` 오류가 발생한다. 임시 값을 넣어 `terraform destroy -refresh=false`로 정리하거나, 실습 환경에서는 AWS 콘솔에서 로드밸런서 → EKS → EC2(Bastion) → VPC 순으로 직접 삭제한다.

---

## 오늘 배운 것 정리

- Kubernetes Service는 `ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName` 타입으로 Pod 집합에 고정 엔드포인트를 제공한다.
- `ClusterIP`는 내부 전용 가상 IP와 CoreDNS 도메인(`my-service.my-namespace.svc.cluster.local`)을 제공한다.
- `NodePort`는 모든 노드의 `30000~32767` 포트를 개방하고 내부적으로 `ClusterIP`를 자동 생성한다.
- `LoadBalancer`는 클라우드 L4 로드밸런서를 생성하며 `NodePort`와 `ClusterIP`를 포함하는 계층 구조로 동작한다.
- `kube-proxy`는 `NodePort` 생성 시 `iptables`의 `KUBE-NODEPORTS` 체인에 DNAT 규칙을 추가한다.
- `NodePort`는 커널 레벨에서 처리되므로 `netstat -tulnp`로 `LISTEN` 상태를 확인할 수 없다.
- EKS에서는 구버전 CLB 대신 NLB와 `aws-load-balancer-controller` 사용이 권장된다.
- 단일 `Ingress` 진입점은 `WAF`, IP 제한, `NetworkPolicy`, `Namespace` 분리로 보안을 보강한다.
- Terraform으로 만든 EKS 환경은 반드시 `쿠버네티스 LB/Ingress → EKS → Network` 역순으로 삭제해야 한다.

```plain text
Service 생성(LoadBalancer) → Controller 감지 → AWS LB(NLB/CLB) → NodePort(30000~32767) → iptables(DNAT) → ClusterIP → Pod
```
