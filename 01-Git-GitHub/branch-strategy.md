# Git 브랜치 전략 및 협업 방식 정리

> **한 줄 요약:** Git 브랜치 전략은 여러 개발자가 독립적으로 기능을 개발하면서 코드 충돌을 줄이고, 변경 사항을 체계적으로 검토·통합하기 위한 브랜치 운영 규칙이다.

## 1. 개념 (What)

### 1-1. 브랜치(Branch)란?

Git에서 브랜치는 특정 커밋을 가리키는 참조다.

개발자가 새로운 기능을 개발하거나 오류를 수정할 때 별도의 브랜치를 만들어 작업할 수 있다.

브랜치를 사용하면 기존 개발 흐름에 직접적인 영향을 주지 않고 독립적으로 변경 사항을 기록할 수 있다.

예를 들어 로그인 기능과 회원가입 기능을 서로 다른 브랜치에서 개발할 수 있다.

```text
main
 ├── feature/login
 └── feature/signup
```

단, 브랜치가 분리되어 있다고 충돌이 완전히 방지되는 것은 아니다. 동일한 코드 영역을 변경했다면 병합 과정에서 충돌할 수 있다.

### 1-2. 브랜치 전략이란?

브랜치 전략은 프로젝트에서 브랜치를 어떤 목적으로 생성하고, 어떤 절차를 거쳐 병합하며, 언제 삭제할지 정하는 개발 규칙이다.

대표적인 전략으로 Git Flow와 GitHub Flow가 있다.

### 1-3. 주요 브랜치 유형

| 브랜치 | 역할 |
|---|---|
| `main` | 기본 개발 기준 또는 배포 가능한 코드 관리 |
| `develop` | 여러 기능을 통합하는 개발 브랜치 |
| `feature/*` | 새로운 기능 개발 |
| `fix/*` | 일반적인 오류 수정 |
| `release/*` | 배포 준비 |
| `hotfix/*` | 운영 중 긴급 수정 |

이러한 이름은 Git 자체에서 강제하지 않는다. 프로젝트의 협업 규칙에 따라 결정하는 관례다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 기능별 작업 분리

여러 개발자가 동일한 브랜치에서 직접 작업하면 다른 사람의 변경 사항과 충돌할 가능성이 커질 수 있다.

기능별로 브랜치를 분리하면 각자의 작업을 독립적으로 진행할 수 있다.

### 2-2. 안정적인 코드 유지

새 기능을 개발하는 동안 기존에 정상적으로 작동하던 코드를 유지할 수 있다.

새로운 기능은 테스트와 코드 리뷰를 거친 후 기준 브랜치에 병합할 수 있다.

### 2-3. 코드 리뷰 및 변경 이력 관리

브랜치별로 Pull Request를 생성하면 다음 내용을 확인하기 쉽다.

- 어떤 기능을 추가했는가?
- 어떤 파일을 수정했는가?
- 테스트를 수행했는가?
- 다른 기능에 영향을 주는가?
- 누가 변경 사항을 검토했는가?

### 2-4. 협업 과정의 일관성 확보

팀원들이 동일한 브랜치 생성, 커밋, 병합 규칙을 따르면 개발 과정이 예측 가능해지고 변경 사항을 추적하기 쉬워진다.

---

## 3. 동작 원리 (How)

### 3-1. 기본 브랜치 생성 및 병합 흐름

```text
main ─── A ─────────────── D
          \               /
feature    B ─────────── C
```

- `A`: 기능 개발을 시작한 기준 커밋
- `B`, `C`: 기능 브랜치에서 작성한 커밋
- `D`: 기능 브랜치의 변경 사항을 병합한 커밋의 예시

위 그림은 병합 커밋을 생성하는 상황을 단순화한 것이다.

실제 병합 결과는 Fast-forward 여부와 Merge, Squash, Rebase 등의 방식에 따라 달라진다.

