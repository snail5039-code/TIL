# Kubernetes 24. GitHub Actions CI 파이프라인과 Codecov · Docker Hub 연동 실습

## [TIL] 오늘 한 일을 한 문장으로 요약하기

GitHub Actions를 이용해 Java와 Python 계산기 애플리케이션의 테스트·빌드·코드 커버리지(Codecov) 업로드·멀티플랫폼 Docker 이미지 빌드 및 Docker Hub 푸시까지 자동화하는 지속적 통합(Continuous Integration, CI) 파이프라인을 구성하고, 실제 실행 과정에서 발생한 저장소 구조·브랜치·Dockerfile·워크플로우 오류를 해결했다.

```plain text
push(master / 태그) 또는 pull_request(master) 발생
→ 환경 설정 (JDK 21 / Python 3.12)
→ 애플리케이션 빌드 및 테스트 실행 (Gradle · JUnit 5 · JaCoCo / pytest · pytest-cov)
→ Codecov 커버리지 리포트 업로드
→ (PR이 아닐 때만) Docker 멀티플랫폼 이미지 빌드 및 Docker Hub 푸시
```

---

## 1. CI 파이프라인 기본 구성과 사전 준비

### 1-1. GitHub Actions CI 파이프라인의 5단계 흐름

지속적 통합(Continuous Integration, CI) 파이프라인은 코드 변경이 발생할 때마다 동일한 환경에서 빌드와 테스트를 자동 수행한다.

```mermaid
flowchart LR
    A["CI 파이프라인 시작"] --> B["환경 설정"]
    B --> C["애플리케이션 빌드"]
    C --> D["테스트 실행"]
    D --> E["컨테이너 빌드"]
    E --> F["컨테이너 푸시"]
```

- **환경 설정**: OS(`ubuntu-22.04`), 언어 런타임(JDK 21, Python 3.12), 의존성을 준비한다.
- **애플리케이션 빌드**: 소스 코드를 실행 가능한 산출물(JAR 등)로 빌드한다.
- **테스트 실행**: 단위 테스트(Unit Test)와 통합 테스트(Integration Test)를 실행하고 커버리지 리포트를 생성한다.
- **컨테이너 빌드**: `Dockerfile`로 애플리케이션을 컨테이너 이미지로 패키징한다.
- **컨테이너 푸시**: 생성된 이미지를 컨테이너 레지스트리(Container Registry, Docker Hub)에 업로드한다.

현재 구성은 배포(Deployment, CD) 전 단계인 **CI 및 이미지 레지스트리 푸시까지** 담당한다. 실제 Kubernetes(EKS) 클러스터 반영은 이후 ArgoCD 같은 지속적 배포(Continuous Delivery/Deployment, CD) 도구가 이어받는다.

### 1-2. 저장소 구조 정리와 `.gitignore`

루트에 `java-example/`, `python-example/`, `.gitignore`만 남도록 불필요한 산출물 추적을 해제하고 Gradle 래퍼(Gradle Wrapper) 파일들을 `java-example/` 안으로 이동해 독립 프로젝트 구조로 맞췄다.

```gitignore
# Gradle
.gradle/
build/
.kotlin/

# Java / VS Code Java
bin/
*.class
*.jar
!gradle/wrapper/gradle-wrapper.jar

# Python
venv/
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
.coverage
htmlcov/

# IDE / OS
.vscode/
.idea/
*.iml
.DS_Store
Thumbs.db
```

`*.jar`로 빌드 산출물을 제외하면서도 `!gradle/wrapper/gradle-wrapper.jar` 예외를 두어 GitHub Actions에서 `./gradlew`가 정상 동작하도록 유지했다.

### 1-3. Docker Hub 토큰 · Codecov · GitHub Secrets 등록

워크플로우가 외부 서비스에 안전하게 인증할 수 있도록 GitHub 저장소 시크릿(Repository Secret)에 3개 값을 등록했다.

