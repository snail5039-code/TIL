# Kubernetes 학습 정리

Kubernetes 직접 구축 실습에서 배운 내용을 주제별로 정리한다.
각 문서 끝의 **실습 오류와 헷갈린 점**에 그 단계에서 겪은 오류와 해결 과정을 함께 적었다.

## 학습 순서

1. [Kubernetes 직접 구축 전체 흐름](./01_Kubernetes_직접_구축_전체_흐름.md) — Terraform·AWS·kubeadm 오류 포함
2. [CNI · Flannel · Cilium](./02_CNI_Flannel_Cilium.md) — CNI·Hubble 오류 포함
3. [ServiceAccount · Token · Context](./03_ServiceAccount_Token_Context.md) — 인증·Context 오류 포함
4. [Python으로 kube-apiserver 제어](./04_Python_Kube_APIServer_제어.md) — Python Client 오류 포함
5. [AWS EKS 쉽게 이해하기](./05_AWS_EKS_쉽게_이해하기.md) — Node Group·Fargate·CNI·CSI·IAM·클러스터 조인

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
