# AGENTS.md 정리

> **한 줄 요약:** `AGENTS.md`는 AI 코딩 에이전트가 프로젝트의 구조, 개발 규칙, 테스트 방법 등을 이해하고 일관되게 작업하도록 안내하는 Markdown 지침 파일이다.

## 1. 개념 (What)

### 1-1. AGENTS.md란?

`AGENTS.md`는 AI 코딩 에이전트에게 프로젝트별 작업 지침을 전달하기 위한 Markdown 파일이다.

AI 에이전트는 코드를 작성하거나 수정할 수 있지만, 프로젝트마다 사용하는 기술 스택, 폴더 구조, 코딩 규칙, 테스트 방법을 자동으로 정확하게 파악하는 것은 아니다.

이때 `AGENTS.md`에 필요한 규칙을 작성하면 해당 파일을 지원하는 AI 에이전트가 작업할 때 이를 참고할 수 있다.

대표적으로 OpenAI Codex가 `AGENTS.md`를 프로젝트 지침 파일로 지원한다.

다만 모든 AI 개발 도구가 동일한 파일명이나 적용 규칙을 지원하는 것은 아니다.

### 1-2. 주요 역할

- **프로젝트 정보 제공:** 사용 기술, 폴더 구조, 실행 방법을 전달한다.
- **개발 규칙 통일:** 네이밍, 코딩 스타일, 아키텍처 규칙 등을 지정한다.
- **작업 범위 제한:** 수정 가능한 파일과 주의해야 할 영역을 안내한다.
- **테스트 지침 제공:** 코드 수정 후 실행할 테스트와 검증 방법을 지정한다.
- **보안 규칙 안내:** 인증정보 노출 금지, 비밀정보 처리 방법 등을 명시한다.
- **협업 효율 개선:** 반복해서 전달해야 하는 작업 규칙을 문서화한다.

### 1-3. README.md와 AGENTS.md의 차이

| 구분 | README.md | AGENTS.md |
|---|---|---|
| 주요 대상 | 개발자, 사용자 | AI 코딩 에이전트 |
| 주요 목적 | 프로젝트 소개 및 사용법 안내 | AI의 작업 방식과 규칙 지정 |
| 포함 내용 | 설치, 실행, 기능 설명 | 코드 수정 규칙, 테스트, 주의사항 |
| 사용 시점 | 프로젝트를 이해하거나 사용할 때 | AI가 프로젝트 작업을 수행할 때 |

`README.md`는 프로젝트가 무엇인지 설명하고, `AGENTS.md`는 에이전트가 프로젝트에서 어떻게 작업해야 하는지 설명하는 데 중점을 둔다.

두 파일의 역할은 서로 보완적이다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 반복적인 지시 감소

AI에게 작업을 맡길 때마다 다음과 같은 지시를 반복해야 할 수 있다.

- Python 3.11 이상을 기준으로 작성할 것
- 기존 폴더 구조를 유지할 것
- 테스트 코드를 추가할 것
- API 키를 코드에 직접 작성하지 말 것

이러한 규칙을 `AGENTS.md`에 미리 작성하면 지원되는 에이전트가 프로젝트 작업 시 참고할 수 있다.

### 2-2. 일관성 없는 코드 수정 방지

AI가 기존 프로젝트의 구조를 충분히 파악하지 못하면 불필요한 파일을 만들거나 기존 코드와 다른 방식으로 기능을 구현할 수 있다.

예를 들어 FastAPI 프로젝트에서 기존에는 `app/routers/`에 API 라우터를 관리했는데 AI가 `main.py`에 모든 API 코드를 작성하는 상황이 발생할 수 있다.

프로젝트 구조와 작성 규칙을 명시하면 이러한 불일치 가능성을 줄일 수 있다.

단, 지침 파일이 존재한다고 모든 규칙이 반드시 준수되는 것은 아니므로 결과 검증이 필요하다.

### 2-3. 테스트 및 보안 기준 유지

AI가 새로운 기능을 구현하더라도 테스트가 실패하거나 인증정보를 노출하면 문제가 발생할 수 있다.

