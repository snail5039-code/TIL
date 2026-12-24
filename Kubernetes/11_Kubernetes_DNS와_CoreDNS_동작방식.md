# Kubernetes 11. Kubernetes DNS와 CoreDNS 동작방식

## [TIL] 오늘 한 일을 한 문장으로 요약하기

Kubernetes 환경에서 수시로 바뀌는 Pod IP 대신 도메인 이름으로 통신하기 위해 **CoreDNS**가 내부 DNS 레코드를 관리하고, `kubelet`이 Pod의 `/etc/resolv.conf`와 `dnsPolicy`를 통해 이름 해석 순서를 제어하는 동작 방식을 정리했다.

```plain text
Pod 내 도메인 질의 → /etc/resolv.conf (nameserver, search, ndots) → CoreDNS → 내부 레코드(Service/Pod) 응답 또는 외부 DNS 포워딩
```

---

## 1. Kubernetes 내부 도메인(FQDN) 규칙

Kubernetes 클러스터에서는 Pod가 수시로 생성되고 삭제되면서 IP 주소가 계속 바뀐다. 따라서 IP를 직접 외우거나 하드코딩하지 않고, 내부 DNS 서버를 통해 **도메인 네임(Domain Name)**으로 접근한다.

- **Service 레코드**: `{service name}.{namespace}.svc.cluster.local`
  - 예시: `june.default.svc.cluster.local` (`default` 네임스페이스의 `june` 서비스)
- **Pod 레코드**: `{Pod IP(점을 하이픈(-)으로 치환)}.{namespace}.pod.cluster.local`
  - 예시: `10-1-5-11.default.pod.cluster.local` (IP가 `10.1.5.11`인 Pod)

두 대상 모두 A/AAAA 레코드(Record)가 자동으로 생성되고 관리된다.

---

## 2. CoreDNS의 역할과 주요 기능

**CoreDNS**는 Kubernetes 클러스터의 기본 DNS 서버로 동작하며, **플러그인(Plugin) 기반 아키텍처**로 다양한 DNS 기능을 제공한다.

- **서비스 디스커버리(Service Discovery)**: Service와 Pod가 생성되면 해당 DNS 레코드를 자동으로 생성하고 클러스터 내 DNS 쿼리를 처리한다.
- **외부 DNS 포워딩(Forwarding)**: `google.com`처럼 클러스터 외부 도메인 질의는 업스트림(Upstream) 외부 DNS 서버로 전달한다.
- **DNS 캐싱(Caching)**: 자주 조회되는 도메인 응답을 캐싱해 조회 성능을 최적화한다.

---

## 3. Pod 내부 `/etc/resolv.conf` 구성

Pod가 생성되면 `kubelet`의 `clusterDNS` 설정에 맞춰 Pod 내부의 `/etc/resolv.conf` 파일이 자동으로 설정된다. 핵심 구성 요소는 3가지다.

### 3-1. nameserver

- DNS 쿼리를 보낼 DNS 서버의 IP 주소를 지정한다.
- 일반적으로 `kube-dns` 서비스의 **ClusterIP**가 설정된다.

### 3-2. search

- 짧은 도메인 이름만 입력했을 때 뒤에 자동으로 붙여볼 **검색 도메인 목록**이다.
- 보통 `{namespace}.svc.cluster.local`, `svc.cluster.local`, `cluster.local` 순서로 포함된다.
- 덕분에 같은 네임스페이스 안에 있는 서비스는 전체 FQDN 대신 `june`처럼 짧은 이름만으로도 접속할 수 있다.

### 3-3. options

- **`ndots`**: DNS 쿼리 시 도메인에 포함된 점(`.`)의 개수를 기준으로 검색 순서를 결정한다. Kubernetes 기본값은 **`5`**다.
  - 도메인에 포함된 점(`.`)이 5개 미만이면 `search` 목록을 먼저 붙여 조회한다.
  - 예시: `web-service`(점 0개, 5개 미만) 조회 순서
    1. `web-service.default.svc.cluster.local` 시도
    2. `web-service.svc.cluster.local` 시도
    3. `web-service.cluster.local` 시도
    4. `web-service` (원래 도메인) 시도
    5. FQDN 질의
