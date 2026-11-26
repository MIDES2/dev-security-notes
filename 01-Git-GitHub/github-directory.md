# .github 디렉터리 및 GitHub 설정 파일 정리

> **한 줄 요약:** `.github/`는 GitHub 저장소에서 자동화, Pull Request, Issue, 코드 소유권, 의존성 관리 등 다양한 GitHub 기능의 설정 파일을 저장하는 디렉터리다.

## 1. 개념 (What)

### 1-1. .github란?

`.github/`는 GitHub가 지원하는 여러 저장소 기능의 설정 파일을 관리하는 데 사용되는 디렉터리다.

주로 GitHub Actions, Pull Request 템플릿, Issue 템플릿, Dependabot 등의 설정을 저장한다.

`.github/`는 `.git/`와 다르다.

- `.git/`: Git 저장소의 이력과 내부 데이터를 관리하는 디렉터리
- `.github/`: GitHub 플랫폼이 사용하는 일부 설정을 관리하는 디렉터리

### 1-2. 대표적인 구조

```text
project/
├── .github/
│   ├── workflows/
│   │   └── ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   └── bug_report.md
│   ├── pull_request_template.md
│   ├── CODEOWNERS
│   └── dependabot.yml
├── README.md
└── app/
```

### 1-3. 주요 파일

| 파일 및 폴더 | 역할 |
|---|---|
| `workflows/` | GitHub Actions 워크플로 관리 |
| `ISSUE_TEMPLATE/` | Issue 작성 양식 |
| `pull_request_template.md` | Pull Request 설명 양식 |
| `CODEOWNERS` | 파일별 코드 소유자 지정 |
| `dependabot.yml` | 의존성 버전 업데이트 설정 |
| `FUNDING.yml` | 후원 관련 정보 설정 |
| `DISCUSSION_TEMPLATE/` | Discussion 작성 양식 |

일부 설정은 `.github/` 이외의 지원 경로에서도 사용할 수 있다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 협업 규칙 표준화

팀원마다 PR이나 Issue를 작성하는 형식이 다르면 필요한 정보를 빠뜨릴 수 있다.

템플릿을 사용하면 변경 사항, 테스트 결과, 오류 재현 방법 등을 일정한 형식으로 작성하도록 안내할 수 있다.

### 2-2. 자동화 설정 관리

GitHub Actions를 사용하면 PR 생성이나 Push 시 자동으로 테스트를 실행하도록 구성할 수 있다.

이 설정은 `.github/workflows/`에 YAML 파일로 작성한다.

### 2-3. 코드 리뷰 담당자 관리

`CODEOWNERS`를 사용하면 특정 경로나 파일에 대해 담당자를 지정할 수 있다.

관련 파일이 변경된 PR이 생성되면 GitHub가 코드 소유자의 리뷰를 요청할 수 있다.

### 2-4. 의존성 관리

Dependabot을 활용하면 의존성 업데이트를 확인하고 업데이트 PR을 생성하도록 구성할 수 있다.

이를 통해 오래된 패키지를 추적하는 데 도움을 받을 수 있다.

---

## 3. 동작 원리 (How)

### 3-1. .github 설정의 일반적인 동작 흐름

```text
개발자가 GitHub에 Push
        ↓
GitHub 저장소의 설정 확인
        ↓
해당 기능에 맞는 파일 읽기
        ↓
GitHub 기능 적용
        ↓
자동화 및 협업 기능 실행
```

실제로는 기능에 따라 동작 시점이 다르다.

예를 들어 다음과 같다.

- PR 생성: PR 템플릿 활용
- Issue 생성: Issue 템플릿 제공
- Push: 설정된 GitHub Actions 실행
- 의존성 업데이트: Dependabot 설정 적용
- PR 변경 파일 확인: CODEOWNERS 기반 리뷰 요청 가능

### 3-2. .github와 .githooks 차이

| 구분 | .github | .githooks |
|---|---|---|
| 주요 대상 | GitHub 플랫폼 | 로컬 Git |
| 주요 기능 | CI, PR, Issue, 의존성 관리 | Commit·Push 전후 스크립트 |
| 실행 위치 | GitHub 및 Runner | 일반적으로 개발자 컴퓨터 |
| 설정 방식 | 기능별 지원 파일 | core.hooksPath 등 |
| 협업 적용 | 저장소 기능으로 제공 | 로컬 설정 별도 필요 |

---

## 4. 사용 방법 (Usage)

### 4-1. GitHub Actions 설정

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
      - name: Checkout
        uses: actions/checkout@v4

      - name: Python Setup
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install pytest
        run: python -m pip install pytest

      - name: Run tests
        run: python -m pytest
