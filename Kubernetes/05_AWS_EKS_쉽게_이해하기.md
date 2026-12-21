# AWS EKS, 쉽게 이해하기

## 한 줄 요약

> **EKS는 AWS가 컨트롤 플레인을 대신 관리해 주는 Kubernetes 서비스다.**  
> 우리는 Pod를 실행할 컴퓨터를 EC2 노드 또는 Fargate로 준비하면 된다.

---

## 1. EKS가 무엇인가?

Kubernetes 클러스터를 직접 구축하면 컨트롤 플레인까지 직접 설치하고 관리해야 한다.

EKS를 사용하면 AWS가 컨트롤 플레인을 관리해 준다.

```text
EKS 클러스터
├── 컨트롤 플레인: 전체 클러스터 관리 → AWS가 관리
└── 노드: Pod와 컨테이너 실행 → EC2 또는 Fargate 사용
```

쉽게 비유하면 다음과 같다.

| 구성 요소 | 비유 | 하는 일 |
| --- | --- | --- |
| 컨트롤 플레인 | 관리자 | 어느 노드에서 어떤 Pod를 실행할지 결정한다. |
| 노드 | 작업자 | Pod와 컨테이너를 실제로 실행한다. |
| Pod | 작업 | 애플리케이션 컨테이너를 담아 실행한다. |

### EKS를 사용하는 이유

- 컨트롤 플레인을 직접 설치하지 않아도 된다.
- AWS가 컨트롤 플레인의 운영과 가용성을 관리한다.
- VPC, IAM, 로드 밸런서 등 AWS 서비스와 연결하기 편하다.
- 필요한 만큼 노드를 늘리거나 줄일 수 있다.

---

## 2. Pod는 어디에서 실행할까?

EKS에서 Pod를 실행하는 대표적인 방법은 EC2 노드와 Fargate다.

### 방법 A: EC2 노드 사용

```text
EKS 컨트롤 플레인
        ↓ 실행 지시
EC2 노드
        ↓
Pod 실행
```

EC2가 EKS 클러스터에 가입하면 **노드**, 정확히는 **워커 노드**가 된다.

> EKS에서는 컨트롤 플레인을 AWS가 관리하므로 보통 `노드`라고 하면 EC2 워커 노드를 의미한다.

### 방법 B: Fargate 사용

```text
EKS 컨트롤 플레인
        ↓ Pod 실행 요청
Fargate
        ↓
AWS가 필요한 실행 환경을 준비
```

Fargate를 사용하면 EC2 노드를 직접 만들고 관리하지 않아도 된다. 대신 EC2 방식보다 설정이나 기능 선택에 제약이 있을 수 있다.

---

## 3. Node Group이란?

Node Group은 **비슷한 설정의 EC2 노드를 한 묶음으로 관리하는 단위**다.

```text
EKS 클러스터
└── Node Group
    ├── EC2 노드 1
    ├── EC2 노드 2
    └── EC2 노드 3
```

### Managed Node Group

AWS가 EC2 노드의 생성, 등록, 업데이트와 종료 과정을 많이 대신 관리한다.

- 처음 실습하거나 일반적인 운영 환경에서 사용하기 편하다.
- 내부적으로 EC2 Auto Scaling Group을 사용한다.
- 노드를 업데이트하거나 종료할 때 Pod를 안전하게 옮기는 작업을 지원한다.

### Self-managed Node Group

EC2와 Auto Scaling Group 등을 사용자가 직접 구성하고 관리한다.

- 운영 부담이 더 크다.
- 특별한 설정이나 자체 제작 AMI가 필요할 때 사용할 수 있다.

### Launch Template은 무엇인가?

Launch Template은 EC2를 어떤 설정으로 만들지 적어놓은 **EC2 생성 설계도**다.

```text
Launch Template
├── 사용할 AMI
├── EC2 인스턴스 유형
├── 보안 그룹
├── 디스크 설정
└── 시작할 때 실행할 User Data
```

Managed Node Group은 Launch Template을 직접 제공하지 않아도 AWS 기본 설정으로 만들 수 있다. 하지만 AMI, 디스크, 보안 그룹 등을 세밀하게 바꾸려면 사용자 Launch Template을 사용할 수 있다.