### 3-2. Git Flow

Git Flow는 여러 종류의 브랜치를 활용해 개발과 배포 과정을 구분하는 전략이다.

```text
main
 │
 ├─────────────────────── 배포
 │
develop
 ├── feature/login
 ├── feature/signup
 └── feature/profile

release/1.0
hotfix/security-fix
```

**주요 특징**

- `main`: 배포 버전 관리
- `develop`: 기능 개발 결과 통합
- `feature/*`: 새로운 기능 개발
- `release/*`: 배포 준비 및 최종 수정
- `hotfix/*`: 운영 중 긴급 오류 수정

**장점**

- 개발, 배포 준비, 운영 버전을 구분할 수 있다.
- 별도의 릴리스 관리가 필요한 프로젝트에 적합할 수 있다.
- 여러 기능을 배포 전에 통합하고 검증할 수 있다.

**단점**

- 관리해야 할 브랜치가 많다.
- 병합 과정이 복잡해질 수 있다.
- 소규모 프로젝트에서는 관리 부담이 커질 수 있다.

### 3-3. GitHub Flow

GitHub Flow는 기본 브랜치에서 기능 브랜치를 생성하고 Pull Request로 검토한 뒤 병합하는 비교적 단순한 협업 방식이다.

```text
main
 ├── feature/login
 ├── fix/api-error
 └── feature/dashboard
```

**기본 흐름**

1. `main`에서 새로운 브랜치를 생성한다.
2. 기능을 개발하고 커밋한다.
3. GitHub에 브랜치를 Push한다.
4. Pull Request를 생성한다.
5. 코드 리뷰 및 자동 테스트를 수행한다.
6. `main`에 병합한다.
7. 완료된 작업 브랜치를 삭제한다.

**장점**

- 브랜치 구조가 단순하다.
- 기능별 변경 사항을 검토하기 쉽다.
- 작은 단위의 변경을 자주 통합하는 방식에 적합하다.

**단점 및 고려사항**

- 기본 브랜치의 안정성을 유지하기 위한 자동 테스트와 리뷰 규칙이 중요하다.
- 별도 릴리스 브랜치가 필요한 환경에서는 추가 규칙이 필요할 수 있다.

### 3-4. Git Flow와 GitHub Flow 비교

| 항목 | Git Flow | GitHub Flow |
|---|---|---|
| 구조 | 상대적으로 복잡 | 상대적으로 단순 |
| 주요 브랜치 | main, develop 등 | main, 기능 브랜치 |
| 릴리스 관리 | 별도 브랜치 사용 가능 | 기본적으로 단순한 통합 흐름 |
| 관리 부담 | 비교적 높음 | 비교적 낮음 |
| 적합한 환경 | 릴리스 단계 구분이 중요한 프로젝트 | 소규모 팀, 지속적 통합 중심 개발 |

어느 전략이 무조건 더 좋은 것은 아니다. 프로젝트 규모, 배포 주기, 팀원의 경험, 자동화 수준에 따라 결정해야 한다.

---

## 4. 사용 방법 (Usage)

### 4-1. 현재 브랜치 확인

```bash
git branch
```

현재 브랜치에는 `*` 표시가 나타난다.

원격 추적 브랜치까지 확인하려면 다음 명령어를 사용한다.

```bash
git branch -a
```

### 4-2. 새 브랜치 생성

`main`을 기준으로 새 기능을 개발한다고 가정한다.

```bash
git switch main
git pull --ff-only
git switch -c feature/login
```

- `git switch main`: main 브랜치로 이동
- `git pull --ff-only`: Fast-forward 방식으로 원격 변경 사항 반영
- `git switch -c`: 새 브랜치를 생성하고 이동

`git pull --ff-only`는 현재 브랜치가 적절한 원격 브랜치를 추적하고 있어야 정상적으로 사용할 수 있다.

### 4-3. 변경 사항 커밋

