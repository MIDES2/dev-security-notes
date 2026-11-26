# GitHub Actions 및 CI/CD 정리

> **한 줄 요약:** GitHub Actions는 GitHub 저장소에서 발생하는 Push, Pull Request 등의 이벤트를 기반으로 테스트, 빌드, 배포 등의 작업을 자동화할 수 있는 CI/CD 플랫폼이다.

## 1. 개념 (What)

### 1-1. GitHub Actions란?

GitHub Actions는 GitHub에서 제공하는 워크플로 자동화 서비스다.

개발자가 코드를 Push하거나 Pull Request를 생성하는 등 특정 이벤트가 발생했을 때 미리 정의한 작업을 자동으로 실행할 수 있다.

대표적인 활용 사례는 다음과 같다.

- 코드 변경 시 자동 테스트
- Pull Request 생성 시 코드 품질 검사
- Python 패키지 빌드
- 의존성 및 보안 검사
- 애플리케이션 배포
- 일정에 따른 정기 작업 실행

### 1-2. CI/CD란?

CI/CD는 소프트웨어 개발 과정에서 코드 통합, 테스트, 배포 등을 자동화하는 접근 방식이다.

**CI(Continuous Integration, 지속적 통합)**

개발자가 작성한 코드를 공통 저장소에 자주 통합하고 자동 테스트 및 빌드로 변경 사항을 검증하는 개발 방식이다.

**CD(Continuous Delivery / Continuous Deployment)**

CD는 두 가지 의미로 사용된다.

- **Continuous Delivery(지속적 제공):** 소프트웨어가 배포 가능한 상태를 유지하도록 자동화하되, 실제 운영 배포에는 승인 단계가 있을 수 있다.
- **Continuous Deployment(지속적 배포):** 검증을 통과한 변경 사항을 별도의 수동 승인 없이 자동 배포하는 방식이다.

### 1-3. GitHub Actions의 주요 구성 요소

| 구성 요소 | 의미 |
|---|---|
| Workflow | 자동화 작업의 전체 정의 |
| Event | 워크플로 실행을 유발하는 이벤트 |
| Job | 하나의 Runner에서 실행되는 작업 단위 |
| Step | Job 안에서 순서대로 실행되는 작업 |
| Runner | 워크플로 작업을 실행하는 서버 또는 실행 환경 |
| Action | 재사용할 수 있도록 패키징된 작업 |
| Artifact | 실행 과정에서 생성한 결과 파일 |
| Secret | 워크플로에서 사용하는 민감한 설정값 |

### 1-4. Workflow와 Job의 차이

하나의 Workflow에는 여러 Job을 정의할 수 있다.

예를 들어 다음과 같이 구성할 수 있다.

```text
Workflow: CI Pipeline
        │
        ├── Job 1: Unit Test
        │
        ├── Job 2: Lint Check
        │
        └── Job 3: Build
```

Job은 기본적으로 병렬 실행될 수 있다.

특정 Job이 다른 Job의 성공 후 실행되어야 한다면 `needs`를 사용해 실행 순서를 지정할 수 있다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 반복적인 테스트 자동화

개발자가 코드를 수정할 때마다 모든 테스트를 수동으로 실행하면 시간이 많이 소요되고 일부 검사를 빠뜨릴 수 있다.

GitHub Actions를 사용하면 코드를 Push하거나 PR을 생성할 때 자동으로 테스트를 수행하도록 설정할 수 있다.

### 2-2. 코드 품질 유지

여러 팀원이 개발하는 프로젝트에서는 서로 다른 환경에서 작성된 코드가 통합된다.

이 과정에서 다음과 같은 문제가 발생할 수 있다.

- 기존 기능과의 충돌
- 패키지 의존성 오류
- 잘못된 코드 스타일
- 테스트 실패
- 빌드 오류

CI 파이프라인을 구성하면 코드가 통합되기 전에 일부 문제를 발견할 수 있다.

