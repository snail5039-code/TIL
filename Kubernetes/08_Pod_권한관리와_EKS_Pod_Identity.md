# Pod 권한관리와 EKS Pod Identity, 쉽게 이해하기

## [TIL] 이 Pod의 앱이 S3를 사용해도 되는지 정하기

강의 5.3.5를 바탕으로 애플리케이션에 AWS 권한을 주는 방법을 정리했다. **Pod Identity는 특정 ServiceAccount를 사용하는 Pod가 IAM 역할의 권한으로 AWS 서비스를 이용하도록 연결하는 기능**이다.

예를 들어 사진 저장 앱에 S3 업로드 권한을 연결한다. 앱 코드에 고정 액세스 키를 넣는 대신 임시 인증 정보를 받는다.

```mermaid
flowchart TD
    A[1. Pod가 ServiceAccount 사용] --> B[2. Association이 IAM 역할과 연결]
    B --> C[3. AWS SDK가 로컬 Agent에 인증 정보 요청]
    C --> D[4. Agent가 EKS Auth API 호출]
    D --> E[5. 임시 인증 정보를 SDK에 전달]
    E --> F[6. 앱이 허용된 AWS API 호출]
```

```plain text
1. 앱 Pod가 지정한 ServiceAccount를 사용함
→ 2. ServiceAccount와 IAM 역할의 연결을 확인함
→ 3. 앱의 AWS SDK가 Agent에 인증 정보를 요청함
→ 4. Agent가 EKS Auth를 통해 임시 인증 정보를 받음
→ 5. SDK가 그 인증 정보를 사용함
→ 6. S3 등 허용된 AWS 서비스에 요청함
```

---

## 1. 노드 역할만 사용하면 무엇이 문제인가?

노드 역할은 원래 EC2 워커가 AWS 작업을 할 때 사용하는 역할이다. 여러 앱이 노드 역할의 인증 정보를 사용하면, 한 앱에 필요한 권한을 다른 앱도 사용할 위험이 있다.

**모든 Pod에 노드 역할이 자동으로 복사된다는 뜻은 아니다.** IMDS 접근 가능 여부와 SDK의 인증 정보 선택에 따라 달라진다. 노드 자격 증명 접근을 제한하고 앱별 역할을 분리하는 이유이다.

| 앱 | 필요한 권한 | 다른 앱에도 주면 생기는 문제 |
| --- | --- | --- |
| 사진 저장 앱 | 지정한 S3 버킷에 업로드 | 조회 전용 앱도 파일을 올릴 수 있음 |
| 조회 앱 | 지정한 데이터 읽기 | 쓰기·삭제 권한까지 주면 과도함 |

노드와 앱 역할을 분리하면 앱의 권한을 바꿀 때 노드 전체의 역할을 수정하지 않아도 된다.

---

## 2. 연결에 필요한 구성 요소

| 구성 요소 | 쉬운 의미 |
| --- | --- |
| ServiceAccount | Pod가 사용하는 Kubernetes 계정 이름 |
| IAM 역할 | AWS에서 사용할 수 있는 권한을 담는 역할 |
| 권한 정책(Permissions Policy) | S3 읽기·쓰기처럼 허용된 AWS 작업 목록 |
| 신뢰 정책(Trust Policy) | 누가 이 역할을 맡을 수 있는지 지정 |
| Pod Identity Association | 클러스터·namespace·ServiceAccount와 역할 ARN의 연결표 |
| Pod Identity Agent | 노드에서 앱에 임시 인증 정보를 전달하는 프로그램 |
| 지원되는 AWS SDK/CLI | Agent의 인증 정보를 받아 실제 AWS API를 호출 |

**Agent 설치 + 역할 + 연결표 + 올바른 ServiceAccount를 사용하는 Pod + 지원 SDK가 함께 필요하다.** 설치만 해서는 모든 Pod에 권한이 생기지 않는다. [AWS 역할 연결 설명](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html)

같은 `practice`라는 이름이어도 `default/practice`와 `kube-system/practice`는 다른 계정이다. Association의 namespace도 실제 Pod와 일치해야 한다.

---

## 3. IAM 역할의 신뢰 정책 읽기