- **`timeout`**: DNS 쿼리 타임아웃 시간(초 단위)이다.
- **`attempts`**: DNS 쿼리 재시도 횟수다.

---

## 4. Pod DNS 정책(`dnsPolicy`)과 `dnsConfig`

DNS 정책은 Pod별로 `spec.dnsPolicy` 필드로 설정할 수 있다.

| dnsPolicy 값 | 설명 |
| --- | --- |
| `ClusterFirst` | 기본값. 클러스터 도메인과 일치하지 않는 DNS 쿼리는 업스트림 네임서버로 전달한다. |
| `Default` | Kubernetes DNS를 사용하지 않고 Pod가 실행되는 노드의 네임 해석 설정을 상속한다. |
| `ClusterFirstWithHostNet` | `hostNetwork: true`로 실행되는 Pod에서 내부 DNS를 쓰기 위해 명시적으로 지정하는 정책이다. |
| `None` | Kubernetes DNS 설정을 무시하고 `dnsConfig` 필드를 통해 DNS 설정을 직접 제공한다. |

### `dnsConfig` 적용 예시

`dnsConfig`는 선택적 필드이며, **`dnsPolicy`가 `"None"`일 때만** 지정할 수 있다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  namespace: default
  name: dns-example
spec:
  containers:
  - name: test
    image: nginx
  dnsPolicy: "None"
  dnsConfig:
    nameservers:
    - 1.2.3.4
    searches:
    - ns1.svc.cluster-domain.example
    - my.dns.search.suffix
    options:
    - name: ndots
      value: "2"
    - name: edns0
```

이 예시는 `dnsPolicy: "None"`을 사용해 Kubernetes 기본 DNS 대신 `1.2.3.4`를 네임서버로 쓰고, `searches` 목록과 `ndots: 2`, `edns0` 옵션을 직접 커스텀 적용한 구성이다.

---

## 5. 헷갈린 점

- **`dnsPolicy: "Default"`가 기본값이 아니다**: 이름은 `Default`지만 노드의 DNS 설정을 그대로 물려받는 정책이다. Kubernetes 클러스터의 실제 기본값은 `ClusterFirst`다.
- **외부 도메인 질의 시 불필요한 내부 조회 발생**: `www.google.com`은 점(`.`)이 2개뿐이라 기본값 `ndots:5`보다 작다. 따라서 `search` 도메인 3개를 먼저 조회한 뒤에야 외부 DNS로 나가므로, 성능 최적화 시 `ndots` 값을 줄이기도 한다.
- **`dnsConfig` 사용 조건**: `dnsConfig`는 `dnsPolicy: "None"`일 때만 설정 가능하다.

---

## 오늘 배운 것 정리

- Kubernetes는 IP가 계속 변하는 Pod 특성을 보완하기 위해 내부 DNS(`CoreDNS`)를 사용한다.
- Service는 `{service}.{namespace}.svc.cluster.local`, Pod는 `{ip-with-hyphens}.{namespace}.pod.cluster.local` 규칙의 A/AAAA 레코드를 가진다.
- CoreDNS는 플러그인 기반 아키텍처로 서비스 디스커버리, 외부 DNS 포워딩, 캐싱을 담당한다.
- Pod의 `/etc/resolv.conf`는 `kubelet`의 `clusterDNS` 설정에 따라 `nameserver`, `search`, `options`로 구성된다.
- 기본값 `ndots:5` 때문에 점이 5개 미만인 이름은 `search` 목록을 먼저 붙여 조회한다.
- `dnsPolicy`의 실제 기본값은 `ClusterFirst`이며, `Default`는 노드 설정을 상속한다.
- `hostNetwork` Pod에서 내부 DNS가 필요하면 `ClusterFirstWithHostNet`을 명시한다.
- 커스텀 DNS 설정(`dnsConfig`)은 `dnsPolicy: "None"`일 때만 적용할 수 있다.

```plain text
Service/Pod 생성 → CoreDNS 레코드 자동 등록 → Pod /etc/resolv.conf 설정(kubelet) → ndots 기준 search 우선 조회 → 내부 응답 또는 외부 포워딩
```
