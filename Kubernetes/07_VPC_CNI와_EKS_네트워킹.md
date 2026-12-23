# VPC CNI와 EKS 네트워킹, 쉽게 이해하기

## [TIL] Pod에게 VPC 안에서 사용할 IP 주소 주기

강의 5.3.4를 바탕으로 Pod가 EKS 내부에서 어떻게 통신하는지 정리했다. **VPC CNI는 Pod가 사용할 IP와 네트워크 연결을 준비하는 기능**이다.

클러스터 조인은 서버를 작업자로 등록하는 일이다. CNI는 그 서버에서 실행되는 Pod가 통신할 수 있도록 연결하는 일이다.

```mermaid
flowchart TD
    A[1. Pod 생성 요청] --> B[2. 노드의 컨테이너 런타임이 CNI 호출]
    B --> C[3. ipamd가 관리하는 풀에서 IP 확보]
    C --> D[4. Pod 네트워크 연결]
    D --> E[5. VPC 경로로 다른 Pod와 통신]
```

```plain text
1. Pod가 생성됨
→ 2. 노드에서 CNI가 호출됨
→ 3. 준비한 IP를 확보함
→ 4. Pod에 IP와 연결을 설정함
→ 5. 다른 Pod와 통신함
```

---

## 1. VPC·서브넷·CIDR은 무엇인가?

| 용어 | 쉬운 의미 | 예시 |
| --- | --- | --- |
| VPC | AWS 안에 만든 내 네트워크 공간 | 10.0.0.0/16 |
| 서브넷 | 그 공간을 나눈 구역 | 10.0.10.0/24 |
| IP 주소 | 네트워크 안의 주소 | 10.0.10.67 |
| CIDR | 사용할 주소 범위의 크기 표기 | /24, /22, /20 |

일반적인 AWS IPv4 서브넷은 AWS 예약 주소 5개를 제외한다. 강의의 대략적인 표현을 정확한 수로 바꾸면 아래와 같다. [AWS 서브넷 크기 설명](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)

| CIDR | 전체 IP 수 | 예약 5개 제외 후 주소 수 |
| --- | --- | --- |
| /24 | 256 | 251 |
| /22 | 1,024 | 1,019 |
| /20 | 4,096 | 4,091 |

이 주소를 전부 Pod에 쓸 수 있다는 뜻은 아니다. 노드와 다른 자원이 이미 사용하는 주소, CNI가 미리 확보한 주소도 고려해야 한다.

---

## 2. ENI는 무엇이고 Pod와 무슨 관계인가?

**ENI(Elastic Network Interface)는 EC2에 붙이는 가상 랜카드**이다. 기본 ENI 외에 인스턴스 한도 안에서 추가 ENI를 붙일 수 있다.

일반적인 IPv4 보조 IP 방식에서는 ENI에 여러 IP를 확보하고 그 주소를 Pod에 나눠준다. **Pod 하나마다 별도의 ENI 하나를 만드는 구조가 아니다.** Pod 전용 보안 그룹 같은 특별한 구성은 별도이다.

```plain text
EC2 워커 노드
└── ENI: 가상 랜카드
    ├── 기본 IP: 노드가 사용
    ├── 보조 IP: Pod A가 사용
    └── 보조 IP: Pod B가 사용
```