아래는 강의 정책의 핵심 구조를 AWS 공식 기본 예시에 맞춰 정리한 것이다. `pods.eks.amazonaws.com` 서비스가 역할을 맡도록 허용한다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "pods.eks.amazonaws.com"
      },
      "Action": [
        "sts:AssumeRole",
        "sts:TagSession"
      ]
    }
  ]
}
```

`AssumeRole`은 역할을 맡는 것, `TagSession`은 인증 세션에 정보를 붙이는 것이다. **이 정책만으로 S3 권한이 생기지는 않는다.** S3 작업과 대상 버킷을 허용하는 권한 정책도 역할에 연결해야 한다.

강의의 계정·클러스터 placeholder를 그대로 쓰지 않는다. 실제 구성을 제한할 때는 공식 문서의 지원 조건 키와 namespace·ServiceAccount 등의 세션 태그 조건을 확인한다. [AWS 신뢰 정책 설명](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-role.html)

---

## 4. 실제로 인증 정보는 어떻게 전달되는가?

### 4-1. Association 생성

강의의 `CreatePodIdentityAssociation`은 AWS API에 연결표를 저장하는 작업이다. ServiceAccount 자체를 만들거나 앱을 배포하는 작업은 아니다.

아래는 API에 대응하는 **보충 CLI 예시**이다. IAM 역할·권한 정책과 해당 ServiceAccount를 준비한 뒤 실제 값으로 바꿔 사용한다. 문서를 작성하면서 이 명령을 실행하지 않았다.

```bash
aws eks create-pod-identity-association \
  --region ap-northeast-2 \
  --cluster-name dev-cacoabank-cluster \
  --namespace default \
  --service-account practice \
  --role-arn arn:aws:iam::YOUR_ACCOUNT_ID:role/YOUR_POD_ROLE
```

Pod의 `spec.serviceAccountName`도 `practice`여야 한다. Pod Identity는 IRSA처럼 ServiceAccount의 역할 ARN annotation으로 연결하지 않는다.

### 4-2. 새 Pod에 접속 정보 추가

연결된 ServiceAccount를 사용하는 새 Pod가 생성될 때 EKS가 필요한 환경변수와 토큰 볼륨을 추가한다. 강의의 핵심 환경변수는 다음과 같다.

```yaml
env:
  - name: AWS_CONTAINER_CREDENTIALS_FULL_URI
    value: http://169.254.170.23/v1/credentials
  - name: AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE
    value: /var/run/secrets/pods.eks.amazonaws.com/serviceaccount/eks-pod-identity-token
