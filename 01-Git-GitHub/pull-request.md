# Pull Request(PR) 및 코드 리뷰 정리

> **한 줄 요약:** Pull Request는 개발자가 특정 브랜치에서 작업한 변경 사항을 다른 브랜치에 병합하도록 요청하고, 코드 리뷰와 테스트를 통해 변경 내용을 검증하는 GitHub 협업 기능이다.

## 1. 개념 (What)

### 1-1. Pull Request란?

Pull Request(PR)는 개발자가 자신이 작업한 브랜치의 변경 사항을 다른 브랜치에 반영하도록 요청하는 기능이다.

예를 들어 팀 프로젝트에서 로그인 API를 개발했다면 `feature/login-api` 브랜치에서 개발한 코드를 `develop` 브랜치에 병합하도록 요청할 수 있다.

PR은 단순한 병합 요청뿐 아니라 변경 사항을 검토하고 팀원들과 의견을 교환하는 협업 공간이다.

### 1-2. 주요 역할

- **변경 사항 검토:** 어떤 파일과 코드가 변경되었는지 확인한다.
- **코드 리뷰:** 다른 개발자가 코드의 정확성, 구조, 유지보수성 등을 검토한다.
- **자동 테스트:** CI를 통해 코드 변경 후에도 기능이 정상적으로 작동하는지 확인한다.
- **협업 및 의사소통:** 변경 목적과 구현 방법에 대해 의견을 교환한다.
- **변경 이력 관리:** 기능을 추가하거나 수정한 이유와 리뷰 내용을 기록한다.

### 1-3. 주요 용어

| 용어 | 의미 |
|---|---|
| Base Branch | 변경 사항을 병합할 대상 브랜치 |
| Head/Compare Branch | 변경 사항이 작성된 브랜치 |
| Reviewer | PR을 검토하는 사람 |
| Assignee | PR의 작업 담당자로 지정된 사람 |
| Draft PR | 아직 정식 리뷰를 요청할 준비가 되지 않은 PR |
| Approval | 코드 변경 사항에 대한 리뷰 승인 |
| Changes Requested | 수정이 필요하다는 리뷰 결과 |
| Merge | 다른 브랜치의 변경 사항을 통합하는 작업 |
| Merge Conflict | Git이 변경 사항을 자동으로 병합하지 못하는 상황 |
| Status Check | 테스트, 빌드 등 자동화된 검사 결과 |

---

## 2. 사용하는 이유 (Why)

### 2-1. 검증되지 않은 코드의 직접 병합 방지

여러 명이 `main`이나 `develop`에 직접 코드를 Push하면 충분히 검토되지 않은 변경 사항이 반영될 수 있다.

Pull Request를 활용하면 변경 사항을 병합하기 전에 리뷰와 테스트를 진행할 수 있다.

### 2-2. 코드 품질 향상

개발자가 작성한 코드에는 다음과 같은 문제가 존재할 수 있다.

- 예외 처리가 부족한 경우
- 기존 기능에 영향을 주는 경우
- 중복 코드가 존재하는 경우
- 인증 및 권한 검사가 누락된 경우
- 입력값 검증이 부족한 경우

PR 리뷰를 통해 이러한 문제를 발견할 가능성을 높일 수 있다.

다만 리뷰를 통과했다고 모든 문제가 해결되었다는 의미는 아니다.

### 2-3. 팀원 간 코드 이해도 향상

다른 팀원의 코드를 검토하면 프로젝트 전체 구조와 구현 방식을 이해하는 데 도움이 된다.

또한 개발자가 변경한 이유를 설명하기 때문에 추후 유지보수 과정에서 참고할 수 있다.

### 2-4. 자동화된 검증

GitHub Actions 등과 연결하면 PR이 생성되거나 변경될 때 자동으로 테스트를 실행할 수 있다.

예를 들어 FastAPI 프로젝트에서는 다음 검사를 수행할 수 있다.

- Python 테스트 실행
- 코드 스타일 검사
- 타입 검사
- 의존성 취약점 검사