```

이 워크플로는 Python 코드의 자동 테스트를 위한 예시다.

실제로 적용할 때는 Action 버전과 프로젝트 의존성을 확인해야 한다.

### 4-2. Pull Request 템플릿

`.github/pull_request_template.md`

    ## 변경 목적
    - 변경이 필요한 이유

    ## 주요 변경 사항
    -
    -

    ## 테스트 결과
    - [ ] 정상 동작 확인
    - [ ] 자동 테스트 통과

    ## 관련 Issue
    - Closes #번호

    ## 참고 사항
    -

PR을 작성할 때 필요한 정보를 일정한 형식으로 작성하도록 안내할 수 있다.

### 4-3. Issue 템플릿

`.github/ISSUE_TEMPLATE/bug_report.md`

    ---
    name: Bug Report
    about: 오류 제보
    title: "[Bug] "
    labels: bug
    ---

    ## 문제 상황
    발생한 문제를 설명한다.

    ## 재현 방법
    1.
    2.
    3.

    ## 기대한 결과
    정상적으로 동작해야 하는 결과를 작성한다.

    ## 실제 결과
    실제 발생한 결과를 작성한다.

    ## 실행 환경
    - OS:
    - Python:
    - 관련 버전:

    ## 오류 로그
    민감정보를 제거한 오류 로그를 첨부한다.

### 4-4. CODEOWNERS

`.github/CODEOWNERS`

```text
/backend/ @example-backend-user
/frontend/ @example-frontend-user
/docs/ @example-docs-user
```

- `/backend/`: 백엔드 코드 담당자
- `/frontend/`: 프론트엔드 코드 담당자
- `/docs/`: 문서 담당자

위 계정명은 가상 예시다. 실제로는 해당 저장소에 대해 코드 소유자로 지정할 수 있는 계정이나 팀을 사용해야 한다.

`CODEOWNERS`가 존재한다고 자동으로 모든 PR의 병합이 차단되는 것은 아니다.

코드 소유자 승인을 필수로 요구하려면 저장소의 관련 브랜치 보호 규칙 등을 설정해야 한다.

### 4-5. Dependabot 설정

`.github/dependabot.yml`

```yaml
version: 2

updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

이 설정은 저장소 루트의 Python 의존성 설정과 GitHub Actions 의존성에 대해 정기적으로 버전 업데이트를 확인하도록 구성한 예시다.

실제 업데이트 대상은 Dependabot이 지원하는 파일과 패키지 관리 방식에 따라 달라진다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: GitHub 팀 프로젝트

팀원들이 백엔드와 프론트엔드를 나누어 개발하는 경우 다음과 같이 구성할 수 있다.

```text
project/
├── .github/
│   ├── workflows/
│   │   └── backend-test.yml
│   ├── ISSUE_TEMPLATE/
│   │   └── bug_report.md
│   ├── pull_request_template.md
│   ├── CODEOWNERS
│   └── dependabot.yml
├── backend/
├── frontend/
└── README.md
```

### 적용 목적

- PR 작성 양식 통일
- 테스트 자동화
- 오류 보고 형식 표준화
- 코드 담당자 구분
- 의존성 업데이트 관리

### 검증 항목

1. PR 생성 시 템플릿이 표시되는가?
2. Issue 생성 시 지정한 템플릿을 선택할 수 있는가?
3. CI 워크플로가 정상 실행되는가?
4. CODEOWNERS에 따라 리뷰 요청이 이루어지는가?
5. Dependabot이 설정 파일을 정상적으로 읽는가?

실제 실행 결과는 실습 후 기록한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. .github 폴더만 생성한다고 자동화가 실행되지는 않는다

해당 기능을 지원하는 경로와 파일 형식에 맞게 설정해야 한다.

예를 들어 Actions 워크플로는 `.github/workflows/` 아래에 YAML 파일로 정의해야 한다.

### 6-2. 워크플로 권한 관리

GitHub Actions에서는 `GITHUB_TOKEN`의 권한을 필요한 수준으로 제한해야 한다.

특히 외부 PR의 코드를 실행하거나 배포 권한을 사용하는 작업은 신중하게 구성해야 한다.

### 6-3. CODEOWNERS 설정 오류

잘못된 경로 패턴이나 존재하지 않는 사용자명을 작성하면 의도한 담당자가 지정되지 않을 수 있다.

또한 저장소 권한과 브랜치 설정도 확인해야 한다.

### 6-4. Dependabot PR은 검토가 필요하다

자동으로 생성된 의존성 업데이트 PR이라도 호환성 문제나 공급망 보안 위험이 존재할 수 있다.

테스트 결과, 변경 내역, 릴리스 노트 등을 확인한 후 병합해야 한다.

### 6-5. 민감정보를 설정 파일에 직접 작성하지 않는다

GitHub Actions 설정 파일에 API 키나 비밀번호를 하드코딩하지 않는다.

필요한 경우 GitHub Actions Secrets 및 적절한 인증 방식을 활용한다.

### 6-6. 학습용 저장소에 모든 설정이 필요한 것은 아니다

개인 Markdown 학습 저장소라면 처음부터 Issue 템플릿, CODEOWNERS, Dependabot 등을 전부 만들 필요는 없다.

실제로 사용하는 기능부터 적용하고 나머지는 학습 문서에 정리해도 충분하다.

---

## 7. 핵심 정리 (Summary)

- `.github/`는 GitHub의 여러 협업 및 자동화 설정을 관리하는 디렉터리다.
- `.git/`와 `.github/`는 역할이 다르다.
- `workflows/`는 GitHub Actions 자동화에 사용된다.
- `pull_request_template.md`는 PR 작성 형식을 제공한다.
- `ISSUE_TEMPLATE/`는 Issue 작성 형식을 제공한다.
- `CODEOWNERS`는 파일별 코드 소유자를 지정하는 데 활용한다.
- `dependabot.yml`은 의존성 버전 업데이트 설정에 사용된다.
- 각 기능은 별도로 설정해야 하며, 폴더만 생성한다고 모든 기능이 활성화되지는 않는다.
- 워크플로 권한과 외부 의존성을 포함한 보안 설정을 검토해야 한다.

---

## 8. 참고 자료 (References)

- [GitHub Docs - GitHub Actions](https://docs.github.com/en/actions)
- [GitHub Docs - About Code Owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [GitHub Docs - Issue and Pull Request Templates](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/configuring-issue-templates-for-your-repository)
- [GitHub Docs - Dependabot Version Updates](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference)
- [GitHub Docs - Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)

---