```

첫 번째는 인증 정보를 요청할 Agent 주소, 두 번째는 요청 시 사용할 Pod 토큰 파일 위치이다. 주소를 내 PC 브라우저에서 열어 쓰는 기능이 아니다.

토큰 볼륨은 `serviceAccountToken`을 projection하며 audience는 `pods.eks.amazonaws.com`이다. 이 토큰 자체가 S3 액세스 키는 아니다. 기존 Pod에는 새 주입 설정이 자동 소급되지 않으므로, 연결 후 필요하면 해당 앱 Pod를 재생성한다.

### 4-3. Agent와 EKS Auth가 처리

앱의 SDK는 노드 로컬 Agent 엔드포인트에 요청한다. Agent가 Pod 토큰과 자신의 노드 역할 인증을 사용해 **EKS Auth의 `AssumeRoleForPodIdentity` API**를 호출하고, 받은 임시 인증 정보를 앱에 전달한다.

Agent가 자체적으로 IAM 키를 생성하는 것은 아니다. `pod-id-link0`는 Agent가 사용하는 로컬 인터페이스이며, `169.254.170.23`은 EC2 IMDS 주소 `169.254.169.254`와 다르다. 노드 역할에도 `eks-auth:AssumeRoleForPodIdentity` 권한이 필요하다. [AWS 동작 설명](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-how-it-works.html)

### 4-4. SDK 버전과 인증 우선순위

단순히 ‘2023년 이후 버전’이라고만 판단하지 않는다. 언어별 최소 지원 버전을 공식 표에서 확인한다. 예를 들어 문서 확인 시 Boto3/botocore는 1.34.41 이상, AWS CLI v2는 2.15.0 이상이다. [AWS SDK 지원 표](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-minimum-sdk.html)

SDK는 기본 인증 정보 탐색 순서에서 사용 가능한 값을 선택한다. 앱에 별도 액세스 키가 설정돼 있으면 Pod Identity보다 먼저 선택될 수 있으므로 실제 사용 주체를 확인한다.

---

## 5. RBAC·Access Entry·Pod Identity 차이

| 설정 | 누가 무엇을 하는 권한인가? | 예시 |
| --- | --- | --- |
| RoleBinding / ClusterRoleBinding | Kubernetes 계정이 Kubernetes API를 사용하는 권한 | Pod 목록 조회·생성 |
| EKS Access Entry + 접근 정책 | IAM 사용자·역할이 Kubernetes 클러스터에 들어오는 권한 | 내 PC의 admin이 노드 조회 |
| EKS Pod Identity | Pod의 앱이 IAM 역할로 AWS API를 사용하는 권한 | 앱이 S3 파일 업로드 |
| VPC CNI | 통신 경로와 IP 구성 | Pod가 네트워크로 요청을 보낼 수 있도록 연결 |

**통신할 길이 있는 것과 AWS 서비스가 작업을 허용하는 것은 별개**이다. CNI가 정상이어도 S3 권한이 없으면 요청은 거부된다.

IRSA도 ServiceAccount와 IAM 역할을 연결하는 방법이다. IRSA는 IAM OIDC 제공자와 웹 자격 증명 방식, Pod Identity는 EKS Association과 Agent를 사용한다. 이 문서는 강의 범위에 맞춰 Pod Identity를 중심으로 다룬다.

---

## 6. 헷갈린 점과 확인 방법

처음에는 `eks-pod-identity-agent`가 Running이면 앱의 AWS 권한도 준비된 것으로 생각하기 쉽다. 하지만 화면에서 확인한 것은 Agent 실행 상태까지이며, 앱 역할 연결과 S3 접근 성공은 따로 확인해야 한다.

| 확인할 항목 | 의미 |
| --- | --- |
| Agent가 노드별 Running인가? | 인증 정보를 전달할 프로그램 준비 |
| Association의 namespace·ServiceAccount가 일치하는가? | 올바른 앱 계정과 역할 연결 |
| 역할 신뢰 정책이 맞는가? | 역할을 맡을 수 있는 조건 충족 |
| 역할에 원하는 AWS 작업 권한이 있는가? | S3 등 실제 서비스 접근 허용 |
| Pod가 올바른 ServiceAccount로 새로 생성됐는가? | 필요한 환경변수·볼륨 주입 |
| 지원 SDK와 기본 인증 체인을 사용하는가? | Agent의 인증 정보 사용 가능 |

다음은 보충 조회 명령이다. 마지막 명령은 awscli가 설치된 실습용 Pod 안에서 실행한다.

```bash
kubectl -n kube-system get pods -l app.kubernetes.io/name=eks-pod-identity-agent
aws eks list-pod-identity-associations --region ap-northeast-2 --cluster-name dev-cacoabank-cluster
```

```bash
aws sts get-caller-identity
```

Agent Pod의 label은 설치 구성에 따라 다를 수 있으므로 목록이 비면 `kubectl -n kube-system get pods`로 이름도 확인한다. 앱 Pod 안에서 조회한 ARN이 의도한 assumed-role인지 확인하고, 실제 대상 서비스 호출로 권한 범위를 검증한다. 내 PC에서 같은 명령을 실행하면 내 PC의 AWS 계정이 조회된다.

---

## 오늘 배운 것 정리

- Pod Identity는 앱이 AWS 서비스를 사용할 인증 정보를 받는 방식이다.
- 노드 역할과 앱 역할은 목적이 다르다.
- 연결 단위는 클러스터·namespace·ServiceAccount이다.
- 신뢰 정책과 실제 서비스 권한 정책은 서로 다르다.
- Agent 설치만으로 AWS 접근 권한이 완성되지 않는다.
- Agent는 EKS Auth에서 받은 임시 인증 정보를 전달한다.
- RBAC는 Kubernetes API 권한, Pod Identity는 AWS API 권한이다.
- 최종 확인은 앱 Pod 내부에서 수행한다.

```plain text
앱에 필요한 AWS 작업 결정
→ IAM 역할과 정책 준비
→ ServiceAccount와 Association 연결
→ 해당 ServiceAccount로 새 Pod 생성
→ 앱 내부에서 실제 인증 주체와 작업 권한 확인
```

#부트캠프 #멀티캠퍼스부트캠프 #AI캠퍼스 #AI에이전트엔지니어
