# CNI, Flannel, Cilium 쉽게 이해하기

## 한 줄 요약

> 이번 실습은 Pod끼리 통신할 길을 만들고, 그 길에서 발생하는 통신을 관찰해본 과정이다.

## 왜 CNI가 필요할까?

Kubernetes에는 여러 서버와 여러 Pod가 있다. 서로 다른 서버에 있는 Pod끼리 통신하려면 내부 네트워크가 필요하다.

```text
Worker 1의 Pod A
       ↓
    CNI 네트워크
       ↓
Worker 2의 Pod B
```

CNI는 Pod마다 IP 주소를 주고, Pod 사이에 통신할 길을 만들어준다.

쉽게 비유하면 다음과 같다.

```text
Pod = 집
CNI = 집과 집 사이의 도로망
```

## kubeadm join과 CNI의 차이

둘 다 연결 작업이지만 연결하는 대상이 다르다.

| 작업 | 연결하는 대상 | 쉬운 의미 |
|---|---|---|
| `kubeadm join` | Control Plane과 Worker 서버 | 건물을 하나의 회사로 등록 |
| CNI 설치 | Pod와 Pod | 건물 사이에 도로와 통신망 설치 |

```text
kubeadm join → 서버 연결
CNI 설치     → Pod 네트워크 연결
```

## Flannel이란?

Flannel은 기본적인 Pod 네트워크를 만들어주는 가벼운 CNI 프로그램이다.

```text
Flannel = 설치하기 쉬운 기본 도로
```

이번 실습에서는 Flannel을 설치한 뒤 테스트용 Pod 두 개를 만들고 `ping`을 보내 통신 여부를 확인했다.

```text
pod1 → ping → pod2
```

## 왜 Flannel을 삭제했을까?

Flannel에 문제가 있어서 지운 것이 아니다. 다른 CNI인 Cilium도 사용해보기 위해 교체한 것이다.

```text
Flannel 설치 및 통신 테스트
          ↓
Flannel 삭제
          ↓
Cilium 설치
```

`flannel.1`은 Flannel이 각 서버에 만든 가상 네트워크 장치다. Flannel을 완전히 초기화할 때 이 장치도 삭제한다.

## Cilium이란?

Cilium도 Pod 네트워크를 만들어주는 CNI 프로그램이다. Flannel보다 네트워크 보안과 관찰 기능이 많다.

```text
Flannel = 단순한 기본 도로
Cilium  = 보안과 관제 기능이 추가된 도로
```

이번 실습에서는 Helm을 이용해 Cilium을 설치했다.

- Cilium이 Pod에 IP를 할당한다.
- 서로 다른 Worker의 Pod를 연결한다.
- 네트워크 정책을 적용할 수 있다.
- Hubble과 연결해 통신 상태를 관찰할 수 있다.

## Helm은 무엇일까?

Helm은 Kubernetes용 프로그램 설치 도구다.

```text
apt가 Ubuntu 프로그램을 설치
Helm이 Kubernetes 프로그램을 설치
```

이번 실습에서는 Helm으로 Cilium, Hubble Relay, Hubble UI를 한 번에 설치했다.

## Hubble은 무엇일까?

Hubble은 Cilium 네트워크를 관찰하는 도구다.

```text
Cilium = Pod 통신 도로
Hubble = 그 도로를 관찰하는 CCTV
```

Hubble로 확인할 수 있는 내용은 다음과 같다.

- 어떤 Pod가 어떤 Pod와 통신하는지
- 통신이 허용됐는지 차단됐는지
- 어느 구간에서 네트워크 오류가 발생했는지
- 서비스 사이의 연결 관계

Hubble Relay는 여러 서버의 통신 정보를 모으고, Hubble UI는 그 정보를 웹 화면으로 보여준다.

```text
각 서버의 Cilium
       ↓
Hubble Relay가 정보 수집
       ↓
Hubble UI가 화면에 표시
```

## Cilium CLI는 무엇일까?

Cilium CLI는 설치된 Cilium을 확인하고 관리하는 명령 도구다.

```bash
cilium status
```

위 명령으로 Cilium, Operator, Hubble Relay 등의 상태를 확인할 수 있다.

Cilium CLI는 네트워크 본체가 아니라 Cilium을 확인하는 리모컨에 가깝다.

## 이번 실습의 전체 흐름

```text
1. kubeadm join으로 Worker 서버 연결
2. Flannel 설치
3. 테스트 Pod 생성
4. Pod끼리 ping 테스트
5. Flannel 삭제
6. Helm 설치
7. Cilium 설치
8. Hubble Relay와 UI 설치
9. Cilium과 Hubble 상태 확인
```

## 최종 정리

```text
kubeadm join = 서버들을 하나의 클러스터로 연결
CNI          = Pod끼리 통신할 내부 네트워크 생성
Flannel      = 단순하고 가벼운 CNI
Cilium       = 보안과 관찰 기능이 많은 CNI
Hubble       = Cilium 네트워크를 보는 관찰 도구
Helm         = Kubernetes 프로그램 설치 도구
```

이번 실습의 핵심은 **Flannel과 Cilium으로 Pod 네트워크를 직접 구성하고, Hubble로 통신 상태까지 확인해보는 것**이다.

---

## 실습 오류와 헷갈린 점

### 1. kubeadm join이면 Pod 네트워크까지 연결된다고 착각

처음에는 `kubeadm join`으로 서버를 연결하면 Pod 네트워크까지 모두 연결된다고 생각했다. 하지만 서버 등록과 Pod 네트워크 구성은 다른 단계이므로 CNI가 별도로 필요했다.

```text
kubeadm join = Control Plane과 Worker 서버 연결
CNI 설치     = 서로 다른 Pod 사이의 네트워크 연결
```

같은 Pod 안의 컨테이너는 하나의 IP를 공유해 `localhost`로 통신한다. CNI는 서로 다른 Pod, 특히 다른 Worker에 있는 Pod끼리 통신할 길을 만든다.

### 2. Hubble Relay와 UI 준비 실패

| 현상 | 원인 | 대응 | 결과 |
|---|---|---|---|
| Hubble Relay `0/1`, UI `1/2` | Cilium Agent와 내부 DNS가 준비되기 전에 Hubble이 연결 시도 | Endpoint와 Cilium 설정 확인 후 Hubble Deployment 재시작 | Relay `1/1`, UI `2/2` Running |

```bash
kubectl -n kube-system rollout restart deployment/hubble-relay deployment/hubble-ui
cilium status --wait
```

Cilium 핵심 네트워크가 정상이고 Hubble만 실패했다면 클러스터 전체를 다시 만들 필요는 없었다.

### 3. system과 kube-system

Kubernetes 핵심 Pod가 들어 있는 네임스페이스의 정확한 이름은 `kube-system`이다.

```bash
kubectl get pods -n kube-system
```

### 배운 점

- CNI는 서로 다른 Pod 사이의 네트워크를 구성한다.
- Cilium과 Hubble은 핵심 네트워크와 관찰 기능을 나눠 확인해야 한다.
