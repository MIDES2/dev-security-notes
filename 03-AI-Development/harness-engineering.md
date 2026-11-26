# Harness Engineering 정리

> **한 줄 요약:** Harness Engineering은 AI 에이전트가 개발 작업을 안정적으로 수행할 수 있도록 프로젝트 환경, 지침, 도구, 실행 권한, 테스트 및 피드백 체계를 설계하고 개선하는 엔지니어링 방식이다.

## 1. 개념 (What)

### 1-1. Harness Engineering이란?

Harness Engineering(하네스 엔지니어링)은 AI 에이전트가 주어진 작업을 안정적으로 수행하도록 주변 실행 환경과 검증 체계를 구축하는 접근 방식이다.

AI에게 단순히 코드를 작성하라고 요청하는 것에서 나아가 다음 요소를 설계한다.

- 프로젝트 구조 및 개발 규칙
- AI 에이전트가 참고할 문서
- 사용할 수 있는 도구와 실행 환경
- 코드 작성 및 수정 절차
- 자동 테스트 및 품질 검사
- 실행 결과에 대한 피드백
- 오류 발생 시 수정 및 재검증 과정

AI 에이전트가 높은 성능을 가진 모델이더라도 프로젝트 구조나 개발 규칙을 충분히 이해하지 못하면 잘못된 코드를 생성할 수 있다.

따라서 모델 자체의 성능뿐 아니라 AI가 작업하는 환경도 중요하다.

### 1-2. Harness의 의미

Harness는 소프트웨어 분야에서 시스템을 실행하거나 시험하고 제어하기 위해 주변에 구성하는 도구와 환경을 의미할 수 있다.

AI 개발에서 하네스는 에이전트가 사용할 수 있는 도구, 컨텍스트, 제약 조건, 검증 절차 등을 포함한다.

단, Harness Engineering은 특정 하나의 제품이나 파일 형식을 의미하는 것이 아니며, 적용 범위는 문맥과 시스템에 따라 달라질 수 있다.

### 1-3. Prompt Engineering과의 차이

| 구분 | Prompt Engineering | Harness Engineering |
|---|---|---|
| 주요 대상 | 모델에 전달하는 지시와 맥락 | AI가 작업하는 전체 실행 환경 |
| 핵심 목적 | 요청을 정확하게 이해하고 수행하도록 유도 | 작업을 반복 가능하고 검증 가능하게 구성 |
| 주요 요소 | 프롬프트, 예시, 출력 형식 | 지침, 도구, 테스트, 권한, 피드백 |
| 검증 방법 | 모델 응답의 적절성 평가 | 실제 실행 결과 및 테스트 확인 |
| 적용 범위 | 개별 요청 또는 프롬프트 구성 | 지속적인 개발 작업과 운영 체계 |

두 방식은 서로 배타적인 관계가 아니다.

Prompt Engineering은 Harness Engineering 안에서 사용되는 요소 중 하나가 될 수 있다.

---

## 2. 사용하는 이유 (Why)

### 2-1. AI가 프로젝트를 충분히 이해하지 못하는 문제

AI에게 단순히 다음과 같이 요청했다고 가정한다.

> FastAPI 로그인 기능을 만들어 줘.

AI가 기존 프로젝트 구조를 충분히 확인하지 않으면 다음 문제가 발생할 수 있다.

- 기존 인증 로직과 다른 구조로 구현
- 이미 존재하는 기능 중복 개발
- 필요한 테스트 누락
- 기존 API와 호환되지 않는 코드 작성
- 환경변수나 인증정보를 부적절하게 처리

프로젝트 지침과 관련 문서를 제공하면 AI가 기존 설계를 참고하도록 유도할 수 있다.

### 2-2. 생성된 코드의 정확성 검증

AI가 작성한 코드가 문법적으로 올바르더라도 실제 요구사항을 만족한다는 보장은 없다.

예를 들어 로그인 API가 정상 요청에서는 작동하지만 만료된 토큰이나 잘못된 입력에서는 오류를 발생시킬 수 있다.

따라서 코드를 생성한 후 자동 테스트와 검토를 수행하는 과정이 필요하다.

### 2-3. 반복 작업의 효율 개선

프로젝트마다 반복적으로 필요한 작업이 존재한다.

- 프로젝트 구조 확인
- 의존성 설치
- 테스트 실행
- 코드 스타일 검사
- 변경 사항 검토
- 오류 확인

이러한 작업을 명확한 절차와 도구로 구성하면 반복적인 지시를 줄이고 개발 과정을 일관되게 유지할 수 있다.

### 2-4. 사람의 검토 부담을 줄이기 위한 기반