| 시크릿 이름 | 발급 위치 | 용도 |
| --- | --- | --- |
| `DOCKER_HUB_USERNAME` | Docker Hub 계정명 | Docker Hub 로그인 및 이미지 태그 네임스페이스 |
| `DOCKER_HUB_TOKEN` | Docker Hub `Account Settings → Security → Personal access tokens` (`Read & Write`) | 이미지 푸시 인증 (생성 시 1회만 표시됨) |
| `CODECOV_TOKEN` | Codecov `Repos → 대상 저장소 → Configuration → General` (또는 조직 `Global Upload Token`) | 코드 커버리지 리포트 업로드 인증 |

GitHub 저장소의 `Settings → Secrets and variables → Actions → New repository secret`에서 위 이름으로 등록하면 워크플로우에서 `${{ secrets.<이름> }}` 형태로 참조할 수 있다.

---

## 2. Java CI 파이프라인 구성

### 2-1. `java-example/Dockerfile`

`eclipse-temurin:21-jre-alpine` 베이스 이미지는 JDK 21과 버전이 일치하며 `linux/amd64`·`linux/arm64` 멀티플랫폼 빌드를 모두 지원한다.

```dockerfile
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

COPY *.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

`application` 플러그인으로 빌드하면 `java-example/build/libs/`에 실행 JAR이 1개만 생성되고, `container` 잡의 `download-artifact`가 `java-example/` 바로 아래에 내려받으므로 `COPY *.jar app.jar`로 매칭된다. `Main.java`가 `Scanner(System.in)`을 사용하므로 컨테이너를 직접 실행할 때는 `-it` 옵션(`docker run -it <이미지명>`)을 붙여야 한다.

### 2-2. `.github/workflows/java-ci.yaml`

`build` 잡에서 빌드·테스트·JaCoCo 리포트 생성·Codecov 업로드·JAR 아티팩트 저장을 수행하고, `container` 잡에서 아티팩트를 내려받아 멀티플랫폼 이미지를 빌드·푸시한다.

```yaml
name: Java Calculator CI

on:
  push:
    branches:
      - master
    tags:
      - "*"
  pull_request:
    branches: [ master ]
  workflow_dispatch:

permissions:
  checks: write
  contents: read
  pull-requests: write
  actions: read