`AGENTS.md`에 테스트 명령어, 비밀정보 처리 규칙, 작업 후 확인 사항을 명시하면 에이전트가 이를 작업 과정에 반영하도록 안내할 수 있다.

---

## 3. 동작 원리 (How)

`AGENTS.md`를 지원하는 AI 코딩 에이전트의 일반적인 작업 흐름은 다음과 같다.

```text
사용자의 개발 요청
        ↓
AI 코딩 에이전트 실행
        ↓
프로젝트 지침 확인
(AGENTS.md 등)
        ↓
프로젝트 코드 및 구조 파악
        ↓
규칙을 참고해 코드 작성·수정
        ↓
테스트 및 검증
        ↓
변경 결과 보고
        ↓
개발자의 최종 검토
```

### 3-1. 적용 범위

Codex에서는 저장소 루트와 하위 폴더에 `AGENTS.md`를 배치해 지침의 적용 범위를 구분할 수 있다.

예시:

```text
project/
├── AGENTS.md
├── backend/
│   ├── AGENTS.md
│   └── main.py
└── frontend/
    └── src/
```

- 루트의 `AGENTS.md`: 프로젝트 전체에 적용할 공통 규칙
- `backend/AGENTS.md`: 백엔드 관련 세부 규칙

하위 디렉터리의 지침은 상위 규칙과 함께 적용되며, 동일한 항목에서 충돌하는 경우 해당 경로에 더 가까운 규칙이 우선할 수 있다.

구체적인 탐색 순서와 우선순위는 사용하는 에이전트의 공식 문서를 확인해야 한다.

---

## 4. 사용 방법 (Usage)

### 4-1. 파일 생성

프로젝트 최상위 디렉터리에 `AGENTS.md`를 생성한다.

```text
project/
├── AGENTS.md
├── README.md
├── pyproject.toml
└── app/
    └── main.py
```

### 4-2. 기본 작성 예시

다음은 Python/FastAPI 프로젝트에 사용할 수 있는 예시다.

**AGENTS.md**

    # Project Instructions

    ## Project Overview
    - This project is a FastAPI backend.
    - Python 3.11 or newer is used.

    ## Project Structure
    - app/: Application source code
    - tests/: Automated tests
    - docs/: Technical documentation

    ## Coding Rules
    - Follow existing code conventions.
    - Use type hints for new functions.
    - Keep API routes separate from business logic.
    - Avoid unnecessary dependencies.

    ## Security Rules
    - Never hardcode API keys or passwords.
    - Do not commit .env files.
    - Validate external input.

    ## Testing
    - Run: python -m pytest
    - Add tests for new functionality.
    - Report any failing tests.

    ## Change Policy
    - Modify only files relevant to the task.
    - Do not remove existing features without approval.
    - Summarize changes and remaining risks.

### 4-3. 주요 항목 설명

| 항목 | 역할 |
|---|---|
| Project Overview | 프로젝트 목적과 기술 스택 설명 |
| Project Structure | 주요 디렉터리와 파일 역할 안내 |
| Coding Rules | 코딩 스타일 및 구현 방식 지정 |
| Security Rules | 인증정보, 입력값, 보안 관련 지침 |
| Testing | 테스트 실행 및 검증 기준 |
| Change Policy | 파일 수정 범위 및 작업 후 보고 규칙 |

### 4-4. 좋은 지침 작성 방법

**모호한 지침**

> 코드를 깔끔하고 안전하게 작성할 것.

**구체적인 지침**

> 새로운 API 엔드포인트는 `app/routers/`에 추가하고, 입력값은 Pydantic 모델로 검증한다. 기능을 수정한 경우 `python -m pytest`를 실행하고 실패한 테스트를 보고한다.

구체적인 지침은 작업 결과를 검증하기 쉽고 해석의 차이를 줄일 수 있다.

단, 해당 프로젝트의 실제 구조와 테스트 명령어에 맞게 작성해야 한다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: AI 에이전트를 활용한 백엔드 개발

프로젝트에 다음 구조가 있다고 가정한다.

```text
backend/
├── AGENTS.md
├── app/
│   ├── main.py
│   ├── routers/
│   └── services/
└── tests/
```