---

## 4. EKS Add-on이란?

Add-on은 EKS 클러스터에 필요한 부가 프로그램을 AWS가 설치하고 버전 관리하기 쉽게 제공하는 기능이다.

대표적인 예시는 다음과 같다.

- VPC CNI: Pod 네트워크 연결
- CoreDNS: Kubernetes 내부 DNS
- kube-proxy: Service 네트워크 처리
- EBS CSI Driver: Pod에 EBS 저장소 연결

```text
EKS = Kubernetes 본체
Add-on = 네트워크, DNS, 저장소 같은 추가 기능
```

AWS 관리형 Add-on은 설치와 업데이트가 편하지만, 아주 세밀한 사용자 설정에는 제약이 생길 수 있다.

---

## 5. CNI: Pod 네트워크

CNI는 **Pod에 IP를 주고 Pod끼리 통신할 수 있게 만드는 네트워크 프로그램**이다.

EKS에서는 일반적으로 Amazon VPC CNI를 사용한다.

```text
EC2 노드 1의 Pod
        ↓
    VPC 네트워크
        ↓
EC2 노드 2의 Pod 또는 AWS 서비스
```

Amazon VPC CNI는 Pod에 VPC의 사설 IP 주소를 할당한다. 그래서 Pod가 같은 VPC의 다른 리소스와 통신할 수 있다.

### 헷갈리는 부분

- **클러스터 조인**: EC2 서버를 EKS의 노드로 가입시킨다.
- **CNI**: 가입된 노드에서 실행되는 Pod들의 네트워크를 연결한다.

즉, 서버를 클러스터에 연결했다고 Pod 네트워크 설정이 모두 끝난 것은 아니다.

---

## 6. CSI: Pod 저장소

CSI Driver는 **Pod가 AWS 저장소를 사용할 수 있게 연결해 주는 프로그램**이다.

| 드라이버 | 연결 대상 | 쉬운 설명 |
| --- | --- | --- |
| EBS CSI Driver | Amazon EBS | 보통 한 EC2에 붙이는 가상 디스크 |
| EFS CSI Driver | Amazon EFS | 여러 Pod가 공유할 수 있는 네트워크 파일 저장소 |

예를 들어 데이터베이스 Pod가 재시작되더라도 데이터를 남겨야 한다면 EBS나 EFS 같은 외부 저장소를 연결한다.

```text
Pod 삭제 또는 재시작
       ↓
새 Pod가 생성됨
       ↓
기존 EBS/EFS를 다시 연결
       ↓
데이터 유지
```

> S3는 일반적인 디스크나 파일 시스템과 성격이 다르다. 애플리케이션이 AWS SDK나 API로 사용하는 경우가 일반적이며, 필요한 경우 AWS Mountpoint for Amazon S3 CSI Driver 같은 별도 방식을 검토한다.

---

## 7. IAM: Pod와 노드의 AWS 권한

Kubernetes 권한과 AWS 권한은 서로 다른 문제다.

```text
Kubernetes RBAC
→ Pod 조회, 생성, 삭제처럼 Kubernetes 안에서 할 수 있는 작업 관리

AWS IAM
→ S3, ECR, DynamoDB처럼 AWS 서비스에서 할 수 있는 작업 관리
```

### 노드 IAM Role

EC2 노드가 EKS, ECR 등 필요한 AWS 기능을 사용할 때 이용하는 권한이다.

### Pod Identity 또는 IRSA

Pod가 S3 같은 AWS 서비스를 사용해야 할 때 Pod에 필요한 IAM Role을 연결한다.

```text
애플리케이션 Pod
       ↓ Pod Identity 또는 IRSA
특정 IAM Role
       ↓
허용된 S3 버킷만 접근
```

EC2 노드 전체에 강한 권한을 주는 것보다 각 Pod에 필요한 권한만 주는 것이 안전하다.

---

## 8. EKS 보안과 접근 권한

EKS 접근은 크게 네트워크와 인증·권한으로 나눌 수 있다.

### API Endpoint 접근 설정

