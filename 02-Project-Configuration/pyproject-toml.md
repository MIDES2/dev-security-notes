# pyproject.toml 정리

> **한 줄 요약:** `pyproject.toml`은 Python 프로젝트의 빌드 설정, 프로젝트 메타데이터, 의존성 및 개발 도구 설정을 한곳에서 관리할 수 있는 TOML 형식의 설정 파일이다.

## 1. 개념 (What)

### 1-1. pyproject.toml이란?

`pyproject.toml`은 Python 프로젝트의 설정을 정의하는 파일이다.

프로젝트 이름, 버전, 지원하는 Python 버전, 패키지 의존성, 빌드 도구 등의 정보를 저장할 수 있다.

또한 Ruff, pytest, Black 등의 개발 도구도 `pyproject.toml`을 설정 파일로 사용할 수 있다.

Python 패키징 표준과 관련된 주요 설정은 다음과 같다.

| 항목 | 역할 |
|---|---|
| `[build-system]` | 패키지 빌드에 사용할 도구와 의존성 정의 |
| `[project]` | 프로젝트 이름, 버전, 실행 의존성 등 메타데이터 |
| `[project.optional-dependencies]` | 선택적으로 설치하는 추가 의존성 그룹 |
| `[tool.*]` | 개발 도구별 설정 |

모든 Python 프로젝트에서 이 항목을 전부 사용해야 하는 것은 아니다. 패키징 여부와 사용하는 도구에 따라 필요한 설정이 달라진다.

### 1-2. TOML이란?

TOML은 사람이 읽고 작성하기 쉽도록 설계된 설정 파일 형식이다.

기본적으로 `key = value` 형태를 사용하며, 대괄호를 이용해 설정을 구분할 수 있다.

```toml
name = "example-project"
version = "0.1.0"
debug = false

[database]
host = "localhost"
port = 3306
```

주요 문법:

| 문법 | 의미 |
|---|---|
| `key = "value"` | 문자열 |
| `key = 123` | 정수 |
| `key = true` | Boolean |
| `key = ["a", "b"]` | 배열 |
| `[section]` | 테이블(설정 구역) |
| `# comment` | 주석 |

---

## 2. 사용하는 이유 (Why)

### 2-1. 프로젝트 설정의 일관성 유지

Python 프로젝트에서는 여러 설정 파일을 사용할 수 있다.

예를 들어 다음과 같은 파일들이 있다.

```text
project/
├── setup.py
├── setup.cfg
├── requirements.txt
├── pytest.ini
└── pyproject.toml
```

도구가 지원하는 경우 일부 설정을 `pyproject.toml`에 통합할 수 있다.

다만 모든 설정 파일을 무조건 대체하는 것은 아니다.

### 2-2. 의존성 관리

프로젝트 실행에 필요한 라이브러리를 선언할 수 있다.

```toml
[project]
name = "example-api"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115,<1",
    "uvicorn>=0.30,<1"
]
```

이 예제에서는 FastAPI와 Uvicorn을 실행 의존성으로 선언한다.

패키징 도구는 이 정보를 기반으로 프로젝트를 설치할 때 필요한 라이브러리를 처리할 수 있다.

단, `pyproject.toml`에 버전 범위를 작성했다고 모든 설치 환경에서 완전히 동일한 버전이 보장되는 것은 아니다. 재현 가능한 환경을 위해서는 별도의 버전 잠금 전략이 필요할 수 있다.

### 2-3. 개발 도구 설정 관리

테스트, 코드 스타일, 정적 분석 도구를 동일한 설정 파일에서 관리할 수 있다.

이렇게 하면 팀원 간 개발 규칙을 일관되게 유지하는 데 도움이 된다.

---

## 3. 동작 원리 (How)

Python 패키징 도구가 `pyproject.toml`을 활용하는 일반적인 과정은 다음과 같다.

