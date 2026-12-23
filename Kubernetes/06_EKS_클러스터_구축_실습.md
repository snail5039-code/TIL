# EKS 클러스터 구축 실습, 쉽게 이해하기

## [TIL] 네트워크부터 Pod 배포까지 순서대로 연결하기

강의 5.3.3을 바탕으로 Terraform으로 EKS 실행 환경을 만드는 과정을 정리했다. EKS 개념은 05편, 실제 생성 순서는 이번 편에서 다룬다.

**네트워크라는 공간을 만들고, 관리자와 작업 서버를 준비하고, 그 안에서 앱을 실행한다.**

```mermaid
flowchart TD
    A[1. network: VPC와 서브넷] --> B[2. eks: 컨트롤 플레인과 접근 권한]
    B --> C[3. 워커 노드 그룹과 베스천]
    C --> D[4. 애드온 구성]
    D --> E[5. kubeconfig 설정과 접속 확인]
    E --> F[6. 애플리케이션 Pod 배포]
```

```plain text
1. 네트워크 공간 준비
→ 2. EKS 관리자 준비
→ 3. Pod를 실행할 워커 서버와 접속용 베스천 준비
→ 4. 네트워크·DNS 등 애드온 구성
→ 5. 내 컴퓨터 또는 베스천에서 연결 확인
→ 6. 앱 실행
```

위 그림은 이해를 위한 큰 순서이다. 실제 Terraform은 의존성에 따라 병렬로 생성한다. 현재 코드는 EKS의 기본 네트워크 애드온을 먼저 사용하고, 노드 그룹 생성 후 관리형 애드온으로 구성한다.

---

## 1. network 폴더에서는 무엇을 만드는가?

현재 실습 코드의 `eks/dev/network/network.tf`는 아래 자원을 구성한다.

| 자원 | 쉬운 의미 | 현재 구성 |
| --- | --- | --- |
| VPC | 실습용 독립 네트워크 | `10.0.0.0/16` |
| 퍼블릭 서브넷 | 인터넷과 연결되는 구역 | 1개, 베스천 배치 |
| 프라이빗 서브넷 | 워커를 배치하는 내부 구역 | 3개, 서로 다른 가용 영역 |
| 인터넷 게이트웨이 | 인터넷으로 나가는 출입구 | 퍼블릭 구역의 경로에 사용 |
| NAT 게이트웨이 | 내부 서버가 인터넷으로 요청을 보내는 통로 | 1개를 공유 |
| 라우팅 테이블 | 통신 경로 안내표 | 각 구역의 목적지 경로 관리 |

퍼블릭 구역에 있다고 모든 접속이 허용되는 것은 아니다. 보안 그룹과 실제 경로도 맞아야 한다. NAT 게이트웨이와 EC2, EKS 등은 비용이 발생할 수 있다.

EKS 코드는 네트워크 작업이 저장한 `vpc_id`, `private_subnets`, `public_subnets`를 읽는다. 이 결과가 없으면 EKS를 만들 공간을 알 수 없다.

---

## 2. eks 폴더에서는 무엇을 만드는가?

| 구성 요소 | 하는 일 |
| --- | --- |
| EKS 컨트롤 플레인 | AWS가 관리하는 Kubernetes 관리자 |
| 워커 노드 | Pod를 실행하는 EC2 서버 |
| 노드 그룹 | 같은 설정으로 워커를 생성·관리하는 묶음 |
| 베스천(Bastion) | 내부 서버에 접속하거나 관리 명령을 실행할 중간 서버 |
| 보안 그룹(SG) | 어느 출발지의 어떤 포트 통신을 허용할지 지정 |
| IAM 역할 | AWS API 사용 권한 |
| 액세스 항목(Access Entry) | 어떤 IAM 사용자·역할이 Kubernetes에 접근할지 연결 |

### 현재 코드는 자체 관리형인가?

강의의 흐름 설명에는 자체 관리형 노드가 등장한다. 하지만 현재 `eks/modules/nodegroup/main.tf`는 **`aws_eks_node_group`을 사용하므로 EKS 관리형 노드 그룹**이다.