기능을 개발한 뒤 다음과 같이 기록한다.

```bash
git status
git add app/login.py
git commit -m "feat: add login feature"
```

실제로 존재하는 파일 경로를 지정해야 한다.

### 4-4. 원격 브랜치 업로드

```bash
git push -u origin feature/login
```

GitHub에 작업 브랜치를 업로드한다.

이후 GitHub에서 해당 브랜치를 기준으로 Pull Request를 생성할 수 있다.

### 4-5. 브랜치 병합

로컬에서 Merge를 수행하는 기본 예시:

```bash
git switch main
git merge feature/login
```

현재 브랜치인 `main`에 `feature/login`의 변경 사항을 통합한다.

팀 프로젝트에서는 로컬에서 직접 `main`에 병합하기보다 Pull Request를 통해 리뷰와 테스트를 거치는 방식을 권장한다.

### 4-6. 브랜치 삭제

병합이 끝난 로컬 브랜치를 삭제한다.

```bash
git branch -d feature/login
```

원격 브랜치를 삭제한다.

```bash
git push origin --delete feature/login
```

`-d`는 병합 상태를 검사하는 안전한 삭제 옵션이다.

`-D`는 병합되지 않은 브랜치도 강제로 삭제할 수 있으므로 주의해야 한다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI 팀 프로젝트

팀원 3명이 다음과 같이 역할을 나누어 개발한다고 가정한다.

| 담당 | 개발 업무 | 브랜치 |
|---|---|---|
| A | 로그인 API | `feature/login-api` |
| B | 사용자 조회 API | `feature/user-api` |
| C | AI 모델 연동 | `feature/model-integration` |

예시 프로젝트 구조:

```text
project/
├── backend/
│   ├── app/
│   └── tests/
├── frontend/
└── README.md
```

### 5-1. 팀원이 기능 개발 시작

```bash
git switch main
git pull --ff-only
git switch -c feature/login-api
```

### 5-2. 코드 수정 및 커밋

```bash
git status
git add backend/
git commit -m "feat: implement login API"
```

커밋하기 전 실제 변경 사항을 확인하고 필요한 파일만 추가한다.

### 5-3. 원격 브랜치 업로드

```bash
git push -u origin feature/login-api
```

### 5-4. Pull Request 생성

GitHub에서 다음과 같이 설정한다.

- **Base:** `main`
- **Compare:** `feature/login-api`
- **Title:** `feat: implement login API`

PR 설명에는 변경 목적, 주요 수정 사항, 테스트 결과, 주의사항 등을 기록한다.

### 5-5. 리뷰 및 병합

코드 리뷰와 테스트가 완료되면 팀에서 정한 방식으로 병합한다.

병합 후에는 사용하지 않는 기능 브랜치를 정리한다.

### 실습 평가 기준

- 기능별로 브랜치를 구분했는가?
- 기준 브랜치가 최신 상태였는가?
- 커밋 메시지가 변경 내용을 설명하는가?
- PR을 통해 변경 사항을 검토했는가?
- 병합 후 정상적으로 동작하는지 확인했는가?

이 과정은 팀 개발을 위한 예시이며 실제 수행한 프로젝트에서는 사용한 브랜치 이름과 결과를 별도로 기록해야 한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. Merge와 Rebase의 차이

**Merge**

다른 브랜치의 변경 사항을 현재 브랜치에 통합한다.

```bash
git merge feature/login
```

필요한 경우 병합 커밋이 생성될 수 있으며 기존 커밋의 이력을 유지한다.

**Rebase**

현재 브랜치의 커밋을 다른 기준 커밋 위에 다시 적용한다.

```bash
git switch feature/login
git rebase main
```

Rebase를 하면 다시 적용된 커밋의 식별자가 바뀔 수 있다.