```text
Python 프로젝트
       ↓
pyproject.toml 작성
       ↓
패키징 도구가 설정 확인
       ↓
빌드 시스템 및 프로젝트 정보 확인
       ↓
필요한 의존성 처리
       ↓
패키지 빌드 또는 설치
```

### 3-1. 세 가지 핵심 영역

**① build-system**

패키지를 빌드할 때 사용할 백엔드와 빌드 의존성을 정의한다.

**② project**

프로젝트 메타데이터와 실행 의존성을 정의한다.

**③ tool**

각 개발 도구에서 사용하는 설정을 정의한다.

`pyproject.toml`을 사용한다고 자동으로 빌드나 테스트가 실행되는 것은 아니다. 실제 동작은 해당 파일을 읽는 도구가 수행한다.

---

## 4. 사용 방법 (Usage)

### 4-1. 프로젝트 구조

```text
example-api/
├── pyproject.toml
├── README.md
├── src/
│   └── example_api/
│       ├── __init__.py
│       └── main.py
└── tests/
    └── test_main.py
```

여기서는 패키지 형태로 설치할 수 있는 Python 프로젝트를 예제로 사용한다.

### 4-2. pyproject.toml 작성 예시

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "example-api"
version = "0.1.0"
description = "Example FastAPI project"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115,<1",
    "uvicorn>=0.30,<1"
]

[project.optional-dependencies]
dev = [
    "pytest>=8,<10",
    "httpx>=0.27,<1"
]

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

위 코드는 학습용 예시이며, 실제 프로젝트에서 사용하기 전에는 각 라이브러리의 Python 버전 호환성과 의존성을 확인해야 한다.

### 4-3. 설정 항목 설명

| 항목 | 설명 |
|---|---|
| `requires` | 패키지 빌드에 필요한 도구 |
| `build-backend` | 실제 패키지 빌드를 수행할 백엔드 |
| `name` | 프로젝트 배포 이름 |
| `version` | 프로젝트 버전 |
| `description` | 프로젝트에 대한 간단한 설명 |
| `requires-python` | 지원하는 Python 버전 |
| `dependencies` | 실행 시 필요한 라이브러리 |
| `optional-dependencies` | 선택적으로 설치할 라이브러리 |
| `tool.pytest.ini_options` | pytest 설정 |

### 4-4. 가상환경 생성 및 설치

Windows PowerShell 기준:

```powershell
python -m venv .venv
```

가상환경의 Python을 직접 사용하면 활성화 명령 없이도 설치할 수 있다.

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

`-e`는 Editable Install을 의미한다.

개발 중 소스코드를 수정했을 때 일반적으로 패키지 전체를 다시 설치하지 않고 변경 사항을 반영할 수 있게 해 준다.

`.[dev]`는 현재 프로젝트와 함께 `dev`라는 선택 의존성 그룹을 설치한다는 뜻이다.

### 4-5. 테스트 실행

```powershell
.\.venv\Scripts\python.exe -m pytest
```

`[tool.pytest.ini_options]`에 설정한 테스트 경로 등을 pytest가 참고해 테스트를 실행한다.

### 4-6. 패키지 빌드

빌드 도구를 설치한다.

```powershell
.\.venv\Scripts\python.exe -m pip install build
```

패키지를 빌드한다.

```powershell
.\.venv\Scripts\python.exe -m build
```

정상적으로 빌드되면 일반적으로 `dist/` 디렉터리에 배포용 파일이 생성된다.

예를 들어 다음과 같은 파일이다.

```text
dist/
├── example_api-0.1.0.tar.gz
└── example_api-0.1.0-py3-none-any.whl
```

- `.tar.gz`: 소스 배포 파일(sdist)
- `.whl`: 설치 가능한 Wheel 패키지

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI 프로젝트

프로젝트 실행과 개발 도구 설정을 함께 관리한다고 가정한다.

```text
backend/
├── pyproject.toml
├── README.md
├── src/
│   └── example_api/
└── tests/
```

`pyproject.toml`을 활용하면 다음 정보를 공유할 수 있다.

