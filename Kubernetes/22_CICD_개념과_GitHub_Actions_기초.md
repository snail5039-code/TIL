# Kubernetes 22. CI/CD 개념과 GitHub Actions 기초 실습

## [TIL] 오늘 한 일을 한 문장으로 요약하기

**SDLC(Software Development Life Cycle)**와 **CI/CD(Continuous Integration / Continuous Delivery or Deployment)**의 필요성 및 주요 도구를 정리하고, **GitHub Actions**의 구성 요소(`Event`, `Runner`, `Workflow`, `Job`, `Step`, `Action`)와 `examples` 저장소 Fork 기반 `on: [push]` / `on: [pull_request]` 실습 중 발생한 오류를 정리했다.

```plain text
계획·분석·설계·구현·테스트·배포·유지보수(SDLC) → CI/CD 자동화 → GitHub Event(push / pull_request) → Workflow 실행(Runner) → Job(병렬/needs) → Step(shell / Action)
```

---

## 1. SDLC와 CI/CD 개념

**SDLC(Software Development Life Cycle)**는 소프트웨어 개발의 전체 과정을 체계적으로 정의한 프레임워크다.

1. **계획(Planning)**: 프로젝트 범위, 목표, 일정, 리소스 수립
2. **분석(Analysis)**: 요구사항 수집 및 분석
3. **설계(Design)**: 시스템 아키텍처 및 상세 설계
4. **구현(Implementation)**: 실제 코드 작성 및 개발
5. **테스트(Testing)**: 품질 검증 및 버그 수정
6. **배포(Deployment)**: 시스템 릴리즈 및 사용자 환경 적용
7. **유지보수(Maintenance)**: 시스템 운영 및 지속적인 개선

**CI/CD**는 이 SDLC 과정을 자동화해 지속적인 빌드·테스트·배포를 수행하는 방식이다. 애플리케이션의 릴리즈 주기와 안정성은 곧 경쟁력이기 때문에 필요하다.

### 1-1. 주요 CI/CD 도구 비교

| 도구 | 역할 | 특징 |
| --- | --- | --- |
| **Jenkins** | 자동화 빌드·테스트·배포 파이프라인 | 가장 널리 쓰이는 오픈소스 도구, 다양한 플러그인과 높은 확장성 |
| **GitLab CI/CD** | GitLab 저장소 통합 파이프라인 | `.gitlab-ci.yml` 파일로 간단한 파이프라인 구성 |
| **GitHub Actions** | GitHub 저장소 기반 워크플로우 자동화 | GitHub 완벽 통합, YAML 정의 및 Marketplace 활용 |
| **ArgoCD** | Kubernetes GitOps 기반 CD | 선언적 방식으로 앱 배포 자동화 및 상태 동기화 |
| **CircleCI** | 클라우드 기반 CI/CD | 클라우드 네이티브 플랫폼, 빠른 빌드와 자동 테스트 |
| **Spinnaker** | 멀티 클라우드 CD | Netflix 오픈소스, 복잡한 배포 시나리오와 카나리 배포 지원 |

CI/CD 파이프라인에서 도구 선택보다 중요한 핵심은 **일관성**과 **빌드 속도**다. 이를 위해 초기 **Git-flow(브랜치 전략 및 코드 리뷰 프로세스)** 설계와 **빌드 최적화(캐시 활용·병렬 처리)**가 중요하다.

---

## 2. GitHub Actions 특징과 구성 요소

**GitHub Actions**는 GitHub에서 기본 제공하는 SaaS 형태의 CI/CD 플랫폼이다.

### 2-1. 장점과 단점

- **장점**
  - GitHub와 통합되어 별도 CI 서버 구성이 필요 없다.
  - 공개(Public) 저장소는 무료 플랜으로 충분히 활용할 수 있다.
  - YAML 기반의 직관적인 워크플로우 작성과 Marketplace Action 재사용이 가능하다.
  - Job 병렬 실행을 지원한다.
- **단점**
  - 비공개(Private) 저장소는 사용량에 따른 과금이 발생한다.
  - 실행 시간과 저장 용량에 제한이 있다.
  - 기본적으로 SaaS 형태로 제공된다.

### 2-2. 핵심 구성 요소

| 구성 요소 | 설명 |
| --- | --- |
| **Event** | 워크플로우를 실행시키는 트리거 (`push`, `pull_request`, issue 생성, 수동 실행 등) |
| **Runner** | 워크플로우가 실제로 실행되는 서버 환경 (GitHub 호스팅 Runner 또는 Self-hosted Runner) |
| **Workflow** | `.github/workflows/*.yml`에 정의된 자동화 전체 프로세스 (하나 이상의 Job 포함) |
| **Job** | Workflow 내 독립 작업 단위 (기본 병렬 실행, `needs` 키워드로 의존성/순서 지정 가능) |
| **Step** | Job 내에서 순차 실행되는 개별 작업 (shell 명령어 또는 Action 호출) |
| **Action** | 반복 작업을 묶은 재사용 가능 단위 (Marketplace 공유 Action 또는 커스텀 Action) |

### 2-3. 기본 워크플로우 YAML 예시