### 2-3. 개발 환경 차이 감소

로컬 컴퓨터에서는 정상 동작하는 코드가 다른 환경에서 실패할 수 있다.

GitHub Actions는 지정된 Runner 환경에서 테스트를 실행하기 때문에 개발자의 로컬 환경 외에서도 코드의 동작을 확인할 수 있다.

단, CI 환경이 실제 운영 환경과 완전히 동일한 것은 아니다.

### 2-4. 배포 과정 자동화

테스트와 빌드가 완료된 후 애플리케이션을 배포하도록 구성할 수 있다.

예를 들어 다음과 같은 흐름이다.

```text
코드 변경
    ↓
자동 테스트
    ↓
빌드
    ↓
보안 검사
    ↓
배포 승인
    ↓
운영 서버 배포
```

실제 자동 배포 여부와 승인 절차는 프로젝트의 워크플로 설정에 따라 달라진다.

---

## 3. 동작 원리 (How)

### 3-1. GitHub Actions 실행 흐름

```text
개발자가 코드 수정
        ↓
Git Commit 및 Push
        ↓
GitHub 이벤트 발생
(push 또는 pull_request)
        ↓
Workflow 실행 조건 확인
        ↓
Runner 준비
        ↓
Job 실행
        ↓
Step 순차 실행
        ↓
테스트 및 빌드 수행
        ↓
실행 결과 기록
        ↓
GitHub Actions에서 결과 확인
```

### 3-2. 워크플로 파일 위치

GitHub Actions의 워크플로 파일은 일반적으로 다음 경로에 저장한다.

```text
project/
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
├── tests/
├── pyproject.toml
└── README.md
```

워크플로 파일은 YAML 형식으로 작성하며 `.yml` 또는 `.yaml` 확장자를 사용할 수 있다.

### 3-3. 주요 YAML 키워드

| 키워드 | 역할 |
|---|---|
| `name` | 워크플로 이름 |
| `on` | 실행 이벤트 |
| `jobs` | 실행할 Job 정의 |
| `runs-on` | Runner 실행 환경 |
| `steps` | Job 안에서 실행할 작업 |
| `uses` | 재사용 가능한 Action 실행 |
| `run` | 명령어 실행 |
| `with` | Action에 전달할 입력값 |
| `env` | 환경변수 설정 |
| `needs` | Job 간 실행 의존성 |
| `permissions` | GITHUB_TOKEN의 권한 지정 |

---

## 4. 사용 방법 (Usage)

### 4-1. 간단한 Python 프로젝트 준비

다음과 같은 구조를 가정한다.

```text
project/
├── .github/
│   └── workflows/
│       └── ci.yml
├── calculator.py
└── tests/
    └── test_calculator.py
```

**calculator.py**

```python
def add(a: int, b: int) -> int:
    return a + b
```

**tests/test_calculator.py**

```python
from calculator import add

def test_add():
    assert add(2, 3) == 5

def test_add_negative():
    assert add(-1, 1) == 0
```

### 4-2. pytest 설치

로컬 환경에 테스트 라이브러리를 설치한다.

```bash
python -m pip install pytest
```

테스트 실행:

```bash
python -m pytest
```

정상적으로 실행되면 작성한 두 테스트가 통과해야 한다.

### 4-3. GitHub Actions 워크플로 작성

`.github/workflows/ci.yml`

```yaml
name: Python CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          python -m pip install pytest

      - name: Run tests
        run: python -m pytest
```

이 코드는 GitHub Actions의 구조를 학습하기 위한 예시다. `checkout@v4`, `setup-python@v5`는 예시 버전이며, 실제 프로젝트에서는 현재 지원되는 버전을 확인하고 보안 요구에 따라 전체 커밋 SHA로 고정하는 것이 좋다.

### 4-4. 워크플로 설명

**① name**

```yaml
name: Python CI
```

GitHub Actions 화면에서 표시할 워크플로 이름이다.