jobs:
  build:
    runs-on: ubuntu-22.04
    defaults:
      run:
        working-directory: java-example
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Build with Gradle
        run: ./gradlew build

      - name: Run Tests
        run: ./gradlew test jacocoTestReport

      - name: Upload coverage reports to Codecov
        uses: codecov/codecov-action@v5
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
          slug: snail5039-code/fastcampus-devops-testcode-example
          files: java-example/build/reports/jacoco/test/jacocoTestReport.xml

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-build
          path: java-example/build/libs/*.jar

  container:
    needs: build
    runs-on: ubuntu-22.04
    defaults:
      run:
        working-directory: java-example
    if: github.event_name != 'pull_request'
    steps:
      - uses: actions/checkout@v4

      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: app-build
          path: java-example

      - name: Set Docker tag
        id: tag
        run: |
          if [[ "${{ github.ref_type }}" == "tag" ]]; then
            echo "tag=${{ github.ref_name }}" >> $GITHUB_ENV
          else
            echo "tag=${{ github.head_ref || github.ref_name }}" >> $GITHUB_ENV
          fi

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v6
        with:
          context: java-example
          platforms: linux/amd64, linux/arm64
          push: true
          tags: |
            ${{ secrets.DOCKER_HUB_USERNAME }}/${{ github.event.repository.name }}:${{ env.tag }}-java
```

---

## 3. Python CI 파이프라인 구성

### 3-1. `python-example/Dockerfile`

`main.py`가 `python-example/` 루트에 위치하고 `from src.calculator import Calculator`로 임포트하므로, 컨테이너 안에서도 `/app/src/calculator.py` 경로를 유지해야 한다.

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY src ./src
COPY main.py .

CMD ["python", "main.py"]
```

Docker의 `COPY src .`는 `src` 폴더 자체를 만들지 않고 내부 파일(`calculator.py`)만 `/app/` 아래에 풀어버리기 때문에 `ModuleNotFoundError: No module named 'src'`가 발생한다. 따라서 반드시 `COPY src ./src`를 사용해야 한다.

### 3-2. `.github/workflows/python-ci.yaml`

`test` 잡에서 `pytest`와 `pytest-cov`를 설치해 테스트와 XML 커버리지 리포트(`python-example/coverage.xml`)를 생성해 Codecov에 업로드하고, `container` 잡에서 Docker 이미지를 빌드·푸시한다.

```yaml
name: Python Calculator CI

on:
  push:
    branches:
      - master
    tags:
      - "*"
  pull_request:
    branches: [ master ]
  workflow_dispatch:

permissions:
  checks: write
  contents: read

jobs:
  test:
    runs-on: ubuntu-22.04
    defaults:
      run:
        working-directory: python-example
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python 3.12
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest pytest-cov

      - name: Run Tests
        run: |
          pytest test/ --cov=src --cov-report=xml

      - name: Upload coverage reports
        uses: codecov/codecov-action@v5
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
          slug: snail5039-code/fastcampus-devops-testcode-example
          files: python-example/coverage.xml

  container:
    needs: test
    runs-on: ubuntu-22.04
    if: github.event_name != 'pull_request'
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Set Docker tag
        id: tag
        run: |
          if [[ "${{ github.ref_type }}" == "tag" ]]; then
            echo "tag=${{ github.ref_name }}" >> $GITHUB_ENV
          else
            echo "tag=${{ github.head_ref || github.ref_name }}" >> $GITHUB_ENV
          fi

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v6
        with:
          context: python-example
          platforms: linux/amd64, linux/arm64
          push: true
          tags: |
            ${{ secrets.DOCKER_HUB_USERNAME }}/${{ github.event.repository.name }}:${{ env.tag }}-python
```

---

## 4. 이벤트별 실행 동작과 Codecov 결과 해석

### 4-1. 브랜치 · 이벤트별 잡(Job) 실행 여부

`on:` 트리거와 `if: github.event_name != 'pull_request'` 조건 때문에 상황에 따라 실행되는 범위가 달라진다.

| 상황 | `build` / `test` (테스트 + Codecov) | `container` (Docker Hub 푸시) |
| --- | --- | --- |
| `master`에 직접 `push` | 실행됨 | 실행됨 (자동 푸시) |
| 태그(`*`) `push` | 실행됨 | 실행됨 (자동 푸시) |
| `feature/test`에 `push` | 실행 안 됨 | 실행 안 됨 |
| `feature/test` → `master` PR 생성 | 실행됨 | 건너뜀 |
| PR을 `master`에 Merge | 실행됨 | 실행됨 (자동 푸시) |

### 4-2. Codecov 커버리지 수치 차이 (`25.93%` vs `100.00%`)

- **Python (`python-example/src`: 11/11줄, `100.00%`)**: `--cov=src` 옵션으로 `main.py`를 제외하고 `src/calculator.py`만 측정했다.
- **Java (`java-example/src/main/java/...`: 7/27줄, `25.93%`)**: JaCoCo가 `Calculator.java`(7줄)뿐 아니라 테스트가 없는 `Main.java`(20줄, `Scanner` 입출력)까지 포함해 측정했기 때문에 정상적인 수치다.

Docker 빌드 요약(`java-example: completed`)과 함께 GitHub Actions의 노란 경고 3건은 Node.js 20 지원 종료 전환 안내 및 `actions/setup-java@v4` → `@v5` 권장 사항이며, 빌드 실패 원인이 아니다.

---

## 5. 실습 오류와 헷갈린 점

| 상황 / 오류 | 원인 | 해결 |
| --- | --- | --- |
| `fatal: not a git repository: .git` | 로컬 프로젝트에서 `git init`을 아직 하지 않은 상태에서 `git remote add` 실행 | `git init` 후 `git remote add origin <URL>` 실행 |
| `Author identity unknown` | Git 전역 `user.name` / `user.email` 미설정 | `git config --global user.name` 및 `user.email` 등록 |
| `error: src refspec main does not match any` | 로컬 브랜치가 `master`인 상태에서 `git push origin main` 실행 | `git push -u origin master`로 푸시하고 워크플로우의 `branches`도 `master`로 통일 |
| GitHub Actions에 `Get started with GitHub Actions`만 표시됨 | `.github` 폴더명을 `.gitjub`로 오타 생성함 | `.gitjub` → `.github`로 이름 변경 후 커밋·푸시 |
| `upload-artifact@v3` / `download-artifact@v3` 실패 위험 | GitHub Actions에서 v3 지원 종료 | `checkout@v4`, `setup-java@v4`, `upload-artifact@v4`, `download-artifact@v4` 등 최신 메이저 버전으로 교체 |
| Codecov 업로드 대상 불일치 | 강의 예제 `slug: inerplat/fastcampus-devops-testcode`가 그대로 남아 있음 | 본인 저장소 `snail5039-code/fastcampus-devops-testcode-example`로 수정 |
| Python `COPY src .` 시 import 실패 | Docker `COPY`는 디렉터리 내부 파일만 `/app/`에 풀어 `src/` 폴더 구조가 사라짐 | `COPY src ./src`와 `COPY main.py .`로 분리해 복사 |
| `git checkout feature/test` 시 `did not match any file(s)` | 로컬에 아직 생성되지 않은 브랜치로 전환 시도 | `git checkout -b feature/test`로 새 브랜치를 생성하며 이동 |
| Codecov에서 저장소 `Configuration` 탭이 안 보임 | 계정 전체(Organization) `Settings` 화면에 들어가 있음 | 왼쪽 위 `Repos` 탭에서 대상 저장소 클릭 후 `Configuration` 진입 |

---

## 오늘 배운 것 정리

- GitHub Actions CI 파이프라인은 환경 설정 → 빌드 → 테스트·커버리지 측정 → 컨테이너 이미지 빌드 → 레지스트리 푸시 순서로 동작하며, 실제 클러스터 배포(CD)는 별도 단계로 분리한다.
- `.gitignore`에 `*.jar`를 넣을 때는 `!gradle/wrapper/gradle-wrapper.jar` 예외를 반드시 추가해야 CI 환경의 `./gradlew`가 정상 동작한다.
- 워크플로우 파일 경로는 정확히 `.github/workflows/*.yaml`(또는 `.yml`)이어야 GitHub이 감지한다.
- `DOCKER_HUB_USERNAME`, `DOCKER_HUB_TOKEN`, `CODECOV_TOKEN`은 GitHub Secrets에 등록해 코드에 평문으로 노출되지 않도록 관리한다.
- `on.push.branches` / `on.pull_request.branches`는 실제 사용하는 기본 브랜치명(`master` 또는 `main`)과 일치시켜야 한다.
- `if: github.event_name != 'pull_request'` 조건으로 PR 단계에서는 테스트와 커버리지 검증만 수행하고, `master` 반영 및 태그 푸시 시에만 Docker Hub에 이미지를 올린다.
- Docker `COPY src .`는 폴더 내용을 평평하게 풀어버리므로, 패키지 경로(`from src.calculator import ...`)를 유지하려면 `COPY src ./src`를 써야 한다.
- Java 커버리지(`25.93%`)가 Python(`100.00%`)보다 낮게 나온 것은 JaCoCo가 테스트 없는 `Main.java`까지 측정 범위에 포함했기 때문이다.

```plain text
저장소 정리 (.gitignore · java-example 독립 Gradle)
→ Secrets 등록 (Docker Hub · Codecov)
→ Dockerfile & .github/workflows/*.yaml 구성
→ PR: 테스트 + Codecov 검증
→ master / 태그 Push: 멀티플랫폼 Docker 이미지 빌드 · Docker Hub 푸시 완료
```
