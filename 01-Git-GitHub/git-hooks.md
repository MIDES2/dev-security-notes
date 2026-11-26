# Git Hooks 및 .githooks 정리

> **한 줄 요약:** Git Hooks는 Commit, Push 등 특정 Git 작업 전후에 스크립트를 자동 실행하는 기능이며, `.githooks/`는 이러한 스크립트를 팀 프로젝트에서 공유하기 위해 사용할 수 있는 사용자 지정 디렉터리다.

## 1. 개념 (What)

### 1-1. Git Hooks란?

Git Hooks는 Git에서 특정 이벤트가 발생할 때 스크립트를 실행하는 기능이다.

예를 들어 개발자가 코드를 Commit하려고 할 때, 자동으로 코드 스타일을 검사하거나 테스트를 실행하도록 설정할 수 있다.

Git은 기본적으로 `.git/hooks/` 디렉터리에서 Hook 스크립트를 찾는다.

```text
project/
├── .git/
│   └── hooks/
│       ├── pre-commit.sample
│       ├── pre-push.sample
│       └── commit-msg.sample
├── main.py
└── README.md
```

`.sample` 파일은 예시 스크립트이며, 파일 이름을 실제 Hook 이름으로 지정하고 실행 가능한 상태로 설정해야 사용된다.

### 1-2. .githooks란?

`.githooks/`는 Git의 기본 디렉터리 이름이 아니다.

팀원들과 Hook 스크립트를 공유하기 위해 프로젝트 내부에 별도로 만들 수 있는 폴더다.

```text
project/
├── .git/
├── .githooks/
│   ├── pre-commit
│   └── pre-push
├── app/
└── README.md
```

Git의 `core.hooksPath` 설정을 사용하면 기본 위치 대신 `.githooks/`에서 Hook을 실행하도록 지정할 수 있다.

### 1-3. 주요 Hook 종류

| Hook | 실행 시점 | 사용 예시 |
|---|---|---|
| `pre-commit` | Commit 생성 전 | 코드 스타일 검사 |
| `prepare-commit-msg` | Commit 메시지 편집 전 | 메시지 초안 준비 |
| `commit-msg` | 메시지 작성 후 Commit 완료 전 | 메시지 형식 검증 |
| `post-commit` | Commit 완료 후 | 후속 알림 |
| `pre-push` | Push 전 | 테스트 실행 |
| `pre-rebase` | Rebase 전 | Rebase 작업 검사 |
| `post-checkout` | Checkout 이후 | 환경 설정 갱신 |

각 Hook의 정확한 실행 조건과 인자는 Git 공식 문서에서 확인해야 한다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 반복적인 검사 자동화

개발자는 코드를 수정한 후 다음 사항을 확인해야 할 수 있다.

- 문법 오류
- 코드 스타일
- 테스트 통과 여부
- Commit 메시지 규칙
- 비밀정보 포함 여부

이러한 검사를 매번 수동으로 실행하면 일부 과정을 누락할 수 있다.

Git Hooks를 활용하면 특정 Git 작업을 수행할 때 검사를 자동으로 실행할 수 있다.

### 2-2. 잘못된 코드의 Commit 방지

예를 들어 문법 오류가 있는 코드를 Commit하려고 하면 `pre-commit` Hook이 오류를 발견하고 Commit을 중단하도록 구성할 수 있다.

### 2-3. 팀 개발 규칙 유지

팀원들이 동일한 Hook 스크립트를 사용하면 코드 검사 절차를 통일할 수 있다.

다만 Hook 설정은 개발자 환경에 따라 적용 여부가 달라질 수 있으므로 CI와 함께 사용하는 것이 좋다.

---

## 3. 동작 원리 (How)

### 3-1. pre-commit 실행 흐름

```text
개발자가 코드 수정
        ↓
git add
        ↓
git commit 실행
        ↓
pre-commit Hook 실행
        ↓
코드 검사
        ↓
검사 성공?
   ├── No → Commit 중단
   └── Yes
        ↓
Commit 생성
```

`pre-commit`은 Commit 과정 중 실행되며, 스크립트가 0이 아닌 종료 코드를 반환하면 일반적으로 Commit을 중단한다.

### 3-2. pre-push 실행 흐름

```text
git push 실행
       ↓
pre-push Hook 실행
       ↓
테스트 수행
       ↓
테스트 성공?
   ├── No → Push 중단
   └── Yes
       ↓
원격 저장소로 Push
```

### 3-3. Git Hooks와 GitHub Actions 차이

| 항목 | Git Hooks | GitHub Actions |
|---|---|---|
| 실행 위치 | 주로 개발자 로컬 환경 | GitHub Runner |
| 주요 목적 | Git 작업 전후의 자동화 | CI/CD와 워크플로 자동화 |
| 실행 조건 | Commit, Push 등 Git 이벤트 | Push, PR, 일정 등 |
| 팀원 적용 | 개별 환경 설정 필요 | 저장소 워크플로 설정 |
| 주요 한계 | 로컬에서 우회·비활성화 가능 | 실행 환경 및 권한 설정 필요 |

Git Hooks는 개발자가 작업하는 단계에서 빠르게 검증하고, GitHub Actions는 저장소 차원에서 검증하는 데 활용할 수 있다.

---

## 4. 사용 방법 (Usage)

### 4-1. Hook 디렉터리 생성

프로젝트 루트에서 다음 명령어를 실행한다.

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force .githooks
```

### 4-2. Hook 경로 지정

```bash
git config --local core.hooksPath .githooks
```

이 명령어는 현재 저장소에서 Git Hook을 `.githooks` 디렉터리에서 찾도록 설정한다.

설정 확인:

```bash
git config --get core.hooksPath
```

이 설정은 일반적으로 로컬 `.git/config`에 저장되며, `.githooks/` 폴더를 Commit하더라도 팀원의 Git 설정까지 자동으로 적용되지는 않는다.

### 4-3. pre-commit Hook 작성

`.githooks/pre-commit`

```sh
#!/bin/sh

