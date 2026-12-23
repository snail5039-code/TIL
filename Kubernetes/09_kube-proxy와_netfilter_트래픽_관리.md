# Kubernetes 09. kube-proxy와 netfilter를 통한 네트워크 트래픽 관리

## 1. kube-proxy란?

kube-proxy는 각 노드에서 실행되며 Kubernetes Service의 주소를 실제 Pod로 연결하는 네트워크 에이전트다.

```text
클라이언트 → Service ClusterIP:Port → kube-proxy 규칙 → 선택된 Pod IP:Port
```

Pod IP는 재시작하면 바뀔 수 있으므로 사용자는 Pod IP 대신 고정된 Service 주소를 사용한다. kube-proxy는 API 서버에서 Service와 Endpoint 변경을 감시하고 노드의 네트워크 규칙을 갱신한다. 모든 노드에 필요하므로 DaemonSet으로 실행된다.

## 2. Service와 Endpoint

Service는 여러 Pod를 하나의 고정 주소로 묶고, Endpoint는 연결할 실제 Pod IP와 포트 목록이다.

```text
Service (ClusterIP:Port) → Endpoint 목록 (Pod IP:Port) → 실제 Pod
```

## 3. kube-proxy 모드

| 모드 | 설명 |
|---|---|
| iptables | Linux netfilter 규칙으로 처리하는 일반적인 기본 모드 |
| IPVS | Linux 커널 L4 로드 밸런서를 사용해 대규모 Service에 유리 |
| userspace | 예전 방식으로 현재는 거의 사용하지 않음 |

## 4. netfilter와 iptables

netfilter는 Linux 커널의 패킷 필터링·NAT·수정 프레임워크다. iptables는 netfilter에 규칙을 등록하고 조회하는 도구다.

| 지점 | 역할 |
|---|---|
| PREROUTING | 라우팅 결정 전 패킷 처리 |
| INPUT | 이 노드로 들어오는 패킷 처리 |
| FORWARD | 노드를 통과하는 패킷 처리 |
| OUTPUT | 노드에서 생성된 패킷 처리 |
| POSTROUTING | 라우팅 결정 후 나가는 패킷 처리 |

## 5. Service 요청의 흐름

iptables 모드에서 kube-proxy는 다음 체인을 만든다.

```text
KUBE-SERVICES → KUBE-SVC-XXX → KUBE-SEP-XXX → Pod
```

- KUBE-SERVICES: ClusterIP와 포트를 보고 Service 체인을 선택한다.
- KUBE-SVC-XXX: 연결된 Pod 중 하나를 골라 로드 밸런싱한다.
- KUBE-SEP-XXX: 선택한 Pod IP와 포트로 DNAT한다.

결국 Service 주소로 들어온 요청의 목적지가 실제 Pod 주소로 바뀐다.

## 6. iptables 확인 실습

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
EOF

sudo iptables-save > before-service.txt
kubectl expose deployment nginx-deployment --port=80 --type=ClusterIP
sudo iptables-save > after-service.txt
diff before-service.txt after-service.txt
```

```bash
sudo iptables -t nat -L KUBE-SERVICES -n | grep nginx-deployment
SERVICE_IP=$(kubectl get svc nginx-deployment -o jsonpath='{.spec.clusterIP}')
sudo iptables -t nat -L | grep "$SERVICE_IP"
sudo iptables -t nat -L | grep KUBE-SEP
```

## 7. IPVS 모드

IPVS는 Linux 커널의 L4 로드 밸런서다. 해시 테이블을 사용해 Service가 많을 때 효율적이지만 커널 모듈과 ipvsadm이 필요하고 디버깅이 더 복잡하다. 일반 실습에서는 iptables 모드로 충분하다.

```bash
kubectl edit configmap kube-proxy -n kube-system
# mode: "ipvs" 로 변경
kubectl -n kube-system rollout restart daemonset/kube-proxy
sudo apt-get update
sudo apt-get install -y ipvsadm
sudo ipvsadm -Ln
```

kube-proxy는 kube-system 네임스페이스에 있으므로 네임스페이스를 지정해야 한다.

```bash
kubectl -n kube-system rollout status daemonset/kube-proxy
```

## 8. 헷갈린 오류

| 현상 | 원인 | 해결 |
|---|---|---|
| unknown command "roolout" | rollout 오타 | kubectl rollout 사용 |
| kube-proxy not found | default 네임스페이스에서 검색 | -n kube-system 추가 |
| Pod를 지워도 다시 생김 | Deployment 또는 DaemonSet이 관리 | 상위 리소스를 확인 |

## 오늘 배운 것 정리

- kube-proxy는 Service와 실제 Pod를 연결한다.
- Endpoint는 Service가 연결할 Pod IP와 포트 목록이다.
- iptables 흐름은 KUBE-SERVICES → KUBE-SVC → KUBE-SEP이다.
- 마지막 단계에서 Service 주소가 Pod 주소로 DNAT된다.
- kube-proxy는 모든 노드에서 DaemonSet으로 실행된다.