커스텀 시작 템플릿과 AMI를 지정한다고 자체 관리형으로 바뀌지는 않는다. 관리형 노드 그룹에서도 이런 설정을 사용할 수 있다. [AWS 시작 템플릿 설명](https://docs.aws.amazon.com/eks/latest/userguide/launch-templates.html)

| 용어 | 쉬운 의미 |
| --- | --- |
| EKS 최적화 AMI | 노드 실행에 필요한 프로그램이 준비된 서버 이미지 |
| 시작 템플릿(Launch Template) | AMI·디스크·보안 그룹·시작 설정을 담은 서버 생성 설정표 |
| Auto Scaling Group | 정해진 서버 수를 유지하고 조절하는 묶음 |
| 클러스터 조인 | 서버가 Kubernetes의 워커로 등록되는 것 |

현재 워커는 AL2023 AMI와 `nodeadm` 설정을 사용한다. 과거 AL2용 `/etc/eks/bootstrap.sh`를 새 버전에 그대로 적용하지 않는다.

---

## 3. 애드온은 어떤 기능인가?

애드온(Add-on)은 클러스터에 설치하는 기능이다. 선택 기능뿐 아니라 기본 동작에 필요한 기능도 포함한다.

| 애드온 | 역할 |
| --- | --- |
| VPC CNI | Pod IP와 네트워크 연결 관리 |
| CoreDNS | 서비스 이름을 IP로 찾도록 지원 |
| kube-proxy | 일반적인 이 구성에서 Service 통신 경로 구현 |
| EBS CSI Driver | Pod가 EBS 디스크를 사용할 수 있도록 지원 |
| Pod Identity Agent | Pod가 연결된 IAM 역할의 임시 인증 정보를 받도록 지원 |

EBS CSI Driver는 현재 설정에서 주석 처리되어 있다. Pod Identity Agent 설치만으로 앱에 AWS 권한이 생기지는 않는다. 실제 권한 연결은 08편에서 다룬다.

---

## 4. 실제 실행 순서

아래는 이번 실습에서 사용한 Git Bash 명령이다. 기존 aws-vault 쉘 안이라면 다시 중첩 실행하지 않는다.

```bash
aws-vault exec mfa
aws sts get-caller-identity
```

이 명령은 터미널에서 사용하는 AWS 계정을 확인한다. 브라우저 로그인 계정까지 바꾸는 명령은 아니다.

먼저 네트워크를 만든다. 출처는 현재 `eks/dev/network` 작업 디렉터리이다.

```bash
cd /c/puh/examples/eks/dev/network
terraform init
terraform plan
terraform apply
```

완료 후 EKS 작업으로 넘어간다. `apply`는 표시된 변경과 비용을 검토한 뒤 승인한다.

```bash
cd ../apne2/eks
terraform init
terraform plan
terraform apply
```

마지막으로 내 컴퓨터의 접속 설정을 갱신하고 확인한다.

```bash
aws eks update-kubeconfig --region ap-northeast-2 --name dev-cacoabank-cluster
kubectl get nodes
kubectl get pods -A
```

`update-kubeconfig`는 주소와 인증 실행 방식을 저장한다. 영구 로그인이나 권한 부여가 아니므로 이후 명령에도 유효한 AWS 인증이 필요하다.

베스천에서도 해당 서버의 IAM 권한, 네트워크 경로, kubeconfig를 준비해 `kubectl`을 사용할 수 있다. 인터넷에서 직접 접근 가능한 API를 사용한다면 로컬 컴퓨터에서도 관리할 수 있다.

---

## 5. 실습 화면에서 확인한 결과

아래는 사용자가 제공한 K9s 화면 기준이며, 현재 실시간 상태를 뜻하지 않는다.

| 비교 | 강의 화면 | 내 실습 화면 |
| --- | --- | --- |
| Kubernetes | 1.30 | 1.35 |
| 워커 노드 | 3대 | 5대 |
| Pod | 12개 | 18개 |
| 실습용 awscli Deployment의 네임스페이스 | default | kube-system |
| 표시된 Pod 상태 | Running | Running, 재시작 0 |

결과 해석: 노드마다 실행되는 `aws-node`, `kube-proxy`, Pod Identity Agent가 각각 3개에서 5개로 늘어 Pod가 6개 많다. 개수가 다르다고 오류인 것은 아니다. 실습 앱은 강의와 같은 `default`에 두면 후속 명령을 따라가기 편하다.

---

## 6. 실습 오류와 헷갈린 점

| 현상 | 원인 또는 확인된 범위 | 대응 | 확인 결과 |
| --- | --- | --- | --- |
| EKS 1.30 생성 거부 | 당시 리전에서 버전 미지원 | 당시 지원 확인 후 1.35로 수정 | 이후 K9s에서 1.35 확인 |
| 베스천 생성 시 Free Tier 오류 | t2.micro가 해당 요청에서 대상이 아님 | 조회한 후보 중 t3.micro 선택 | 후속 베스천 접속은 별도 확인 |
| network 출력에 속성이 없음 | 당시 원격 상태의 자원과 outputs가 비어 있었음 | network부터 생성 | 같은 오류 재발 시 상태·경로 재확인 |
| 콘솔에서 Unauthorized | 콘솔 로그인 주체의 Kubernetes 접근 인증·권한 문제 | admin 등 접근 항목이 설정된 주체로 로그인 | 콘솔 재조회 결과는 별도 확인 |
| 터미널 인증 만료 | 임시 인증의 유효기간 종료 | aws-vault 세션 갱신 | 갱신 후 kubeconfig 저장 성공 |
| Git Bash에서 서명 불일치 | MSYS의 인증 변수 경로 변환 가능성 확인 | 해당 변수의 변환 제외 설정 | 테스트 값 보존 확인, 실제 재로그인 검증은 중단 |
| Pod Identity 애드온 생성 거부 | 지정 애드온 버전 미지원 | 해당 버전 고정을 제거 | 이후 화면에서 Agent Running 확인 |

### AWS 콘솔 권한과 Kubernetes 권한

처음에는 AWS 콘솔에 들어가면 Pod도 바로 볼 수 있다고 생각했다. 하지만 AWS 관리 화면의 권한과 Kubernetes 내부 조회 권한은 구분된다. 터미널의 `admin` 인증도 브라우저로 자동 전달되지 않는다.

### 왜 내 Pod는 kube-system에 생겼는가?

실습 화면에서 위치는 확인했지만, 생성 당시 어느 설정이 원인인지는 확정하지 않았다. YAML의 `metadata.namespace`, 명령의 `-n`, context 기본 namespace를 확인해야 한다.

다음 명령은 이후 명령의 기본 위치만 바꾼다. 기존 Pod를 이동시키지는 않는다.

```bash
kubectl config set-context --current --namespace=default
```

### 삭제 순서도 반대인가?

앱과 외부 로드 밸런서·스토리지 등 종속 자원을 확인한 뒤, EKS 쪽을 먼저 정리하고 network를 나중에 정리한다. 네트워크부터 지우면 남은 자원의 삭제가 막힐 수 있다. 이 문서를 작성하면서 실제 삭제는 실행하지 않았다.

---

## 오늘 배운 것 정리

- network는 VPC·서브넷·통신 경로를 만든다.
- eks는 그 공간 안에서 클러스터·워커·베스천을 구성한다.
- 현재 워커 코드는 커스텀 시작 템플릿을 사용하는 관리형 노드 그룹이다.
- kubeconfig는 접속 설정이며 인증·권한 자체가 아니다.
- 콘솔과 터미널은 서로 다른 계정으로 접속할 수 있다.
- 노드마다 필요한 Pod가 있으므로 노드 수가 늘면 시스템 Pod도 늘어난다.
- 애드온 설치와 애플리케이션의 권한 연결은 별도이다.

```plain text
공간 준비
→ 관리자와 작업 서버 준비
→ 필요한 기능 설치
→ 올바른 계정으로 연결 확인
→ 지정한 네임스페이스에 앱 배포
```

#부트캠프 #멀티캠퍼스부트캠프 #AI캠퍼스 #AI에이전트엔지니어