각 검사는 별도로 구성해야 하며, GitHub에서 PR을 생성했다고 자동으로 모든 검사가 실행되는 것은 아니다.

---

## 3. 동작 원리 (How)

### 3-1. PR의 기본 동작 흐름

```text
기준 브랜치 확인
(main 또는 develop)
         ↓
기능 브랜치 생성
(feature/login-api)
         ↓
기능 개발 및 Commit
         ↓
GitHub에 Push
         ↓
Pull Request 생성
         ↓
코드 리뷰 및 자동 테스트
         ↓
수정 요청 발생?
    ├── Yes → 코드 수정 → Push → 재검토
    └── No
         ↓
병합 조건 확인
         ↓
Merge
         ↓
작업 브랜치 정리
```

PR에서 중요한 점은 변경 사항을 바로 병합하지 않고 검토할 기회를 제공한다는 것이다.

### 3-2. Base와 Compare의 차이

예를 들어 다음 브랜치가 있다고 가정한다.

```text
develop
   │
   └── feature/login-api
```

PR을 생성할 때 다음과 같이 설정한다.

- **Base:** `develop`
- **Compare:** `feature/login-api`

이는 `feature/login-api`에서 작성한 변경 사항을 `develop`에 반영하도록 요청한다는 의미다.

Base와 Compare를 반대로 선택하면 의도와 다른 변경 사항이 표시될 수 있으므로 주의해야 한다.

### 3-3. PR의 주요 화면

GitHub의 Pull Request 화면에서는 일반적으로 다음 항목을 확인할 수 있다.

| 항목 | 기능 |
|---|---|
| Conversation | PR 설명, 리뷰 의견 및 논의 |
| Commits | PR에 포함된 커밋 목록 |
| Checks | CI, 테스트 등 자동 검사 결과 |
| Files Changed | 변경된 파일 및 코드 비교 |

프로젝트와 GitHub UI에 따라 일부 항목의 위치나 표시 방법은 달라질 수 있다.

---

## 4. 사용 방법 (Usage)

### 4-1. 기능 브랜치 생성

`develop` 브랜치를 사용하는 프로젝트라고 가정한다.

```bash
git switch develop
git pull --ff-only
git switch -c feature/login-api
```

- `git switch develop`: 개발 기준 브랜치로 이동
- `git pull --ff-only`: 원격 변경 사항 반영
- `git switch -c`: 새 브랜치 생성 및 이동

### 4-2. 기능 개발 및 커밋

코드를 수정한 후 변경 사항을 확인한다.

```bash
git status
git diff
```

필요한 파일을 Staging Area에 추가한다.

```bash
git add backend/app/routers/login.py
git commit -m "feat: add login API"
```

파일 경로는 실제 프로젝트 구조에 맞게 변경해야 한다.

### 4-3. GitHub에 Push

```bash
git push -u origin feature/login-api
```

원격 저장소에 기능 브랜치를 업로드한다.

### 4-4. Pull Request 생성

GitHub 저장소에서 다음 과정을 수행한다.

1. `Pull requests` 탭으로 이동한다.
2. `New pull request`를 클릭한다.
3. Base를 `develop`으로 선택한다.
4. Compare를 `feature/login-api`로 선택한다.
5. 변경 파일과 내용을 확인한다.
6. PR 제목과 설명을 작성한다.
7. `Create pull request`를 클릭한다.

아직 개발 중이라면 Draft Pull Request로 생성할 수 있다.

Draft PR은 정식 리뷰가 준비되지 않았음을 나타내며, Ready for review로 변경하기 전에는 병합할 수 없다.

### 4-5. PR 제목 작성법

변경 내용을 짧고 명확하게 작성한다.

| 예시 | 의미 |
|---|---|
| `feat: add login API` | 로그인 API 추가 |
| `fix: resolve token validation error` | 토큰 검증 오류 수정 |
| `refactor: simplify database logic` | DB 처리 로직 개선 |
| `docs: update API documentation` | API 문서 수정 |
| `test: add authentication tests` | 인증 테스트 추가 |