AI가 생성한 코드가 많아질수록 개발자가 모든 변경 사항을 직접 검토하는 데 많은 시간이 필요할 수 있다.

자동 테스트, 정적 분석, 보안 검사 등을 적용하면 기계적으로 확인 가능한 항목을 먼저 검증할 수 있다.

다만 자동 검사를 통과하더라도 비즈니스 로직, 설계 적합성, 보안 위험 등에 대해서는 추가 검토가 필요하다.

---

## 3. 동작 원리 (How)

### 3-1. AI 개발 하네스의 기본 구조

```text
사용자 요구사항
       ↓
작업 목표 및 완료 조건 정의
       ↓
프로젝트 컨텍스트 제공
(README, AGENTS.md, 설계 문서)
       ↓
AI 에이전트 작업 계획
       ↓
코드 생성 또는 수정
       ↓
자동 검증
(Tests / Lint / Type Check)
       ↓
검증 결과 확인
       ↓
실패 ──→ 원인 분석
  ↑          ↓
  └──── 코드 수정 및 재검증
              ↓
          검증 통과
              ↓
        코드 리뷰 및 승인
              ↓
          최종 반영
```

이 흐름은 Harness Engineering을 이해하기 위한 일반적인 예시다.

실제 시스템에서는 에이전트의 권한, 도구 지원 여부, 작업 위험도 등에 따라 순서와 자동화 수준이 달라질 수 있다.

### 3-2. 주요 구성 요소

**① Context — 컨텍스트**

AI가 작업에 필요한 프로젝트 정보를 확인할 수 있도록 구성한다.

예시:
- README.md
- AGENTS.md
- 기술 설계 문서
- API 명세
- 기존 코드 및 테스트

**② Tools — 도구**

에이전트가 작업에 사용할 수 있는 도구를 제공한다.

예시:
- 파일 탐색 및 수정
- 터미널 명령어 실행
- 테스트 실행
- Git 변경 사항 확인

**③ Constraints — 제약 및 권한**

AI가 작업할 때 지켜야 하는 제한을 정의한다.

예시:
- 수정 가능한 디렉터리
- 실행 가능한 명령어
- 외부 네트워크 접근 정책
- 비밀정보 접근 제한
- 중요한 작업에 대한 승인 절차

**④ Verification — 검증**

생성된 코드가 요구사항을 만족하는지 확인한다.

예시:
- 단위 테스트
- 통합 테스트
- 정적 분석
- 타입 검사
- 보안 검사

**⑤ Feedback — 피드백**

검증 결과를 바탕으로 다음 작업을 결정한다.

테스트 실패 시 에러 로그를 확인하고, 원인을 분석한 뒤 코드를 수정해 다시 검증한다.

### 3-3. AGENTS.md와의 관계

`AGENTS.md`는 Harness Engineering에서 사용할 수 있는 프로젝트 지침 파일 중 하나다.

예를 들어 다음 규칙을 정의할 수 있다.

- 기능 수정 후 테스트 실행
- 기존 API 규약 유지
- 민감정보 하드코딩 금지
- 수정 파일과 테스트 결과 보고

하지만 `AGENTS.md`만 생성했다고 완성된 하네스가 구축되는 것은 아니다.

실제 테스트 환경, 도구, 권한 및 검증 절차가 함께 필요하다.

---

## 4. 사용 방법 (Usage)

### 4-1. 프로젝트 구조 설계

다음은 Python/FastAPI 프로젝트에 AI 개발 하네스를 적용하는 예시다.

```text
project/
├── AGENTS.md
├── README.md
├── pyproject.toml
├── .gitignore
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
│   └── test_main.py
└── docs/
    └── architecture.md
```

각 파일의 역할은 다음과 같다.

| 파일 | 역할 |
|---|---|
| `AGENTS.md` | AI 개발 지침 |
| `README.md` | 프로젝트 소개 및 실행 방법 |
| `pyproject.toml` | Python 설정 및 의존성 |
| `.gitignore` | Git 추적 제외 설정 |
| `ci.yml` | GitHub Actions 자동 테스트 |
| `tests/` | 자동 검증 코드 |
| `architecture.md` | 시스템 구조 및 설계 설명 |

### 4-2. AGENTS.md 작성

프로젝트에 다음과 같은 지침을 추가한다.

    # Development Instructions

    ## Project
    - Python 3.11+ FastAPI project.
    - Application code is located in app/.
    - Tests are located in tests/.

    ## Rules
    - Follow the existing project structure.
    - Do not hardcode credentials.
    - Validate external input.
    - Avoid unnecessary dependencies.

    ## Verification
    - Run python -m pytest after changes.
    - Report failing tests.
    - Summarize modified files.