```yaml
name: GitHub Actions Demo
run-name: ${{ github.actor }} is testing out GitHub Actions
on: [push]

jobs:
  Explore-GitHub-Actions:
    runs-on: ubuntu-latest
    steps:
      - run: echo "The job was automatically triggered by a ${{ github.event_name }} event."
      - run: echo "This job is now running on a ${{ runner.os }} server hosted by GitHub."
      - run: echo "The name of your branch is ${{ github.ref }} and your repository is ${{ github.repository }}."
      - name: Check out repository code
        uses: actions/checkout@v4
      - run: echo "The ${{ github.repository }} repository has been cloned to the runner."
      - run: echo "The workflow is now ready to test your code on the runner."
      - name: List files in the repository
        run: |
          ls ${{ github.workspace }}
      - run: echo "This job's status is ${{ job.status }}."
```

---

## 3. `on: [push]` vs `on: [pull_request]`

| 트리거 | 실행 시점 | 주로 하는 일 |
| --- | --- | --- |
| `on: [push]` | 브랜치에 코드가 실제로 푸시되었을 때 | 배포(CD), 컨테이너 이미지 빌드·푸시 |
| `on: [pull_request]` | PR을 생성하거나 PR 브랜치에 새 커밋이 올라왔을 때 | 머지(Merge) 전 사전 검증(CI: 테스트, 린트, 문법 검사) |

```yaml
name: Github Pull Event
run-name: Pull
on: [pull_request]

jobs:
  Pull:
    runs-on: ubuntu-latest
    steps:
      - name: echo
        run: |
          echo "Github Pull"
```

---

## 4. 실습 오류와 헷갈린 점

- **`git push origin main` 시 `403 Permission denied`**: `C:\puh\examples`의 `origin`이 아직 강사 저장소(`changhyuni/examples.git`)를 가리켜 쓰기 권한이 없었다. 본인 계정(`snail5039-code/examples`)으로 Fork한 뒤 아래 명령어로 원격 주소를 교체해 해결했다.

```powershell
git remote set-url origin https://github.com/snail5039-code/examples.git
git remote -v
```

- **`.github/workflows`에서 `git add .` → `no changes added to commit`**: `action.yml` 내용이 원본과 동일해 변경된 파일이 없었기 때문이다. 파일을 수정하거나 빈 커밋으로 테스트 트리거를 발생시켰다.

```powershell
git commit --allow-empty -m "test push"
git push origin main
```

- **푸시 후 Actions 탭에 실행 기록이 안 뜨는 이유**: Fork한 저장소는 보안상 **Actions가 기본으로 비활성화**되어 있다. 상단에 `Actions Enabled.` 배너가 뜨기 전(활성화 전)에 올린 푸시는 실행되지 않으므로, Actions를 켠 뒤 **새 커밋을 한 번 더 푸시**해야 `Github Push Event` 기록이 표시된다.
- **`on: [pull_request]`의 `Pull` 의미 혼동**: `git pull`(원격 코드 내려받기)이 아니라 **Pull Request(PR)** 이벤트다. 협업 시 `main`에 직접 머지하기 전에 자동으로 테스트·검사를 돌리기 위해 사용한다.
- **민감 파일 커밋 주의**: 로컬 `C:\puh\examples`의 `aws/`·`eks/`에는 `ecs-keypair.pem`, `aws/setting/config`, `terraform.tfvars` 등 수정 파일이 남아 있으므로 상위 폴더에서 무작정 `git add .`를 하지 않도록 주의한다. (Fork로 깨끗한 원본을 복제해 공개 저장소 노출을 막았다.)

---

## 오늘 배운 것 정리

- **SDLC**(계획→분석→설계→구현→테스트→배포→유지보수)를 자동화해 빌드·배포 주기와 품질을 높이는 것이 **CI/CD**의 목적이다.
- CI/CD는 특정 도구보다 **일관된 Git-flow 설계**와 **빌드 속도 최적화(캐시·병렬 처리)**가 핵심이다.
- **GitHub Actions**는 별도 서버 없이 YAML(`.github/workflows/*.yml`)만으로 워크플로우를 정의하며, 공개 저장소에서는 무료로 쓸 수 있다.
- 워크플로우는 **Event → Workflow → Job(병렬/`needs`) → Step(shell/Action)** 계층으로, **Runner** 위에서 실행된다.
- `on: [push]`는 브랜치 반영 시, `on: [pull_request]`는 PR 생성·갱신 시 **머지 전 사전 검증(CI)**을 위해 실행된다.
- Fork한 저장소는 **GitHub Actions가 기본 비활성화**되어 있으므로, 활성화한 이후 새 커밋을 푸시해야 워크플로우가 돈다.
- 변경 파일이 없을 때 동작만 빠르게 테스트하려면 `git commit --allow-empty`를 사용한다.
- 로컬 실습 폴더에 `.pem` 키나 `tfvars` 같은 민감 파일이 있을 때는 `git add .` 대신 필요한 파일만 지정해 스테이징한다.

```plain text
원본 저장소 Fork → Actions 활성화 → origin 주소 변경(set-url) → 워크플로우 파일 수정 또는 빈 커밋 → git push → Actions 탭 실행 확인
```