echo "Running Python syntax check..."

python -m compileall -q app

if [ $? -ne 0 ]; then
    echo "Syntax check failed."
    exit 1
fi

echo "Syntax check passed."
exit 0
```

**코드 설명**

- `#!/bin/sh`: Shell 스크립트 실행 환경 지정
- `python -m compileall`: Python 소스코드의 구문 컴파일 검사
- `$?`: 직전에 실행한 명령의 종료 코드
- `exit 1`: 실패 상태 반환
- `exit 0`: 정상 완료

이 예시는 `app/` 폴더가 존재하는 Python 프로젝트를 가정한다.

구문 컴파일 검사는 프로그램의 논리적 정확성이나 보안성을 검증하지는 못한다.

### 4-4. pre-push Hook 작성

`.githooks/pre-push`

```sh
#!/bin/sh

echo "Running tests before push..."

python -m pytest
result=$?

if [ "$result" -ne 0 ]; then
    echo "Tests failed. Push cancelled."
    exit 1
fi

echo "Tests passed."
exit 0
```

Push 이전에 pytest를 실행해 실패한 경우 Push를 중단한다.

Windows에서는 Git for Windows의 Shell 실행 환경이 필요하고, POSIX 계열에서는 Hook 파일에 실행 권한을 설정해야 한다.

```bash
chmod +x .githooks/pre-commit
chmod +x .githooks/pre-push
```

### 4-5. Hook 테스트

파일을 수정하고 Staging Area에 추가한다.

```bash
git add .
git commit -m "test: verify git hook"
```

Commit 시 `pre-commit`이 실행되는지 확인한다.

이후 테스트 코드가 준비된 저장소에서 Push를 시도하면 `pre-push` 동작도 확인할 수 있다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI 팀 프로젝트

```text
backend/
├── .githooks/
│   ├── pre-commit
│   └── pre-push
├── app/
├── tests/
└── pyproject.toml
```

### 적용 목적

- Commit 전 Python 구문 검사
- Push 전 pytest 실행
- 팀원의 검사 절차 통일
- 잘못된 코드가 원격 저장소에 반영될 가능성 감소

### 검증 항목

1. 정상적인 코드에서는 Commit이 성공하는가?
2. 구문 오류가 존재하면 Commit이 중단되는가?
3. 테스트 실패 시 Push가 중단되는가?
4. Hook을 설정하지 않은 환경에서도 CI 검사가 수행되는가?

실제 테스트 결과와 실행 로그는 실습 이후 별도로 기록한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. .githooks를 만들어도 자동 실행되지 않는다

`.githooks/`는 사용자 지정 디렉터리이므로 `core.hooksPath` 설정이 필요하다.

### 6-2. 팀원이 Clone하면 자동으로 적용되는 것은 아니다

Git 저장소를 Clone해도 로컬 Hook 설정이 자동으로 전달되지 않는다.

따라서 `README.md`에 설정 방법을 안내하거나 별도 초기화 스크립트를 제공해야 한다.

### 6-3. Git Hooks만으로 보안 정책을 강제할 수 없다

로컬 Hook은 사용자가 비활성화하거나 우회할 수 있다.

따라서 중요한 보안 검사는 CI와 브랜치 보호 규칙 등을 사용해 별도로 수행해야 한다.

### 6-4. pre-push 테스트가 너무 오래 걸릴 수 있다

모든 테스트를 Push마다 실행하면 작업 속도가 느려질 수 있다.

빠른 테스트는 로컬 Hook에 배치하고 전체 통합 테스트는 CI에서 수행하는 방식도 고려할 수 있다.

### 6-5. 외부에서 가져온 Hook 스크립트는 검토해야 한다

Hook은 실행 가능한 스크립트이기 때문에 악의적인 명령어가 포함되면 파일, 인증정보, 시스템에 영향을 줄 수 있다.

신뢰할 수 없는 스크립트를 확인 없이 실행하지 않아야 한다.

### 6-6. Python 실행 환경이 다른 경우

프로젝트에 `pytest`가 설치되지 않았거나 다른 Python 환경을 사용하면 Hook이 실패할 수 있다.

이때는 가상환경의 Python 경로와 의존성 설치 상태를 확인해야 한다.

---

## 7. 핵심 정리 (Summary)

- Git Hooks는 특정 Git 이벤트 전후에 스크립트를 실행하는 기능이다.
- 기본 Hook 위치는 일반적으로 `.git/hooks/`이다.
- `.githooks/`는 팀과 Hook을 공유하기 위해 사용할 수 있는 사용자 지정 폴더다.
- `core.hooksPath`로 Hook 위치를 변경할 수 있다.
- `pre-commit`은 Commit 전 검사, `pre-push`는 Push 전 검사에 활용할 수 있다.
- Git Hooks는 자동화 도구이지만 로컬에서 우회할 수 있으므로 보안 통제를 완전히 강제하지는 못한다.
- 중요한 검증은 GitHub Actions 등 CI에서도 수행하는 것이 좋다.
- 외부에서 가져온 Hook 스크립트는 실행 전에 검토해야 한다.

---

## 8. 참고 자료 (References)

- [Git 공식 문서 - Git Hooks](https://git-scm.com/docs/githooks)
- [Git 공식 문서 - git-config](https://git-scm.com/docs/git-config)
- [Pro Git - Customizing Git Hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)
- [GitHub Actions 공식 문서](https://docs.github.com/en/actions)

---