| 구분 | Merge | Rebase |
|---|---|---|
| 목적 | 변경 사항 통합 | 커밋의 기반 변경 |
| 기존 커밋 | 일반적으로 유지 | 재작성될 수 있음 |
| 이력 형태 | 분기 구조 유지 가능 | 선형 이력 생성에 유리 |
| 주의사항 | 병합 충돌 가능 | 공유된 커밋 재작성 주의 |

여러 사람이 공유한 브랜치에서 Rebase를 잘못 사용하면 협업 문제가 발생할 수 있다.

### 6-2. Conflict가 발생하는 이유

서로 다른 브랜치에서 동일한 파일의 같은 부분을 수정한 경우 Git이 어떤 내용을 유지해야 할지 자동으로 결정하지 못할 수 있다.

예를 들어 다음과 같은 충돌 표시가 나타날 수 있다.

```text
<<<<<<< HEAD
print("Hello")
=======
print("Hello World")
>>>>>>> feature/login
```

이 내용은 실제 소스코드가 아니라 충돌 구간을 표시하는 것이다.

### 6-3. Conflict 해결 과정

1. 충돌이 발생한 파일을 확인한다.
2. 양쪽 변경 사항을 비교한다.
3. 유지할 내용을 결정한다.
4. 충돌 표시를 제거한다.
5. 테스트를 실행한다.
6. Git에 해결된 파일을 추가한다.
7. 병합 또는 Rebase를 완료한다.

Merge 충돌 해결 예시:

```bash
git status
git add <resolved-file>
git commit
```

Rebase 중 충돌을 해결했다면 다음과 같이 진행한다.

```bash
git add <resolved-file>
git rebase --continue
```

진행 중인 Merge를 취소할 때:

```bash
git merge --abort
```

진행 중인 Rebase를 취소할 때:

```bash
git rebase --abort
```

각 취소 명령어는 해당 작업이 진행 중인 경우에 사용한다.

### 6-4. main 브랜치 직접 수정 주의

팀 프로젝트에서는 기준 브랜치에 직접 Push하는 것을 제한하는 것이 좋다.

GitHub의 브랜치 보호 규칙을 사용하면 프로젝트 설정과 플랜에 따라 다음과 같은 조건을 적용할 수 있다.

- Pull Request를 통한 병합 요구
- 코드 리뷰 승인 요구
- 자동 테스트 통과 요구
- Force Push 제한
- 브랜치 삭제 제한

### 6-5. 브랜치를 오래 유지하지 않는 것이 좋다

기능 브랜치가 장기간 분리되어 있으면 기준 브랜치와 차이가 커져 병합이 복잡해질 수 있다.

작은 기능 단위로 개발하고 필요한 변경 사항을 자주 통합하는 것이 일반적으로 유리하다.

단, 작업 도중 완성되지 않은 기능을 안전하게 병합하려면 Feature Flag 같은 추가적인 관리 기법이 필요할 수 있다.

---

## 7. 핵심 정리 (Summary)

- 브랜치는 특정 커밋을 가리키는 참조이며 독립적인 개발 흐름을 만드는 데 사용한다.
- 브랜치 전략은 생성, 수정, 검토, 병합, 삭제 등의 협업 규칙이다.
- Git Flow는 개발과 릴리스 단계를 여러 브랜치로 구분한다.
- GitHub Flow는 기본 브랜치와 기능 브랜치를 중심으로 단순하게 운영한다.
- Merge는 변경 사항을 통합하고, Rebase는 커밋의 기반을 변경한다.
- 충돌은 서로 다른 변경 사항을 Git이 자동으로 통합하지 못할 때 발생할 수 있다.
- 팀 프로젝트에서는 Pull Request, 코드 리뷰, 테스트, 브랜치 보호 규칙을 활용하는 것이 좋다.

---

## 8. 참고 자료 (References)

- [Pro Git - Branches in a Nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [Pro Git - Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Pro Git - Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
- [GitHub Docs - GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub Docs - Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

---
