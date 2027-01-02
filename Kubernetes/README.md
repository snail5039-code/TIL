# Kubernetes 학습 정리

Kubernetes 직접 구축 실습에서 배운 내용을 주제별로 정리한다.
각 문서 끝의 **실습 오류와 헷갈린 점**에 그 단계에서 겪은 오류와 해결 과정을 함께 적었다.

## 학습 순서

1. [Kubernetes 직접 구축 전체 흐름](./01_Kubernetes_직접_구축_전체_흐름.md) — Terraform·AWS·kubeadm 오류 포함
2. [CNI · Flannel · Cilium](./02_CNI_Flannel_Cilium.md) — CNI·Hubble 오류 포함
3. [ServiceAccount · Token · Context](./03_ServiceAccount_Token_Context.md) — 인증·Context 오류 포함
4. [Python으로 kube-apiserver 제어](./04_Python_Kube_APIServer_제어.md) — Python Client 오류 포함
5. [AWS EKS 쉽게 이해하기](./05_AWS_EKS_쉽게_이해하기.md) — Node Group·Fargate·CNI·CSI·IAM·클러스터 조인
6. [EKS 클러스터 구축 실습](./06_EKS_클러스터_구축_실습.md) — 생성 순서·네트워크·베스천·인증 오류·강의와 실습 차이
7. [VPC CNI와 EKS 네트워킹](./07_VPC_CNI와_EKS_네트워킹.md) — ENI·보조 IP·CIDR·ipamd·Pod 수 제한
8. [Pod 권한관리와 EKS Pod Identity](./08_Pod_권한관리와_EKS_Pod_Identity.md) — IAM 역할·ServiceAccount·Association·Agent·RBAC 차이
9. [kube-proxy와 netfilter 트래픽 관리](./09_kube-proxy와_netfilter_트래픽_관리.md) — Service·Endpoint·iptables·IPVS·DNAT
10. [Kubernetes Ingress와 Istio 설정](./10_Kubernetes_Ingress와_Istio_설정.md) — Ingress Controller·nip.io·Gateway·VirtualService
11. [Kubernetes DNS와 CoreDNS 동작방식](./11_Kubernetes_DNS와_CoreDNS_동작방식.md) — FQDN·CoreDNS·resolv.conf·ndots·dnsPolicy
12. [Kubernetes Service 오브젝트와 로드밸런서](./12_Kubernetes_Service_오브젝트와_로드밸런서.md) — ClusterIP·NodePort·LoadBalancer·CLB/NLB·iptables DNAT·Terraform 삭제 순서
13. [AWS ALB Controller와 Ingress 설정](./13_AWS_ALB_Controller와_Ingress_설정.md) — Instance/IP 모드·서브넷 태그·Helm·Pod Identity·IngressGroup·Webhook
14. [Kubernetes Storage와 CSI Driver](./14_Kubernetes_Storage와_CSI_Driver.md) — Volume·PV/PVC·라이프사이클·CSI 구성요소·EBS AZ 제약·WaitForFirstConsumer
15. [Pod 라이프사이클 관리와 Graceful Shutdown 실습](./15_Pod_라이프사이클_관리와_Graceful_Shutdown.md) — Phase·SIGTERM·Graceful Shutdown·Startup/Readiness/Liveness Probe·무중단 교체 원리
16. [labelSelector와 Node Affinity를 활용한 노드 선택 및 스케줄링](./16_labelSelector와_Node_Affinity_스케줄링.md) — Labels/Selector·nodeSelector·Node/Pod Affinity·Anti-Affinity·Redis RDB/AOF·MySQL 환경변수 오류
17. [컨테이너 리소스 관리와 HPA · VPA 오토스케일링](./17_컨테이너_리소스와_HPA_VPA_오토스케일링.md) — Request/Limit·cgroup·QoS·OOMKilled·Metrics Server·HPA/VPA·삭제 정리
18. [NetworkPolicy를 통한 네트워크 보안 정책 설정](./18_NetworkPolicy_네트워크_보안_정책_설정.md) — 화이트리스트·default-deny-all·allow-nginx-access·OR 결합·busybox 일회용 검증·네임스페이스 정리
19. [Dynamic Admission Controller와 Webhook 보안·정책 관리](./19_Dynamic_Admission_Controller와_Webhook.md) — AdmissionReview·Validating/Mutating Webhook·TLS 인증서·ca.crt 복구
20. [Custom Resource(CR/CRD)와 Operator 패턴 활용](./20_Custom_Resource와_Operator_패턴.md) — CRD 스키마·Kopf 프레임워크·FastApp Operator·RBAC·삭제 순서
21. [crictl을 활용한 컨테이너 제어 및 장애 디버깅](./21_crictl_컨테이너_제어_및_디버깅.md) — containerd endpoint·ps/pods/inspect·/proc 분석·etcdctl 추출·distroless 주의
22. [CI/CD 개념과 GitHub Actions 기초 실습](./22_CICD_개념과_GitHub_Actions_기초.md) — SDLC·CI/CD 도구 비교·Event/Runner/Job/Step/Action·push/pull_request·Fork Actions 활성화
23. [테스트 코드 작성과 단위·통합 테스트 실습](./23_테스트_코드_작성과_단위_통합_테스트_실습.md) — 단위/통합 테스트·Java Gradle/JUnit 5/JaCoCo·Python venv/pytest·실행/경로 오류 해결
24. [GitHub Actions CI 파이프라인과 Codecov · Docker Hub 연동 실습](./24_GitHub_Actions_CI_파이프라인_Codecov_Docker_Hub.md) — .gitignore/저장소 정리·Docker Hub/Codecov Secrets·java-ci/python-ci·멀티플랫폼 이미지 빌드·CI/CD 구분

## 전체 실습 흐름

```mermaid
flowchart TD
    A[Terraform으로 AWS 자원 생성] --> B[kubeadm으로 클러스터 구축]
    B --> C[CNI로 Pod 네트워크 구성]
    C --> D[ServiceAccount와 Context 설정]
    D --> E[Python Client로 API 호출]
    E --> F{오류 발생}
    F --> G[로그와 설정 확인]
    G --> H[원인 수정 후 재검증]
```

## 오류를 해결한 순서

```text
오류 메시지 확인
→ 관련 상태와 설정 조회
→ 원인 범위 축소
→ 최소 수정
→ 다시 실행해 결과 확인
```

#부트캠프 #멀티캠퍼스부트캠프 #AI캠퍼스 #AI에이전트엔지니어