실제로 에이전트가 이 파일을 읽는지는 사용하는 AI 도구의 지원 방식에 따라 달라진다.

### 4-3. 자동 테스트 작성

다음과 같은 FastAPI 코드를 작성했다고 가정한다.

**app/main.py**

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/health")
def health():
    return {"status": "ok"}
```

**tests/test_main.py**

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health():
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

### 4-4. 의존성 설정

**pyproject.toml**

```toml
[project]
name = "harness-example"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115,<1",
    "uvicorn>=0.30,<1"
]

[dependency-groups]
dev = [
    "pytest>=8,<10",
    "httpx>=0.27,<1"
]
```

위 예시는 `dependency-groups`를 지원하는 최신 패키징 도구를 사용하는 경우를 가정한다. 실제 설치 환경에서는 도구의 지원 여부를 확인해야 한다.

### 4-5. 테스트 실행

```bash
python -m pytest
```

테스트가 실패하면 어떤 조건이 충족되지 않았는지 확인하고 코드를 수정한다.

테스트가 성공하더라도 미작성된 테스트 케이스까지 검증되었다는 의미는 아니다.

### 4-6. GitHub Actions 연동

**.github/workflows/ci.yml**

```yaml
name: Python CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          python -m pip install fastapi httpx pytest

      - name: Run tests
        run: python -m pytest
```

이 워크플로는 Push 또는 PR 이벤트에서 Python 테스트를 실행하는 예시다.

실제 프로젝트에서는 사용하는 Action 버전과 의존성을 확인하고, 가능한 경우 Action을 특정 커밋 SHA로 고정하는 등 공급망 보안도 고려해야 한다.

### 4-7. AI 에이전트에게 작업 요청

하네스가 구성된 프로젝트에서는 다음과 같이 작업을 요청할 수 있다.

> 기존 프로젝트 구조와 AGENTS.md 지침을 확인한 후 사용자 조회 API를 구현해 줘. 새로운 기능에 대한 테스트를 작성하고, 전체 테스트를 실행한 뒤 수정한 파일과 테스트 결과를 보고해 줘. 기존 인증 로직은 변경하지 마.

좋은 작업 지시에는 다음 요소가 포함된다.

1. 작업 목표
2. 수정 범위
3. 지켜야 할 규칙
4. 검증 조건
5. 결과 보고 형식

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: AI 보안 API 개발

개인 또는 팀 프로젝트에서 AI를 활용해 개인정보 탐지 API를 개발한다고 가정한다.

### 5-1. 작업 목표 정의

**요구사항**

- 입력 문자열에서 이메일 주소를 탐지한다.
- 탐지된 이메일은 마스킹한다.
- 정상 입력과 예외 입력을 처리한다.
- 기존 API 응답 구조를 유지한다.

### 5-2. 완료 조건 정의

| 항목 | 검증 조건 |
|---|---|
| 정상 입력 | 이메일 주소 탐지 및 마스킹 |
| 이메일 없음 | 기존 문자열 유지 |
| 빈 문자열 | 정책에 맞는 결과 반환 |
| API 응답 | 정의한 JSON 형식 유지 |
| 기존 기능 | 회귀 테스트 통과 |

### 5-3. AI 작업 요청

```text
프로젝트의 AGENTS.md와 기존 API 구조를 확인해 줘.

이메일 마스킹 기능을 추가하되,
기존 API 응답 구조를 유지해 줘.