**② on**

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
```

`main` 브랜치에 Push되거나 `main`을 대상으로 하는 Pull Request 이벤트가 발생할 때 실행하도록 지정한다.

**③ permissions**

```yaml
permissions:
  contents: read
```

워크플로에서 사용하는 `GITHUB_TOKEN`에 저장소 콘텐츠 읽기 권한을 부여한다.

이처럼 필요한 권한만 부여하는 것을 최소 권한 원칙이라고 한다.

**④ runs-on**

```yaml
runs-on: ubuntu-latest
```

Job을 실행할 Runner 환경을 지정한다.

`ubuntu-latest`는 GitHub에서 제공하는 Ubuntu Runner 라벨이며, 실제 운영체제 버전은 시간이 지나면서 변경될 수 있다.

**⑤ uses**

```yaml
uses: actions/checkout@v4
```

저장소 코드를 Runner에서 사용할 수 있도록 Checkout Action을 실행한다.

**⑥ run**

```yaml
run: python -m pytest
```

Runner에서 명령어를 실행한다.

### 4-5. GitHub에 업로드

워크플로 파일을 작성한 다음 다음 명령어로 커밋한다.

```bash
git add .github/workflows/ci.yml
git commit -m "ci: add Python test workflow"
git push
```

Push 후 GitHub 저장소의 `Actions` 탭에서 실행 결과를 확인할 수 있다.

### 4-6. 실행 결과 확인

Actions 화면에서는 다음 내용을 확인할 수 있다.

- 워크플로 실행 여부
- 실행된 Job과 Step
- 성공 또는 실패 상태
- 테스트 로그
- 실행 시간
- 실패 지점

테스트가 실패한 경우 해당 Job을 선택해 오류 로그를 확인할 수 있다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI 백엔드 프로젝트

FastAPI 프로젝트에서 API 수정 시마다 자동 테스트를 실행하도록 구성한다고 가정한다.

```text
backend/
├── .github/
│   └── workflows/
│       └── backend-ci.yml
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
│   └── test_main.py
├── pyproject.toml
└── README.md
```

### 5-1. 자동 검증 대상

| 검증 항목 | 목적 |
|---|---|
| Unit Test | 개별 함수 및 기능 검증 |
| Integration Test | 모듈이나 서비스 간 연동 검증 |
| Lint | 코드 품질 및 스타일 점검 |
| Type Check | 타입 관련 오류 검토 |
| Dependency Check | 의존성 취약점과 버전 문제 확인 |
| Build Test | 패키지 빌드 가능 여부 확인 |

모든 검사를 처음부터 구성할 필요는 없다. 프로젝트 규모에 맞게 단계적으로 추가할 수 있다.

### 5-2. PR과 CI 연동

```text
개발자가 기능 구현
       ↓
feature 브랜치 Push
       ↓
Pull Request 생성
       ↓
GitHub Actions 실행
       ↓
pytest 검사
       ↓
테스트 성공?
   ├── No → 수정 후 Push → 재검사
   └── Yes
       ↓
코드 리뷰
       ↓