Git이 이러한 제목 형식을 강제하지는 않는다. 팀에서 사용하는 컨벤션에 맞춰 작성하면 된다.

### 4-6. PR 설명 템플릿

아래 내용을 `.github/pull_request_template.md`에 작성하면 GitHub에서 PR 설명 양식으로 활용할 수 있다.

    ## 변경 목적
    - 이 변경이 필요한 이유

    ## 주요 변경 사항
    -
    -

    ## 테스트
    - [ ] 기존 테스트 통과
    - [ ] 신규 기능 테스트
    - [ ] 오류 및 예외 상황 확인

    ## 관련 Issue
    - Closes #이슈번호

    ## 참고 사항
    - 리뷰 시 확인이 필요한 부분
    - 알려진 제한사항

`Closes #이슈번호`는 실제 존재하고 연결하려는 이슈 번호로 변경해야 한다.

### 4-7. 코드 리뷰 진행

리뷰어는 변경된 코드를 확인한 뒤 다음 중 하나의 리뷰 결과를 제출할 수 있다.

- **Comment:** 의견을 남긴다.
- **Approve:** 변경 사항을 승인한다.
- **Request changes:** 수정을 요청한다.

리뷰어는 특정 코드 줄에 직접 의견을 남길 수도 있다.

수정 요청을 받으면 기능 브랜치에서 코드를 수정한 뒤 다시 Push한다. 일반적으로 동일한 PR에 변경 사항이 반영된다.

### 4-8. PR 병합 방식

GitHub에서는 저장소 설정에 따라 여러 병합 방식을 사용할 수 있다.

**① Create a Merge Commit**

기능 브랜치의 커밋 이력을 유지하면서 병합 커밋을 생성하는 방식이다.

**② Squash and Merge**

PR의 변경 커밋들을 하나의 커밋으로 합쳐 대상 브랜치에 반영한다.

**③ Rebase and Merge**

커밋을 대상 브랜치의 최신 기반 위에 다시 적용해 선형 이력으로 병합한다.

| 방식 | 장점 | 고려사항 |
|---|---|---|
| Merge Commit | 브랜치의 개발 이력 보존 | 이력이 복잡해질 수 있음 |
| Squash Merge | 기준 브랜치 이력이 간결함 | 세부 커밋 구분이 줄어듦 |
| Rebase Merge | 선형 이력 유지 | 커밋 식별자가 달라질 수 있음 |

소규모 프로젝트에서 하나의 PR을 하나의 논리적 변경으로 관리한다면 Squash Merge를 선택할 수 있다. 다만 어떤 방식이 적합한지는 팀의 정책에 따라 결정해야 한다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: AI 보안 프로젝트

다음과 같이 역할을 나누어 개발하는 프로젝트를 가정한다.

| 담당 | 작업 내용 | 브랜치 |
|---|---|---|
| 백엔드 | 인증 API 구현 | `feature/auth-api` |
| AI | 이상 탐지 모델 연동 | `feature/model-integration` |
| 보안 | 요청 검증 기능 추가 | `feature/request-validation` |

백엔드 담당자가 인증 API를 개발했다면 다음과 같은 순서로 작업한다.

```text
feature/auth-api
      ↓
인증 API 코드 작성
      ↓
관련 테스트 작성
      ↓
로컬 테스트 실행
      ↓
Commit 및 Push
      ↓
develop 대상 PR 생성
      ↓
리뷰 및 CI 검사
      ↓
필요한 수정 반영
      ↓
develop에 Merge
```

### PR에서 확인할 내용

**기능 검증**

- 정상적인 입력에서 API가 동작하는가?
- 잘못된 입력을 적절히 거부하는가?
- 기존 기능에 영향을 주지 않는가?

**보안 검증**

- 인증 및 권한 검사가 적절한가?
- 입력값 검증이 존재하는가?
- 비밀정보가 코드에 포함되지 않았는가?
- 오류 응답으로 민감정보가 노출되지 않는가?

**유지보수성**

