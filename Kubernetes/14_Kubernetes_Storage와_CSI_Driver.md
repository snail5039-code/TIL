# Kubernetes 14. Kubernetes Storage와 CSI Driver

## [TIL] 오늘 한 일을 한 문장으로 요약하기

컨테이너 종료 시 데이터가 사라지는 문제를 해결하기 위한 Kubernetes의 **볼륨(Volume)** 구조, **PV(PersistentVolume) · PVC(PersistentVolumeClaim)** 라이프사이클, **CSI(Container Storage Interface)** 드라이버 구성요소, 그리고 AWS **EBS**의 가용영역(AZ) 제약과 `WaitForFirstConsumer` 해결 방식을 정리했다.

```plain text
Pod 내 Volume 선언(volumes) → PVC(요청서) → StorageClass + CSI Driver(Provisioner) → PV(EBS 등) 생성 및 Bound → Attacher(노드 연결) → NodeServer(마운트) → 컨테이너 사용
```

---

## 1. 볼륨(Volume)이 필요한 이유와 구조

컨테이너 파일 시스템은 불변(Immutable) 이미지 레이어 위에 Copy-On-Write 방식의 임시 레이어로 구성되므로, 컨테이너가 종료되거나 재시작되면 내부 파일이 사라진다. 같은 Pod 안의 컨테이너들은 CPU·메모리·네트워크를 공유하지만 **파일 시스템은 기본적으로 공유되지 않는다.**

- **Volume 위치**: 컨테이너 안에서 실행하는 프로세스가 아니라, Pod 스펙(`spec.volumes`)에서 `containers`와 **형제 레벨**로 선언하고 각 컨테이너가 `volumeMounts` 경로로 연결(마운트)해 사용한다.
- **주요 볼륨 타입**:
  - `emptyDir`: Pod가 노드에서 실행되는 동안만 유지되는 빈 디렉토리. 같은 Pod 내 컨테이너 간 파일 공유에 사용하며 Pod 삭제 시 함께 사라진다.
  - `hostPath`: 노드의 파일 시스템을 Pod에 마운트한다. 노드별 파일 시스템이 다르므로 멀티 노드 환경에서는 비추천한다.
  - `nfs`: NFS 공유 스토리지를 마운트한다.
  - `configMap`, `secret`, `downwardAPI`: Kubernetes 리소스 정보를 파일 형태로 Pod에 제공한다.
  - `persistentVolumeClaim`: 사전 정의하거나 동적으로 할당받은 PV를 연결해 데이터를 영구 보관한다.

---

## 2. PV와 PVC 개념 비교

| 구분 | PV (PersistentVolume) | PVC (PersistentVolumeClaim) |
| --- | --- | --- |
| 뜻 | 영구 볼륨 (실제 스토리지 자원) | 영구 볼륨 클레임 (스토리지 요청서) |
| 역할 | 관리자가 준비하거나 동적 생성된 실제 저장소(AWS EBS, NFS 등) | 개발자(Pod)가 용량·액세스 모드를 요청하는 신청서 |
| 생성 주체 | 인프라 관리자 (또는 StorageClass) | 앱 개발자 / 사용자 |
| 범위(Scope) | 클러스터 전체 공용 (`Cluster scope`) | 네임스페이스 소속 (`Namespaced`) |

역할을 둘로 분리하면 개발자는 백엔드 스토리지 종류(EBS, NFS 등)에 의존하지 않고 `PVC` 이름만 마운트해 쓸 수 있어 **이식성**이 높아진다.

---

## 3. PV · PVC 라이프사이클 (4단계)

### 3-1. 프로비저닝(Provisioning)

실제 물리적 또는 클라우드 스토리지를 PV 객체로 클러스터에 등록하는 단계다.

- **정적 프로비저닝(Static)**: 관리자가 PV YAML을 직접 작성·배포해 `Available` 상태로 미리 등록한다.
- **동적 프로비저닝(Dynamic)**: `StorageClass`를 활용해 PVC가 생성될 때 CSI 드라이버가 자동으로 실제 스토리지와 PV를 생성한다. 실무에서 주로 사용한다.

### 3-2. 바인딩(Binding)

PV(`Available`)와 조건(용량, Access Mode, StorageClass 등)이 맞는 PVC를 **1:1로 독점 연결**하는 단계다. 연결이 완료되면 `Pending → Bound` 상태로 바뀌며, 다른 PVC는 해당 PV를 사용할 수 없다.

| Access Mode | 약어 | 설명 |
| --- | --- | --- |
| `ReadWriteOnce` | `RWO` | 단일 노드에서만 읽기/쓰기 가능 |
| `ReadOnlyMany` | `ROX` | 여러 노드에서 동시에 읽기 전용 접근 가능 |
| `ReadWriteMany` | `RWX` | 여러 노드에서 동시에 읽기/쓰기 가능 |
| `ReadWriteOncePod` | `RWOP` | 단일 Pod에서만 읽기/쓰기 가능 |

### 3-3. 사용(Using)

Pod 스펙의 `volumes`에서 PVC를 참조하고 `volumeMounts`로 마운트해 데이터를 읽고 쓴다. Pod가 사용 중인 동안에는 실수로 PVC나 PV를 삭제해도 데이터 보호를 위해 삭제가 방지되며, Pod가 재시작되거나 다른 노드에 떠도 데이터가 유지된다.

### 3-4. 반환(Reclaiming)

사용이 끝나 PVC를 삭제했을 때 남아 있는 PV와 데이터를 어떻게 처리할지 `persistentVolumeReclaimPolicy`로 결정한다.