AI에게 다음 작업을 요청한다.

> 사용자 정보를 조회하는 API를 추가하고 테스트를 작성해 줘.

`AGENTS.md`에 프로젝트 구조와 규칙이 정의되어 있다면 에이전트는 다음과 같은 작업 방식을 참고할 수 있다.

1. 기존 API 구조를 확인한다.
2. `routers/`에 엔드포인트를 구현한다.
3. `services/`에 필요한 비즈니스 로직을 작성한다.
4. `tests/`에 테스트를 추가한다.
5. 지정된 테스트 명령어를 실행한다.
6. 변경 파일 및 테스트 결과를 보고한다.

### 적용 효과 확인 방법

실제로 `AGENTS.md`를 적용한 경우와 적용하지 않은 경우를 비교할 수 있다.

| 평가 항목 | 확인 방법 |
|---|---|
| 구조 준수 | 지정한 폴더에 코드가 작성되었는가? |
| 테스트 수행 | 테스트 실행 결과가 보고되었는가? |
| 보안 규칙 | 비밀정보가 코드에 포함되지 않았는가? |
| 변경 범위 | 불필요한 파일이 수정되지 않았는가? |
| 작업 설명 | 수정 내용과 남은 문제가 정리되었는가? |

이는 실습을 위한 평가 기준이며, 실제 성능 향상 여부는 테스트 결과를 통해 확인해야 한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. 파일 이름이 정확해야 한다

실제 에이전트 지침 파일은 지원되는 환경에서 `AGENTS.md`라는 이름을 사용한다.

`agents-md.md`는 이 기술을 설명하기 위한 개인 학습 문서로, 실제 `AGENTS.md`와 다르다.

### 6-2. 모든 AI 도구에 공통으로 적용되는 것은 아니다

AI 도구마다 지원하는 지침 파일, 읽는 위치, 적용 우선순위가 다를 수 있다.

따라서 사용하는 도구의 공식 문서를 확인해야 한다.

### 6-3. 지침이 너무 많으면 관리가 어려워진다

프로젝트와 관계없는 긴 설명을 넣으면 중요한 규칙을 찾기 어려워질 수 있다.

핵심 규칙을 간결하게 작성하고 상세한 기술 설명은 별도 문서로 분리하는 것이 좋다.

### 6-4. 보안 정책을 완전히 보장하지 않는다

`AGENTS.md`는 AI에게 보안 규칙을 전달하는 역할을 하지만, 접근 권한을 강제로 제한하는 보안 경계는 아니다.

따라서 다음과 같은 별도의 보호 수단이 필요하다.

- 최소 권한으로 도구 실행
- 비밀정보 접근 제한
- 코드 리뷰
- 자동 테스트 및 보안 검사
- 중요한 작업에 대한 승인 절차

### 6-5. 잘못된 지침은 오히려 오류를 유발할 수 있다

실제로 존재하지 않는 테스트 명령어를 지정하거나 오래된 프로젝트 구조를 설명하면 에이전트가 잘못된 작업을 수행할 수 있다.

프로젝트 구조가 변경되면 지침 파일도 함께 수정해야 한다.

---

## 7. 핵심 정리 (Summary)

- `AGENTS.md`는 AI 코딩 에이전트에게 프로젝트별 지침을 전달하는 Markdown 파일이다.
- 프로젝트 구조, 코딩 규칙, 테스트 절차, 보안 지침 등을 작성할 수 있다.
- `README.md`는 프로젝트 설명, `AGENTS.md`는 AI 작업 지침에 중점을 둔다.
- 사용하는 AI 도구에 따라 파일 지원 여부와 적용 방식이 다르다.
- 지침 파일만으로 코드의 정확성이나 안전성이 보장되지는 않는다.
- 자동 테스트, 접근 통제, 개발자 검토와 함께 활용해야 한다.

---

## 8. 참고 자료 (References)

- [OpenAI - Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [OpenAI Codex GitHub Repository](https://github.com/openai/codex)
- [AGENTS.md 공식 웹사이트](https://agents.md/)

---