- 기존 프로젝트 구조를 준수했는가?
- 코드가 불필요하게 중복되지 않았는가?
- 함수와 변수의 역할이 명확한가?

위 과정은 학습을 위한 적용 예시다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. PR을 생성했다고 코드가 병합되는 것은 아니다

PR은 병합 요청이다.

리뷰가 완료되고 필요한 조건을 충족한 뒤 실제 병합 작업을 수행해야 대상 브랜치에 반영된다.

### 6-2. Merge Conflict 발생

다른 브랜치에서 동일한 코드 영역을 변경하면 병합 충돌이 발생할 수 있다.

이 경우 변경 사항을 비교하고 충돌을 해결해야 한다.

```bash
git fetch origin
git switch feature/login-api
git merge origin/develop
```

충돌 파일을 수정한 후:

```bash
git add <resolved-file>
git commit
git push
```

충돌 해결 후에는 관련 테스트를 다시 실행해야 한다.

### 6-3. CI 테스트가 실패하는 경우

GitHub Actions 등의 자동 검사에서 오류가 발생했다면 다음 사항을 확인한다.

1. 어떤 Job과 Step에서 실패했는가?
2. 오류 메시지는 무엇인가?
3. 로컬 환경에서도 재현되는가?
4. 테스트 코드와 실행 환경이 올바른가?
5. 수정 후 다시 테스트했는가?

CI가 실패했다고 무조건 애플리케이션 코드 자체에 오류가 있다는 의미는 아니다. 테스트 환경이나 설정 문제일 수도 있다.

### 6-4. 리뷰 승인과 병합 가능 여부는 다르다

리뷰어가 승인했더라도 브랜치 보호 규칙에 따라 추가적인 검사가 필요할 수 있다.

예를 들어 다음 조건을 설정할 수 있다.

- 일정 수 이상의 승인
- 필수 테스트 통과
- 최신 기준 브랜치 반영
- 미해결 대화 처리

실제 적용 가능한 규칙은 저장소 설정과 권한 등에 따라 달라진다.

### 6-5. 너무 큰 PR은 리뷰하기 어렵다

한 PR에 여러 기능을 동시에 추가하면 변경 목적을 이해하고 검증하기 어려워질 수 있다.

가능하면 하나의 PR이 하나의 명확한 기능이나 수정 목적을 갖도록 작성하는 것이 좋다.

### 6-6. 보안과 관련된 PR에서는 추가 검토가 필요하다

특히 다음 항목을 주의 깊게 확인해야 한다.

- 인증 및 인가 로직
- SQL Injection 등 입력 검증 문제
- API 키와 토큰 노출
- 의존성 추가 및 변경
- 중요 로그에 민감정보가 포함되는 문제

코드 리뷰는 보안 검증의 일부일 뿐이며, 필요한 경우 정적 분석과 동적 테스트를 병행해야 한다.

---

## 7. 핵심 정리 (Summary)

- Pull Request는 다른 브랜치에 변경 사항을 병합하도록 요청하는 GitHub 기능이다.
- PR을 통해 코드 리뷰, 변경 이력 확인, 자동 테스트 등을 수행할 수 있다.
- Base는 병합 대상, Compare는 변경 사항이 작성된 브랜치다.
- PR 생성과 실제 병합은 서로 다른 작업이다.
- GitHub에서는 Merge Commit, Squash Merge, Rebase Merge 등의 방식을 사용할 수 있다.
- 리뷰 승인과 테스트 통과가 모두 필요한지 여부는 저장소 규칙에 따라 다르다.
- 작은 작업 단위로 PR을 작성하고 변경 목적 및 테스트 결과를 명확히 기록하는 것이 좋다.
- 보안 관련 변경은 인증, 입력 검증, 비밀정보 노출 여부 등을 추가로 확인해야 한다.

---

## 8. 참고 자료 (References)

- [GitHub Docs - About Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [GitHub Docs - Reviewing Proposed Changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests)
- [GitHub Docs - Merging a Pull Request](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request)
- [GitHub Docs - About Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub Docs - GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)

---