| 회수 정책 | 동작 방식 |
| --- | --- |
| `Retain` | PVC 삭제 후에도 PV와 데이터를 보존한다(`Released` 상태). 다른 PVC가 바로 쓸 수 없어 관리자의 수동 정리가 필요하다. |
| `Delete` | PVC 삭제 시 PV와 실제 클라우드 스토리지(예: AWS EBS)까지 자동 삭제한다. 동적 프로비저닝의 기본값이다. |
| `Recycle` | 데이터만 비우고 재사용한다(구버전 방식, 현재는 사용 안 함). |

---

## 4. CSI(Container Storage Interface) Driver

**CSI Driver**는 `PVC`와 `StorageClass`를 통해 필요한 시점에 자동으로 PV를 할당하고, 사용이 끝나면 반환하는 전 과정을 자동화한다. EKS에서는 `aws-ebs-csi-driver`를 Add-on으로 지원하며, **스냅샷 기능**을 쓰려면 추가 컴포넌트 설치가 필요하다.

참고: [kubernetes-sigs/aws-ebs-csi-driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver)

| 구성요소 | 역할 |
| --- | --- |
| **Provisioner** | PVC 요청에 맞춰 백엔드 스토리지(예: EBS)를 동적으로 할당하고 PV를 클러스터에 등록한다. |
| **Attacher** | Pod가 스케줄링된 노드(EC2 인스턴스)에 볼륨을 `Attach`해 노드가 접근할 수 있게 연결한다. |
| **Controller** | Control Plane 레벨에서 스토리지 백엔드 API/RPC와 통신해 볼륨 생성·삭제 라이프사이클을 관리한다. |
| **NodeServer** | 노드에 Attach된 볼륨을 실제 파일시스템에 마운트·언마운트·확장해 컨테이너 내부로 전달한다. |

---

## 5. AWS EBS와 가용영역(AZ) 제약

**EBS(Elastic Block Store)**는 AWS의 네트워크 블록 스토리지(외장 하드 역할)로, EKS에서 가장 대표적인 PV 백엔드다.

- **1:1 연결 기본(`RWO`)**: 기본적으로 단일 노드의 Pod에만 연결할 수 있다. 여러 Pod가 동시에 읽고 써야 하면 EBS 대신 **EFS(공유 폴더/NFS)**를 사용한다.
- **AZ 종속성**: EBS 볼륨은 생성된 특정 가용영역(AZ)에 고정되므로, 해당 볼륨을 마운트할 Pod도 **반드시 같은 AZ의 노드**에서 실행되어야 한다.

### 해결 방법

- **`WaitForFirstConsumer`**: PVC 생성 시점에 바로 PV를 만들지 않고, 실제 Pod가 스케줄링될 때까지 대기했다가 Pod가 배치된 AZ에 맞춰 PV를 할당한다. 불필요하거나 잘못된 AZ에 PV가 생성되는 문제를 방지한다.
- **노드 스케줄링 제어**: `NodeAffinity`나 `PodAffinity`로 Pod가 뜰 AZ를 지정한다.
- **노드 그룹 설정**: EKS/EC2 노드 그룹에서 AZ 고정 구성을 활용한다.

---

## 6. 헷갈린 점

- **볼륨은 컨테이너 안에서 실행되는 것이 아니다**: 볼륨은 프로세스가 아니라 저장 공간이다. YAML에서도 `spec.containers` 내부가 아닌 `spec.volumes`에 별도로 선언하고, `volumeMounts`로 경로를 연결해 사용한다.
- **PV와 PVC의 범위 차이**: `PV`는 클러스터 공용(`Cluster scope`)이지만 `PVC`는 네임스페이스 소속(`Namespaced`)이다.
- **실습 환경 필요 여부**: EBS CSI Driver 실습은 실제 AWS EBS를 생성해 EKS 워커 노드에 Attach해야 하므로 `network`와 `eks` 클러스터가 모두 떠 있어야 가능하다. 이미 리소스를 삭제한 상태라면 개념 학습만 진행하는 것이 비용상 유리하다.

---

## 오늘 배운 것 정리

- 컨테이너 파일 시스템은 임시적이므로 데이터를 보존하거나 같은 Pod 내 컨테이너 간 공유하려면 `Volume`을 사용한다.
- `Volume`은 `spec.volumes`에 선언되고 `volumeMounts`로 컨테이너 경로에 마운트된다.
- `PV`는 실제 스토리지 자원(Cluster scope), `PVC`는 사용 요청서(Namespaced)이며 1:1로 바인딩(`Bound`)된다.
- PV/PVC 라이프사이클은 `Provisioning → Binding → Using → Reclaiming` 4단계로 동작한다.
- `ReclaimPolicy`는 `Retain`(데이터 보존)과 `Delete`(실제 디스크까지 자동 삭제)가 핵심이다.
- `CSI Driver`는 `Provisioner`, `Attacher`, `Controller`, `NodeServer`로 구성되어 동적 할당·연결·마운트를 자동화한다.
- AWS `EBS`는 특정 AZ에 종속되며, `WaitForFirstConsumer`를 사용해 Pod가 배치된 AZ에 맞춰 PV를 생성한다.

```plain text
PVC 생성 → WaitForFirstConsumer 대기 → Pod AZ 확정 → Provisioner(EBS 생성/PV 등록) → Bound → Attacher(노드 연결) → NodeServer(마운트) → 컨테이너 사용
```