main 또는 develop에 병합
```

GitHub의 브랜치 규칙에서 필수 상태 검사를 설정하면 특정 검사가 성공해야 병합하도록 제한할 수 있다.

### 5-3. 실습 평가 기준

- PR 생성 시 워크플로가 실행되는가?
- 정상 코드에서는 테스트가 통과하는가?
- 오류가 있는 코드에서는 테스트가 실패하는가?
- 실패 로그로 원인을 확인할 수 있는가?
- 필요한 권한만 부여했는가?

실습 결과는 실제 실행 후 기록한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. 로컬 테스트 성공이 CI 성공을 보장하지 않는다

운영체제, Python 버전, 환경변수, 의존성 차이로 인해 CI에서만 오류가 발생할 수 있다.

따라서 로컬 환경과 Runner 환경의 차이를 확인해야 한다.

### 6-2. YAML 문법에 주의해야 한다

YAML은 들여쓰기 구조가 중요하다.

잘못된 들여쓰기는 워크플로 파싱 오류나 의도하지 않은 설정으로 이어질 수 있다.

### 6-3. GitHub Actions의 GITHUB_TOKEN 권한

GitHub Actions는 저장소에 접근하기 위한 `GITHUB_TOKEN`을 사용할 수 있다.

토큰에 불필요하게 많은 권한을 부여하면 워크플로가 침해되었을 때 피해가 커질 수 있다.

따라서 다음 원칙을 적용하는 것이 좋다.

- 기본적으로 읽기 권한을 사용한다.
- 쓰기 권한이 필요한 Job에만 추가 권한을 부여한다.
- 외부 Action의 신뢰성을 검토한다.
- 중요한 배포 작업에는 승인 및 환경 보호 규칙을 고려한다.

### 6-4. 외부 Action 사용 시 공급망 보안 위험

다른 개발자가 제공하는 Action에도 악성 코드나 취약점이 포함될 가능성이 있다.

따라서 다음 방법을 고려한다.

- 신뢰할 수 있는 Action 사용
- Action의 유지보수 상태 확인
- 전체 커밋 SHA로 버전 고정
- 필요한 권한만 제공
- 의존성 변경 사항 검토

태그 방식은 편리하지만 태그가 다른 커밋을 가리키도록 변경될 수 있다.

### 6-5. Pull Request와 Secret 접근

외부 사용자가 Fork한 저장소에서 생성한 PR 워크플로에는 일반적으로 저장소의 Actions Secret이 전달되지 않는다.

단, `GITHUB_TOKEN` 및 이벤트별 권한은 별도로 고려해야 한다.

특히 신뢰할 수 없는 PR 코드를 높은 권한으로 실행하거나 Secret에 접근하도록 구성하지 않도록 주의해야 한다.

### 6-6. 테스트 통과가 보안성을 보장하지 않는다

CI에서 작성된 테스트가 모두 성공하더라도 테스트에서 다루지 않은 문제가 존재할 수 있다.

따라서 필요에 따라 다음 검사를 추가할 수 있다.

- 정적 코드 분석(SAST)
- 의존성 취약점 검사
- Secret Scanning
- 보안 관련 테스트
- 수동 코드 리뷰

### 6-7. 자동화 실행 비용 고려

GitHub Actions의 사용량과 과금 조건은 저장소 공개 여부, Runner 종류, 계정 플랜 등에 따라 달라질 수 있다.

사용량이 많은 프로젝트에서는 불필요한 워크플로 실행을 줄이고 사용량을 확인해야 한다.

---

## 7. 핵심 정리 (Summary)

- GitHub Actions는 GitHub 이벤트를 기반으로 개발 작업을 자동화하는 플랫폼이다.
- CI는 코드 통합과 자동 검증, CD는 소프트웨어 제공 및 배포 자동화와 관련된다.
- Workflow는 `.github/workflows/` 아래의 YAML 파일로 정의한다.
- Workflow는 하나 이상의 Job을 포함하고, Job은 Step으로 구성된다.
- Push와 Pull Request를 기준으로 자동 테스트를 실행할 수 있다.
- CI 결과를 PR의 필수 상태 검사로 활용할 수 있다.
- `GITHUB_TOKEN`에는 필요한 최소 권한만 부여해야 한다.
- 외부 Action과 신뢰할 수 없는 PR 코드에는 공급망 보안 위험이 존재한다.
- 자동 테스트 성공만으로 모든 기능과 보안이 검증되는 것은 아니다.

---

## 8. 참고 자료 (References)

- [GitHub Docs - GitHub Actions](https://docs.github.com/en/actions)
- [GitHub Docs - Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub Docs - Events That Trigger Workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
- [GitHub Docs - Secure Use Reference](https://docs.github.com/en/actions/reference/security/secure-use)
- [pytest 공식 문서](https://docs.pytest.org/en/stable/)

---
