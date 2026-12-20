# Kubernetes 직접 구축, 쉽게 이해하기

## 결론

Kubernetes를 직접 구축할 때 명령어를 전부 외울 필요는 없다.  
**전체 순서를 이해하고, 필요한 명령은 공식 문서에서 검색하면 된다.**

실제 개발자도 보통 다음 과정으로 작업한다.

```text
검색 → 공식 문서 확인 → 테스트 → 명령 저장·자동화
```

## 전체 구축 순서

```text
1. terraform init으로 Terraform 준비
2. terraform apply로 EC2 서버와 네트워크 생성
3. 모든 서버에 containerd 설치
4. 모든 서버에 Kubernetes 도구 설치
5. kubeadm init으로 Control Plane 생성
6. kubeadm join으로 Worker 연결
7. CNI를 설치해 Pod 네트워크 연결
8. kubectl로 Pod와 앱 배포
```

각 단계의 의미는 다음과 같다.

1. **Terraform 준비**: `terraform init`으로 현재 폴더에서 Terraform을 사용할 준비를 한다.
2. **서버 생성**: `terraform apply`로 EC2, 보안 그룹, IAM 같은 AWS 자원을 만든다.
3. **컨테이너 준비**: 모든 서버에 `containerd`를 설치한다.
4. **Kubernetes 설치**: 모든 서버에 `kubelet`, `kubeadm`, `kubectl`을 설치한다.
5. **관리자 서버 만들기**: Control Plane에서 `kubeadm init`을 실행한다.
6. **Worker 연결**: 각 Worker에서 `kubeadm join`을 실행한다.
7. **Pod 네트워크 설치**: Flannel 같은 CNI를 설치해 Pod끼리 통신할 길을 만든다.
8. **앱 배포**: `kubectl`로 Deployment, Service, Pod 등을 만든다.

## 헷갈리기 쉬운 두 가지 init

`terraform init`과 `kubeadm init`은 이름만 비슷하고 하는 일이 완전히 다르다.

| 명령 | 실행하는 곳 | 의미 |
|---|---|---|
| `terraform init` | 내 컴퓨터의 Terraform 폴더 | Terraform을 실행할 준비를 한다. 서버를 생성하지는 않는다. |
| `kubeadm init` | Control Plane 서버 | Kubernetes 관리자 시스템을 만든다. |

실제로 AWS 서버를 생성하는 명령은 다음 명령이다.

```bash
terraform apply
```

전체 관계를 한 번에 보면 다음과 같다.

```text
terraform init
  → Terraform 준비

terraform apply
  → AWS에 EC2 서버 생성

containerd 설치
  → 컨테이너 실행 준비

kubelet, kubeadm, kubectl 설치
  → Kubernetes 사용 준비

kubeadm init
  → Control Plane 생성

kubeadm join
  → Worker 연결

CNI 설치
  → Pod끼리 통신할 네트워크 생성

kubectl apply
  → 실제 Pod와 앱 배포
```

## Pod를 연결한다는 말의 정확한 의미

Pod를 사람이 하나씩 직접 연결하는 것은 아니다. Flannel 같은 **CNI(Container Network Interface)**를 설치하면 CNI가 Pod마다 IP를 주고 통신할 길을 만든다.

```text
Pod A → CNI가 만든 네트워크 → Pod B
```

따라서 “Pod를 연결한다”는 말은 정확히는 **CNI를 설치해서 Pod 네트워크를 구성한다**는 뜻이다.

## 한 문장으로 정리

> Terraform으로 AWS 서버를 만들고, containerd와 Kubernetes를 설치한 다음, Control Plane을 만들고 Worker를 연결한 뒤, CNI로 Pod 네트워크를 구성하고 앱을 배포한다.

## Kubernetes 도구 3개의 역할

| 도구 | 쉬운 의미 | 주요 역할 |
|---|---|---|
| `kubelet` | 현장 작업자 | 각 서버에서 Pod를 실제로 실행한다. |
| `kubeadm` | 설치 기사 | 클러스터를 만들고 Worker를 참가시킨다. |
| `kubectl` | 리모컨 | Kubernetes에 관리 명령을 전달한다. |

`kubectl`만으로는 클러스터를 만들거나 Pod를 직접 실행할 수 없다.

```text
kubectl로 명령
      ↓
Control Plane이 판단
      ↓
Worker의 kubelet이 Pod 실행
```

## 구축 방법 두 가지

### 1. kubeadm으로 직접 구축

지금 실습하는 방법이다.

```text
Terraform → EC2와 네트워크 생성
kubeadm   → Kubernetes 클러스터 생성
kubectl   → 클러스터 관리 및 앱 배포
```

장점은 Kubernetes가 어떻게 움직이는지 자세히 배울 수 있다는 것이다.  
단점은 설치, 업데이트, 장애 복구를 직접 해야 한다는 것이다.

비유하면 **재료를 준비해서 집을 직접 짓는 방식**이다.

### 2. Amazon EKS 사용