정상 입력, 이메일이 없는 입력,
빈 문자열에 대한 테스트를 작성하고
테스트 결과를 보고해 줘.
```

### 5-4. 검증 및 피드백

AI가 작업을 마쳤다면 다음 항목을 확인한다.

- 요구사항에 맞게 구현했는가?
- 기존 API와 호환되는가?
- 테스트가 실제로 실행되었는가?
- 테스트가 의미 있는 조건을 검증하는가?
- 예상하지 못한 파일 변경은 없는가?
- 민감정보가 노출되지 않았는가?

문제가 발견되면 테스트 결과와 오류 정보를 바탕으로 수정한다.

### 5-5. 효과 평가 방법

Harness Engineering을 적용하기 전과 후의 개발 결과를 비교할 수 있다.

| 평가 항목 | 측정 기준 |
|---|---|
| 작업 성공률 | 요구사항을 충족한 작업 비율 |
| 테스트 통과율 | 실행한 테스트 중 통과 비율 |
| 수정 반복 횟수 | 작업 완료까지 필요한 수정 횟수 |
| 규칙 위반 횟수 | 프로젝트 지침을 위반한 횟수 |
| 리뷰 지적 사항 | 코드 리뷰에서 발견된 문제 수 |
| 작업 완료 시간 | 동일한 작업을 완료하는 데 걸린 시간 |

비교할 때는 작업 난이도와 평가 조건을 가능한 한 동일하게 유지해야 한다.

하네스를 적용했다고 반드시 모든 지표가 개선되는 것은 아니며, 효과는 실제 측정을 통해 확인해야 한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. AGENTS.md만으로 충분하지 않다

프로젝트 지침을 작성하더라도 AI가 모든 규칙을 정확하게 준수한다는 보장은 없다.

따라서 자동 테스트, 코드 리뷰, 보안 검사 등을 함께 사용해야 한다.

### 6-2. 테스트 통과가 코드의 완전한 정확성을 의미하지 않는다

테스트에서 다루지 않은 오류는 발견되지 않을 수 있다.

특히 다음과 같은 테스트가 필요할 수 있다.

- 정상 입력
- 경계값
- 잘못된 입력
- 권한 없는 요청
- 예외 상황
- 기존 기능과의 호환성

또한 AI가 구현 코드와 테스트 코드를 모두 수정할 수 있다면 테스트 자체가 잘못 변경되는지도 검토해야 한다.

### 6-3. AI에게 과도한 권한을 부여하면 위험할 수 있다

AI에게 파일 삭제, 외부 API 호출, 서버 변경 등의 권한을 제공할 때는 주의해야 한다.

권장하는 방법은 다음과 같다.

- 최소 권한 부여
- 중요한 작업에 대한 승인
- 격리된 실행 환경 사용
- 인증정보 접근 제한
- 변경 내역 검토

### 6-4. 무제한 반복 수정은 적절하지 않다

AI가 테스트 실패 후 무조건 재시도하도록 구성하면 같은 오류가 반복되거나 불필요한 변경이 누적될 수 있다.

따라서 다음 조건을 고려할 수 있다.

- 최대 재시도 횟수
- 동일 오류 반복 시 중단
- 변경 범위 제한
- 해결 불가능한 문제 보고
- 사람의 검토 요청

### 6-5. AI가 작성한 테스트를 그대로 신뢰하면 안 된다

AI가 기능 구현과 테스트를 동시에 작성할 경우 잘못된 구현에 맞춰 테스트가 작성될 가능성도 있다.

중요한 요구사항은 미리 정의하고, 독립적인 테스트 및 코드 리뷰를 통해 검증하는 것이 좋다.

### 6-6. 프로젝트 문서가 오래되면 잘못된 작업을 유도할 수 있다

기술 스택이나 폴더 구조가 바뀌었는데 `AGENTS.md`와 설계 문서를 수정하지 않으면 AI가 오래된 정보를 기준으로 작업할 수 있다.

따라서 프로젝트가 변경될 때 관련 문서를 함께 관리해야 한다.

### 6-7. 입력 문서도 신뢰할 수 있는 것은 아니다

AI 에이전트가 읽는 외부 문서나 코드 주석 등에 악의적인 지시가 포함될 수 있다.

이러한 프롬프트 인젝션 위험을 고려해 신뢰할 수 없는 콘텐츠가 실행 지침으로 취급되지 않도록 권한과 도구 사용 범위를 제한해야 한다.

---

## 7. 핵심 정리 (Summary)

- Harness Engineering은 AI 에이전트의 개발 환경과 검증 체계를 설계하는 접근 방식이다.
- 단순 프롬프트 작성뿐 아니라 프로젝트 문서, 도구, 실행 환경, 권한, 자동 테스트 등을 포함한다.
- `AGENTS.md`는 하네스의 구성 요소 중 하나이며, 그 자체가 전체 하네스는 아니다.
- AI가 작성한 코드는 실제 실행과 테스트를 통해 검증해야 한다.
- 테스트 실패 → 원인 분석 → 수정 → 재검증의 피드백 과정을 구성할 수 있다.
- AI의 작업 권한은 최소화하고 중요한 변경 사항은 검토해야 한다.
- 테스트 통과만으로 모든 기능과 보안이 보장되지는 않는다.
- 하네스의 효과는 성공률, 오류 횟수, 리뷰 결과 등 객관적인 기준으로 평가하는 것이 좋다.

---

## 8. 참고 자료 (References)

- [OpenAI - Harness Engineering: Leveraging Codex in an Agent-First World](https://openai.com/index/harness-engineering/)
- [OpenAI Cookbook - Agent Improvement Loop](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)
- [OpenAI Developers - Iterating Development Workflows with Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex)
- [GitHub Docs - GitHub Actions](https://docs.github.com/en/actions)
- [pytest Documentation](https://docs.pytest.org/en/stable/)

---
