# Kubernetes 계정과 접속 설정, 진짜 쉽게 이해하기

## 먼저 이것만 기억하기

내 PC에서 Kubernetes에 접속하려면 세 가지가 필요하다.

```text
1. Kubernetes 서버 주소
2. ca.crt
3. TOKEN
```

쉽게 비유하면 다음과 같다.

```text
서버 주소 = 회사 위치
ca.crt    = 회사가 진짜인지 확인하는 회사 신분증
TOKEN     = 내가 들어갈 수 있다는 것을 증명하는 내 출입증
```

접속할 때는 서로 신분을 확인한다.

```text
내 kubectl: “이 서버가 진짜 Kubernetes 서버야?”
             └─ ca.crt로 확인

Kubernetes: “너는 들어올 권한이 있어?”
             └─ TOKEN으로 확인
```

## ca.crt와 TOKEN의 차이

| 항목 | 쉬운 의미 | 비밀 여부 |
|---|---|---|
| `ca.crt` | 서버가 진짜인지 확인하는 인증서 | 공개되어도 괜찮음 |
| `TOKEN` | 내가 누구인지 증명하는 로그인 키 | 다른 사람에게 보여주면 안 됨 |

한 문장으로 정리하면:

> `ca.crt`로 서버를 믿고, `TOKEN`으로 서버가 나를 믿게 한다.

## 이번 실습에서 하는 일

이번 실습의 목적은 Control Plane이 아닌 내 PC에서도 `kubectl`로 Kubernetes를 관리하는 것이다.

```text
Kubernetes 계정 생성
       ↓
관리자 권한 부여
       ↓
로그인 TOKEN 발급
       ↓
서버 주소와 ca.crt 준비
       ↓
내 PC의 kubectl에 등록
       ↓
내 PC에서 Kubernetes 관리
```

## 1. ServiceAccount 만들기

```bash
kubectl create serviceaccount practice
```

Kubernetes 안에 `practice`라는 계정을 만든다.

```text
ServiceAccount = Kubernetes에서 사용할 계정
```

쉽게 말하면 새 직원 계정을 만든 것이다. 아직 권한은 거의 없다.

## 2. 관리자 권한 주기

```bash
kubectl create clusterrolebinding practice-cluster-admin \
  --serviceaccount=default:practice \
  --clusterrole=cluster-admin
```

`practice` 계정에 Kubernetes 전체 관리자 권한을 준다.

```text
practice 계정 + cluster-admin
              =
전체 관리자 계정
```

쉽게 말하면 새 직원에게 모든 문을 열 수 있는 마스터키를 준 것이다.

실습에서는 편하지만 실제 운영에서는 너무 강한 권한이므로 주의해야 한다.

## 3. TOKEN 만들기

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: practice-token
  annotations:
    kubernetes.io/service-account.name: practice
type: kubernetes.io/service-account-token
EOF
```

`practice` 계정이 로그인할 때 사용할 토큰을 만든다.

```text
practice-token Secret
└─ practice 계정의 로그인 키
```

토큰을 꺼내는 명령은 다음과 같다.

```bash
TOKEN=$(kubectl get secret practice-token \
  -o jsonpath='{.data.token}' | base64 --decode)

echo "$TOKEN"
```

이 명령은 다음 순서로 작동한다.

```text
Secret 가져오기
      ↓
token 값만 선택
      ↓
읽을 수 있는 원래 값으로 변환
      ↓
TOKEN 변수에 저장
```

이 TOKEN은 관리자 출입증이므로 다른 사람에게 보내면 안 된다.

## 4. ca.crt 가져오기

```bash
kubectl get configmap -n kube-public kube-root-ca.crt \
  -o jsonpath='{.data.ca\.crt}' > ca.crt
```

Kubernetes 서버를 확인할 `ca.crt` 파일을 만든다.

```text
TOKEN  = 내 신분을 서버에 증명
ca.crt = 서버의 신분을 내가 확인
```

`ca.crt`는 비밀번호가 아니라 공개 인증서다.

## Secret과 ConfigMap 차이

```text
Secret    = 토큰이나 비밀번호처럼 숨겨야 하는 값
ConfigMap = 일반 설정이나 공개 정보
```

이번 실습에서는:

```text
TOKEN  → Secret에서 가져옴
ca.crt → ConfigMap에서 가져옴
```

## 5. kubeconfig에 서버 등록하기

`kubeconfig`는 `kubectl`의 접속 정보 파일이다.

```text
kubeconfig
├─ 접속할 Kubernetes 서버
├─ 서버 확인용 ca.crt
└─ 로그인용 TOKEN
```

먼저 서버 주소를 등록한다.

```bash
kubectl config set-cluster practice-cluster \
  --server=https://KUBERNETES_API_SERVER:6443