AWS가 Kubernetes의 Control Plane을 관리해주는 방식이다.

```text
AWS → Control Plane 관리
나  → Worker와 앱 관리
```

직접 관리할 부분이 줄어들지만 AWS 설정과 비용을 확인해야 한다.

비유하면 **기본 골조가 완성된 집을 이용하는 방식**이다.

## 무엇을 검색하면 될까?

처음부터 모든 내용을 한 번에 검색하지 말고, 현재 단계에 맞는 내용을 검색한다.

```text
Kubernetes kubeadm install Ubuntu 공식 문서
Kubernetes create cluster kubeadm 공식 문서
Kubernetes CNI 설치 공식 문서
AWS EKS 시작 공식 문서
Terraform AWS EKS 공식 문서
```

블로그의 오래된 명령은 현재 버전과 맞지 않을 수 있다. 가능하면 다음 공식 문서를 먼저 확인한다.

- [Kubernetes kubeadm 클러스터 생성](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Amazon EKS 시작하기](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html)

## 무엇을 기억해야 할까?

명령어 자체보다 **지금 어떤 단계인지**를 기억하면 된다.

```text
서버를 준비하는 중인가?
Kubernetes를 설치하는 중인가?
Control Plane을 만드는 중인가?
Worker를 연결하는 중인가?
앱을 배포하는 중인가?
```

한 번 성공한 명령은 Markdown 문서나 스크립트로 저장하고 다음 구축 때 재사용한다.

## 지금 실습의 의미

현재 실습은 Kubernetes를 운영하기 전에 내부 구조를 직접 경험하는 과정이다.

```text
EC2 3대 준비
   ↓
Control Plane 1대 생성
   ↓
Worker 2대 연결
   ↓
Pod 네트워크 설치
   ↓
앱 배포 실습
```

지금 단계에서는 명령을 외우는 것보다, 각 명령이 위 과정 중 어디에 해당하는지 이해하는 것이 더 중요하다.

---

## 실습 오류와 헷갈린 점

### 1. 기본 서브넷이 없어 EC2 생성 실패

`terraform apply` 중 EC2를 배치할 기본 서브넷을 찾지 못했다.

| 현상 | 원인 | 대응 | 결과 |
|---|---|---|---|
| `No subnets found for the default VPC` | 기본 VPC에 기본 서브넷이 없음 | 서울 리전에 기본 서브넷 생성 | 다음 Apply에서 EC2 생성 단계 진행 |

Terraform은 성공한 IAM과 보안 그룹을 state에 기록하므로 앞에서 생성된 자원을 직접 지울 필요가 없었다.

### 2. t3.medium 무료 티어 제한

| 현상 | 원인 | 대응 | 결과 |
|---|---|---|---|
| `The specified instance type is not eligible for Free Tier` | 현재 계정에서 `t3.medium` 사용이 제한됨 | `main.tf`의 인스턴스 유형을 `t3.small`로 변경 | 기본 Kubernetes 실습 진행 가능 |

`t3.small`은 최소 수준이므로 Pod를 많이 실행하면 메모리가 부족할 수 있다. 실습이 끝나면 비용 방지를 위해 Terraform 자원을 정리한다.

```bash
aws-vault exec mfa -- terraform destroy
```

### 3. conntrack 누락

| 현상 | 원인 | 대응 | 결과 |
|---|---|---|---|
| `conntrack not found in system path` | Kubernetes 네트워크 연결 추적 도구가 설치되지 않음 | 모든 노드에 `conntrack` 설치 | kubeadm 사전 검사 통과 |

```bash
sudo apt install -y conntrack
```

Control Plane뿐 아니라 Join을 실행하는 Worker에도 설치해야 했다.

### 4. Control Plane과 Worker 버전 불일치

| 현상 | 원인 | 대응 | 결과 |
|---|---|---|---|
| Worker Join 실패 | Control Plane은 `v1.31.14`, Worker는 `v1.34.13` | Worker의 kubelet, kubeadm, kubectl을 `v1.31.14`로 맞춤 | Worker Join 성공 |

새 Worker를 참가시킬 때는 Control Plane을 만들 때 사용한 kubeadm 버전과 맞추는 것이 안전하다.

### 5. Worker에서 kubectl 실행 시 localhost 오류

Worker는 클러스터에 정상 참가했지만 관리자 kubeconfig가 없었다. 따라서 `kubectl`이 API 서버를 찾지 못하고 `localhost:8080`으로 요청했다.

```text
kubeadm join 성공 = Worker 등록 완료
kubectl 사용 가능 = 별도의 kubeconfig 필요
```

노드 조회는 Control Plane 또는 kubeconfig를 설정한 로컬 PC에서 실행했다.

### 배운 점

- `terraform init`은 도구 준비이고 `terraform apply`가 실제 AWS 자원을 생성한다.
- `kubeadm init`은 Control Plane을 만들고 `kubeadm join`은 Worker를 등록한다.
- Worker를 추가할 때는 Control Plane과 Kubernetes 도구 버전을 맞춘다.
