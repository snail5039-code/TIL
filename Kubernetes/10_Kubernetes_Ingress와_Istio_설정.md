# Kubernetes 10. Kubernetes Ingress와 Istio 설정

## 1. Ingress란?

Ingress는 클러스터 밖에서 들어온 HTTP/HTTPS 요청을 내부 Service로 보내는 라우팅 규칙이다.

```text
사용자 → Ingress Controller → Ingress 규칙 → Service → Pod
```

Ingress 리소스는 규칙만 정의하고 실제 요청 처리는 NGINX 같은 Ingress Controller가 담당한다. URL/호스트 기반 라우팅과 TLS 종료를 한 곳에서 처리할 수 있다.

## 2. ingress-nginx 설치

Cloud Load Balancer 대신 노드 네트워크를 사용하는 bare-metal 방식의 설치 예시다.

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.hostNetwork=true \
  --set controller.kind=DaemonSet \
  --set controller.service.type=ClusterIP \
  --set controller.dnsPolicy=ClusterFirstWithHostNet \
  --set controller.tolerations[0].key="node-role.kubernetes.io/control-plane" \
  --set controller.tolerations[0].effect="NoSchedule" \
  --set controller.tolerations[0].operator="Exists"

kubectl get pods -n ingress-nginx
```

hostNetwork은 Controller가 노드 네트워크를 사용하게 하고, DaemonSet은 노드마다 Controller Pod를 배치한다.

## 3. 테스트 앱과 Ingress 규칙

먼저 Deployment와 ClusterIP Service를 만든다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app1
spec:
  replicas: 2
  selector:
    matchLabels:
      app: app1
  template:
    metadata:
      labels:
        app: app1
    spec:
      containers:
      - name: app1
        image: httpd:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: app1-service
spec:
  selector:
    app: app1
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
```

nip.io를 사용하면 DNS 설정 없이 IP 기반 도메인을 만들 수 있다.

```bash
HOST_IP=$(curl -s ifconfig.me || wget -qO- ifconfig.me)
echo "app1.$HOST_IP.nip.io"
```

Ingress는 해당 호스트 요청을 Service로 보낸다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app1-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: app1.<HOST_IP>.nip.io
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app1-service
            port:
              number: 80
```

<HOST_IP>는 확인한 실제 IP로 바꿔야 한다.

## 4. Istio란?

Istio는 마이크로서비스 사이의 통신을 관리하는 서비스 메시다. 트래픽 제어, 보안, 인증/인가, 관찰성, 분산 추적을 제공한다.

- Control Plane: 정책과 설정 관리
- Data Plane: Envoy 프록시가 실제 트래픽 처리
- Istiod: 서비스 디스커버리, 설정, 인증서 관리

## 5. Istio 설치와 사이드카 주입

```bash
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH
istioctl install --set profile=demo -y
kubectl create namespace istio-apps
kubectl label namespace istio-apps istio-injection=enabled
```

네임스페이스 라벨을 붙이면 새 Pod 생성 시 Envoy 사이드카가 자동 주입된다.

## 6. Istio Gateway와 VirtualService

Gateway는 외부 트래픽의 진입점을 정의하고 VirtualService는 요청을 어느 Service로 보낼지 정의한다.

```text
외부 요청 → Istio IngressGateway → Gateway → VirtualService → app2-service → Pod
```

## 7. 베어메탈 환경의 주의점

Cloud Load Balancer를 사용하지 않으면 Istio ingressgateway를 hostNetwork로 설정하고 control-plane에도 배치될 수 있게 toleration을 추가한다. ingress-nginx와 포트가 충돌하면 제거한다.

```bash
kubectl patch deployment istio-ingressgateway -n istio-system --patch '{
  "spec": {"replicas": 3, "template": {"spec": {
    "hostNetwork": true,
    "dnsPolicy": "ClusterFirstWithHostNet",
    "tolerations": [{"key": "node-role.kubernetes.io/control-plane", "operator": "Exists", "effect": "NoSchedule"}]
  }}}
}'
helm uninstall ingress-nginx -n ingress-nginx
```

## 오늘 배운 것 정리

- Ingress는 외부 HTTP/HTTPS 요청을 Service로 연결하는 규칙이다.
- Ingress 리소스와 실제 처리를 담당하는 Ingress Controller는 별개다.
- ingress-nginx는 NGINX 기반 Controller다.
- Istio는 서비스 간 통신을 관리하는 서비스 메시다.
- Gateway는 진입점, VirtualService는 세부 라우팅 규칙이다.