`kubectl`은 EKS의 Kubernetes API 서버에 요청한다. 이 API 서버를 인터넷에서 접근하게 할지, VPC 내부에서만 접근하게 할지 설정할 수 있다.

```text
내 컴퓨터의 kubectl
        ↓ 네트워크 연결
EKS API Endpoint
        ↓ 인증 및 권한 검사
Kubernetes 작업 수행
```

### Access Entry

Access Entry는 AWS IAM 사용자나 Role이 EKS의 Kubernetes API에 접근할 수 있도록 연결하는 현재 권장 방식이다.

```text
IAM 사용자 또는 Role
        ↓ Access Entry
EKS 클러스터 접근 권한
        ↓
kubectl 사용
```

예전 강의에서 볼 수 있는 `aws-auth` ConfigMap 방식은 더 이상 새 구성을 위한 권장 방식이 아니다. 기존 클러스터에서는 남아 있을 수 있으므로 무조건 삭제하면 안 된다.

### Security Group

Security Group은 AWS 네트워크 방화벽이다.

- 클러스터 보안 그룹: 컨트롤 플레인과 노드의 통신을 지원한다.
- 노드 보안 그룹: 노드끼리의 통신과 외부 접근을 관리한다.
- 필요한 통신만 허용해야 하며 EKS 필수 통신 규칙을 함부로 제거하면 노드 가입이나 Pod 실행이 실패할 수 있다.

---

## 9. EKS Optimized AMI란?

AMI는 EC2를 만들기 위한 **서버 설치 이미지**다.

```text
EKS Optimized AMI
        ↓ 이 이미지로 EC2 생성
EC2 서버
        ↓ EKS에 가입
EKS 노드
        ↓
Pod 실행
```

EKS Optimized AMI에는 노드에 필요한 `kubelet`, 컨테이너 런타임과 EKS 연결용 설정이 준비되어 있다.

### AMI와 EC2의 차이

- AMI: 서버를 만들기 위한 복사본 또는 설치 이미지
- EC2: AMI로 실제 생성한 서버
- EKS 노드: EKS 클러스터에 가입한 EC2

---

## 10. 클러스터 조인이란?

클러스터 조인은 **별도의 EC2 서버를 EKS 클러스터 소속 노드로 가입시키는 과정**이다.

```text
가입 전: EC2는 그냥 별도의 서버

가입 후:
EKS 클러스터
└── EC2 노드
    └── Pod 실행 가능
```

가입 과정에서는 대략 다음 작업이 필요하다.

1. EC2가 EKS API 서버의 주소와 인증 정보를 확인한다.
2. EC2의 `kubelet`을 설정한다.
3. EC2의 IAM Role을 이용해 자신의 신원을 증명한다.
4. EKS가 해당 EC2의 가입을 허용한다.
5. EC2가 노드로 등록되고 Pod 실행 작업을 받는다.

### 강의의 `bootstrap.sh`는 무엇인가?

Amazon Linux 2 기반 EKS Optimized AMI에서는 다음 스크립트가 노드 설정과 가입을 도왔다.

```bash
#!/bin/bash
set -o xtrace
/etc/eks/bootstrap.sh ${ClusterName} ${BootstrapArguments}
```

- `set -o xtrace`: 실행되는 명령을 로그에 보여준다.
- `${ClusterName}`: 가입할 EKS 클러스터 이름이다.
- `${BootstrapArguments}`: 추가 kubelet 설정 등을 전달한다.

쉽게 말하면 다음 의미다.

> 현재 EC2를 지정한 EKS 클러스터에서 사용할 노드로 설정해라.

### 현재 방식 주의

강의의 `/etc/eks/bootstrap.sh`는 **Amazon Linux 2 방식**이다. AWS는 2025년 11월 26일 이후 EKS Optimized AL2 AMI의 신규 게시를 중단했으며, Amazon Linux 2023에서는 `nodeadm` 기반 초기화 방식을 사용한다. 따라서 새 환경을 구축할 때는 사용하는 AMI 종류를 먼저 확인해야 한다.

---

## 11. 노드가 가입하려면 필요한 것

노드 가입에는 한 가지만 필요한 것이 아니라 여러 조건이 함께 맞아야 한다.