VPC CNI의 일반적인 구성은 Pod가 VPC의 주소를 사용하므로 별도의 오버레이 터널 없이 VPC에서 통신할 수 있다. 기본 설정에서는 노드가 있는 서브넷에서 주소를 받으며, 커스텀 네트워킹 설정에서는 달라질 수 있다. [AWS VPC CNI 설명](https://docs.aws.amazon.com/eks/latest/best-practices/vpc-cni.html)

### Pod 안의 컨테이너끼리 연결하는 것인가?

주요 관심사는 **서로 다른 Pod의 네트워크 연결**이다. 같은 Pod의 컨테이너들은 네트워크 공간과 IP를 공유하므로 서로 다른 포트를 사용해 `localhost`로 통신할 수 있다.

---

## 3. ipamd와 웜 풀은 무엇인가?

`ipamd`는 노드에서 IP를 관리하는 프로세스이다. VPC CNI의 `aws-node` Pod에서 동작하며 ENI와 사용 가능한 IP를 관리한다.

Pod가 생길 때마다 모든 준비를 처음부터 하면 느릴 수 있다. 그래서 **곧 나눠줄 IP나 Prefix를 미리 확보해 두는데, 이것이 웜 풀(Warm Pool)**이다. 풀의 크기는 CNI 설정에 따라 달라진다.

| 구성 요소 | 하는 일 |
| --- | --- |
| CNI 플러그인 | Pod의 네트워크 연결을 설정·해제 |
| ipamd | ENI·IP 풀 관리 |
| AWS API | 실제 ENI 생성·IP 할당 요청 처리 |
| IAM 권한 | CNI가 AWS API를 호출할 권한 |

ENI와 IP를 AWS에서 관리하므로 네트워크 플러그인에도 IAM 권한이 필요하다. `AmazonEKS_CNI_Policy`가 대표적인 정책이며, 노드 역할에 줄 수도 있지만 전용 ServiceAccount 역할로 분리하는 구성을 고려한다.

공개 코드는 [VPC CNI 저장소](https://github.com/aws/amazon-vpc-cni-k8s)와 [Network Policy Agent 저장소](https://github.com/aws/aws-network-policy-agent)에서 확인할 수 있다.

---

## 4. 노드 하나에 Pod를 몇 개 띄울 수 있는가?

CPU와 메모리뿐 아니라 **ENI 수와 IP 수에도 한도**가 있다. 강의의 계산식은 일반적인 IPv4 보조 IP 모드의 전통적인 max-pods 산정 방식이다.

```plain text
최대 Pod 수 산정식 = ENI 수 × (ENI당 IPv4 주소 수 - 1) + 2
```

각 ENI의 기본 IP 하나를 빼고 계산한다. `+2`는 전통적인 산정에서 hostNetwork를 사용하는 시스템 Pod를 고려한 값이며, 주소 두 개를 추가 발급한다는 의미가 아니다. [VPC CNI max-pods 자료](https://github.com/aws/amazon-vpc-cni-k8s/blob/master/misc/eni-max-pods.txt)

예를 들어 ENI 3개, ENI당 IP 6개인 가상 조건이라면 `3 × 5 + 2 = 17`이다. 실제 인스턴스의 수치는 아래 조회로 확인한다.

강의 명령을 현재 사용한 t3 계열에 맞춘 보충 예시이다. 조회만 수행한다.

```bash
aws ec2 describe-instance-types \
  --region ap-northeast-2 \
  --filters "Name=instance-type,Values=t3.small" \
  --query "InstanceTypes[].{Type:InstanceType,MaxENI:NetworkInfo.MaximumNetworkInterfaces,IPv4addr:NetworkInfo.Ipv4AddressesPerInterface}" \
  --output table
```

**Prefix Delegation 모드에서는 한 슬롯에 IP 묶음을 할당하므로 위 식을 그대로 적용하면 안 된다.** 실제 배치 한도는 kubelet의 maxPods, CPU·메모리, 서브넷 여유 공간 등도 함께 제한한다. [AWS Prefix 모드 설명](https://docs.aws.amazon.com/eks/latest/best-practices/prefix-mode-linux.html)

---

## 5. 강의의 메타데이터 조회 명령 이해하기

`169.254.169.254`는 **EC2 인스턴스 메타데이터 서비스(IMDS)**의 주소이다. 노드 안에서 자신의 네트워크 정보를 조회할 때 사용하며 인터넷 웹사이트가 아니다.

강의의 `/latest/meta-data/network/interfaces/macs/`는 연결된 ENI의 MAC 목록, 그 아래 `local-ipv4s`는 해당 ENI의 IPv4 목록을 조회하는 경로이다. 예시에 적힌 MAC 주소를 내 서버에 그대로 쓰면 안 된다.

현재 인스턴스가 IMDSv2를 요구하면 토큰 없는 단순 `curl` 요청은 실패할 수 있다. 이를 네트워크 고장이라고 단정하거나 IMDSv2를 끄지 않는다. [AWS IMDSv2 설명](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)

네트워크 상태를 이해하려면 먼저 Kubernetes 쪽에서 확인할 수 있다. 다음은 실습에 추가한 조회 예시이다.

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl -n kube-system get pods -l k8s-app=aws-node -o wide
```

---

## 6. 헷갈린 점

| 헷갈린 부분 | 정리 |
| --- | --- |
| 노드 조인 때 이미 연결하지 않았나? | 조인은 서버 등록, CNI는 Pod 통신 설정 |
| Pod마다 ENI 하나인가? | 일반 구성에서는 ENI의 여러 IP를 Pod에 분배 |
| 같은 Pod의 컨테이너끼리 연결하는 기능인가? | 같은 Pod는 이미 IP를 공유하며, CNI는 Pod 네트워크를 구성 |
| VPC IP이면 모든 통신이 허용되나? | 보안 그룹·NACL·경로·NetworkPolicy 등 통신 조건도 맞아야 함 |
| Pod가 느는 만큼 IP가 필요한가? | 일반 Pod는 주소를 소비하며 hostNetwork 등은 예외 |
| CPU가 남으면 Pod를 계속 늘릴 수 있나? | ENI·IP·maxPods 제한에도 걸릴 수 있음 |
| Pod별 보안 그룹이 자동으로 생기나? | 별도 지원 구성과 설정이 필요함 |

실습 K9s에서 워커 5대에 `aws-node`가 5개 보였다. 각 노드의 네트워크를 관리하는 DaemonSet이라 노드마다 실행되는 구성이었다. 화면의 `2/2`는 그 Pod 안의 컨테이너 두 개가 준비됐다는 표시이며 노드가 두 개라는 뜻이 아니다.

---

## 오늘 배운 것 정리

- VPC는 네트워크 공간, 서브넷은 그 안의 구역이다.
- CIDR은 주소 범위이며 일반 AWS 서브넷은 주소 5개를 예약한다.
- ENI는 EC2의 가상 랜카드이다.
- 일반적인 VPC CNI는 ENI의 보조 IP를 Pod에 나눠준다.
- ipamd는 사용할 IP를 준비하고 관리한다.
- IP를 발급하려면 AWS API 호출 권한도 필요하다.
- Pod 배치 한도는 서버 사양과 네트워크 주소 한도를 함께 본다.

```plain text
노드의 ENI 준비
→ IP 풀 관리
→ Pod에 주소와 연결 설정
→ VPC 경로로 통신
```

#부트캠프 #멀티캠퍼스부트캠프 #AI캠퍼스 #AI에이전트엔지니어