```

쉽게 말하면 회사 주소를 저장하는 것이다.

다음으로 CA 인증서를 등록한다.

```bash
kubectl config set-cluster practice-cluster \
  --certificate-authority=/path/to/ca.crt
```

쉽게 말하면 진짜 회사인지 확인할 회사 신분증을 저장하는 것이다.

## 6. TOKEN 등록하기

```bash
kubectl config set-credentials practice-user \
  --token=YOUR_TOKEN
```

내 로그인 출입증을 `practice-user`라는 이름으로 저장한다.

```text
practice-user
└─ practice 계정의 TOKEN
```

`YOUR_TOKEN`에는 실제로 발급받은 긴 토큰 문자열을 넣는다.

## 7. Context 만들기

```bash
kubectl config set-context practice-context \
  --cluster=practice-cluster \
  --user=practice-user
```

Context는 서버 정보와 사용자 정보를 한 세트로 묶은 것이다.

```text
practice-context
├─ practice-cluster = 접속할 서버
└─ practice-user    = 사용할 로그인 정보
```

쉽게 말하면:

> “이 회사에 이 출입증으로 들어가겠다”라는 접속 설정이다.

## 8. 사용할 Context 선택하기

```bash
kubectl config use-context practice-context
```

앞으로 `kubectl` 명령을 `practice-cluster`로 보내겠다는 뜻이다.

```text
kubectl get pods
       ↓
현재 Context 확인
       ↓
선택된 Kubernetes에 명령 전달
```

## 9. 연결 확인하기

현재 선택된 Context 확인:

```bash
kubectl config current-context
```

현재 접속 설정 확인:

```bash
kubectl config view --minify
```

실제 서버 연결 확인:

```bash
kubectl cluster-info
```

## 전체를 한 번에 보기

```text
ServiceAccount 생성
        ↓
cluster-admin 권한 부여
        ↓
TOKEN 발급
        ↓
ca.crt 저장
        ↓
서버 주소 등록
        ↓
TOKEN 등록
        ↓
Context로 서버와 사용자 연결
        ↓
내 PC에서 kubectl 사용
```

## 용어 최종 정리

| 용어 | 정말 쉬운 뜻 |
|---|---|
| ServiceAccount | Kubernetes 계정 |
| ClusterRoleBinding | 계정과 권한을 연결하는 것 |
| TOKEN | 내 로그인 출입증 |
| `ca.crt` | 서버의 신분증 |
| Cluster | 접속할 Kubernetes 서버 정보 |
| Credentials | 내 로그인 정보 |
| Context | 서버와 로그인 정보를 묶은 접속 설정 |
| kubeconfig | 위 설정들을 저장하는 파일 |

## 보안 주의

지금 TOKEN은 `cluster-admin` 권한을 가진 관리자 출입증이다.

- TOKEN을 다른 사람에게 보내지 않는다.
- TOKEN이 보이는 화면을 공유하지 않는다.
- GitHub에 TOKEN을 올리지 않는다.
- 실습이 끝나면 불필요한 토큰과 권한을 삭제한다.

최신 Kubernetes에서는 오래 유지되는 Secret 토큰보다 만료되는 임시 토큰이 더 안전하다.

```bash
kubectl create token practice
```

## 마지막 한 문장

> 내 PC의 `kubectl`에 Kubernetes 서버 주소, 서버 확인용 `ca.crt`, 내 로그인용 `TOKEN`을 저장하고 Context로 묶는 과정이다.

---

## 실습 오류와 헷갈린 점

### 1. clusters[0]이 잘못된 API 서버를 선택

강의 환경에는 클러스터가 하나였지만 로컬 kubeconfig에는 여러 클러스터가 있었다. `clusters[0]`이 EC2가 아닌 `127.0.0.1:58584`의 로컬 클러스터를 선택했다.

| 현상 | 원인 | 대응 | 결과 |
|---|---|---|---|
| API 호출 `401 Unauthorized` | EC2 TOKEN을 다른 로컬 API 서버에 전송 | 현재 Context만 선택하도록 `--minify` 사용 | EC2 Control Plane 주소 확인 |

```bash
kubectl config view --raw --minify \
  -o jsonpath='{.clusters[0].cluster.server}'
```

TOKEN은 정상이었지만 엉뚱한 서버에 보낸 것이 원인이었다.

### 2. 401 Unauthorized를 TOKEN 문제로 착각

처음에는 `401 Unauthorized`가 TOKEN 자체의 문제라고 생각했다. 하지만 TOKEN 길이는 정상이었고, 요청을 보낸 API 서버 주소가 잘못된 것이 원인이었다.

오류 메시지만 보지 않고 **TOKEN, Context, API 서버 주소를 함께 확인**해야 했다.

### 배운 점

- ServiceAccount TOKEN과 CA 인증서는 역할이 다르다.
- 여러 kubeconfig 항목이 있으면 `--minify`로 현재 Context를 선택한다.