### AMI와 노드 설정

- `kubelet`과 컨테이너 런타임이 준비되어야 한다.
- EKS Optimized AMI를 사용하면 이 과정이 쉬워진다.

### 네트워크

- EC2 노드가 EKS API Endpoint에 연결될 수 있어야 한다.
- Security Group, 라우팅, 서브넷과 DNS 설정이 올바르게 구성되어야 한다.

### IAM

- 노드가 필요한 AWS API를 사용할 수 있도록 적절한 노드 IAM Role이 필요하다.
- ECR에서 컨테이너 이미지를 가져오는 권한 등도 필요하다.

### EKS의 가입 허용

- EKS가 해당 노드 IAM Role을 노드 신분으로 인정해야 한다.
- 현재 구성에서는 Access Entry를 이용할 수 있고 기존 클러스터에서는 `aws-auth` 방식이 남아 있을 수 있다.

---

## 12. 웹 애플리케이션 예시

EKS에서 웹 애플리케이션을 실행한다고 생각해 보자.

```text
사용자
  ↓
AWS Load Balancer
  ↓
웹 애플리케이션 Pod
  ├── VPC CNI → 다른 Pod와 데이터베이스에 연결
  ├── EBS/EFS CSI → 필요한 데이터 저장
  └── Pod Identity → 허용된 S3 버킷 사용
```

- EKS 컨트롤 플레인은 Pod의 배치와 상태를 관리한다.
- EC2 노드 또는 Fargate가 Pod를 실제로 실행한다.
- VPC CNI가 Pod의 네트워크를 연결한다.
- CSI Driver가 Pod에 저장소를 연결한다.
- IAM Role이 Pod의 AWS 서비스 사용 권한을 제한한다.

---

## 가장 헷갈리는 용어 정리

| 용어 | 쉬운 뜻 |
| --- | --- |
| EKS | AWS가 컨트롤 플레인을 관리하는 Kubernetes 서비스 |
| 클러스터 | 컨트롤 플레인과 노드 등을 합친 전체 Kubernetes 환경 |
| 노드 또는 워커 노드 | Pod를 실제로 실행하는 서버 |
| Node Group | 비슷한 설정의 EC2 노드를 묶어서 관리하는 단위 |
| Fargate | EC2 노드를 직접 관리하지 않고 Pod를 실행하는 방식 |
| AMI | EC2 서버를 만들기 위한 이미지 |
| EKS Optimized AMI | EKS 노드에 필요한 프로그램이 준비된 AMI |
| 클러스터 조인 | EC2를 EKS 클러스터의 노드로 가입시키는 것 |
| CNI | Pod에 IP를 주고 Pod 네트워크를 연결하는 프로그램 |
| CSI | Pod에 EBS나 EFS 같은 저장소를 연결하는 프로그램 |
| IAM | AWS 서비스 접근 권한을 관리하는 기능 |
| Add-on | EKS에 네트워크, DNS, 저장소 등의 기능을 추가하는 프로그램 |

---

## 전체 흐름

```text
1. VPC와 서브넷 준비
2. EKS 클러스터 생성
3. EC2 Node Group 또는 Fargate 준비
4. EC2를 노드로 사용할 경우 EKS에 가입
5. VPC CNI, CoreDNS 등 Add-on 설정
6. 필요한 저장소와 IAM 권한 설정
7. Deployment와 Service를 만들어 애플리케이션 배포
8. EKS 컨트롤 플레인이 노드에 Pod 실행을 지시
```

> 핵심은 **EKS가 관리자를 담당하고, EC2 노드나 Fargate가 Pod를 실제로 실행하며, CNI·CSI·IAM이 각각 네트워크·저장소·AWS 권한을 담당한다는 것**이다.

---

## 참고 자료

- [Amazon EKS Managed Node Groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)
- [Amazon VPC CNI](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html)
- [EKS Access Entries](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html)
- [Amazon Linux 2023 EKS 노드 초기화](https://docs.aws.amazon.com/eks/latest/userguide/al2023.html)
- [EKS Optimized AMI 빌드 구성](https://docs.aws.amazon.com/eks/latest/userguide/eks-ami-build-scripts.html)