1. 프로젝트에서 지원하는 Python 버전
2. 애플리케이션 실행에 필요한 라이브러리
3. 테스트에 필요한 라이브러리
4. 사용할 패키지 빌드 도구
5. 테스트 디렉터리와 도구 설정

### 직접 확인할 실습

- 가상환경을 새로 생성한다.
- `pyproject.toml`을 작성한다.
- 프로젝트를 Editable 방식으로 설치한다.
- 테스트를 실행한다.
- 패키지를 빌드한다.
- 생성된 Wheel 파일을 확인한다.

이 과정을 통해 설정 파일이 실제 패키지 설치와 빌드에서 어떻게 사용되는지 확인할 수 있다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. pyproject.toml과 requirements.txt는 같은 파일이 아니다

| 구분 | pyproject.toml | requirements.txt |
|---|---|---|
| 주요 목적 | 프로젝트 메타데이터, 빌드, 도구 및 의존성 설정 | pip 설치 요구사항 지정 |
| 형식 | TOML | pip 요구사항 문법 |
| 빌드 설정 | 가능 | 일반적으로 사용하지 않음 |
| 패키지 메타데이터 | 가능 | 제공하지 않음 |
| 도구 설정 | 가능 | 제공하지 않음 |

두 파일은 서로 대체하는 경우도 있지만 함께 사용할 수도 있다.

`requirements.txt`에 정확한 버전을 기록하거나 잠금 파일을 활용해 설치 환경의 재현성을 높일 수 있다.

### 6-2. TOML 문법 오류에 주의해야 한다

잘못된 예:

```toml
name = example-api
```

올바른 예:

```toml
name = "example-api"
```

TOML에서는 일반 문자열을 따옴표로 감싸야 한다.

### 6-3. 의존성 충돌이 발생할 수 있다

프로젝트에서 사용하는 패키지들이 서로 호환되지 않는 버전을 요구하면 설치 오류가 발생할 수 있다.

이 경우 Python 버전, 패키지 버전 범위, 라이브러리 간 의존성 등을 확인해야 한다.

### 6-4. pyproject.toml에 비밀정보를 저장하면 안 된다

`pyproject.toml`은 일반적으로 GitHub에 커밋하는 파일이다.

따라서 실제 API 키, 데이터베이스 비밀번호, 개인 인증 토큰 등을 작성하지 않아야 한다.

민감정보는 별도의 안전한 설정 방식이나 비밀정보 관리 서비스를 통해 전달한다.

### 6-5. 빌드 도구마다 지원하는 설정이 다를 수 있다

Setuptools, Hatchling, Poetry 등의 도구는 공통으로 표준화된 항목도 있지만 도구별 고유 설정도 존재한다.

따라서 사용할 도구의 공식 문서를 확인해야 한다.

---

## 7. 핵심 정리 (Summary)

- `pyproject.toml`은 Python 프로젝트의 빌드, 메타데이터, 의존성 및 개발 도구 설정에 사용된다.
- TOML은 사람이 읽기 쉬운 설정 파일 형식이다.
- `[build-system]`은 패키지 빌드 시스템을 정의한다.
- `[project]`는 프로젝트 메타데이터와 실행 의존성을 정의한다.
- `[tool.*]`은 pytest 등 개별 도구의 설정에 사용된다.
- `requirements.txt`와 역할이 다르며 함께 사용할 수 있다.
- `pyproject.toml` 자체가 의존성을 설치하거나 테스트를 실행하지는 않는다.
- 실제 인증정보는 공개 설정 파일에 포함하지 않아야 한다.

---

## 8. 참고 자료 (References)

- [Python Packaging User Guide - Writing your pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)
- [Python Packaging - pyproject.toml Specification](https://packaging.python.org/en/latest/specifications/pyproject-toml/)
- [Python 공식 문서 - tomllib](https://docs.python.org/3/library/tomllib.html)
- [Setuptools 공식 문서](https://setuptools.pypa.io/en/latest/)

---
