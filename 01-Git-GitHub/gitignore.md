# .gitignore 정리

> **한 줄 요약:** `.gitignore`는 Git이 추적하지 않을 파일과 디렉터리를 지정해 불필요한 파일이 버전 관리에 포함되는 것을 방지하는 설정 파일이다.

## 1. 개념 (What)

### 1-1. .gitignore란?

`.gitignore`는 Git이 추적하지 않을 파일이나 폴더의 패턴을 지정하는 설정 파일이다.

Git은 프로젝트의 변경 사항을 추적하고 기록하는 버전 관리 시스템이다. 하지만 프로젝트에서 생성되는 모든 파일을 Git으로 관리할 필요는 없다.

예를 들어 Python 프로젝트에서는 캐시 파일, 가상환경 폴더, 로그 파일, 개인 환경설정 파일 등이 생성된다. 이러한 파일들은 개발 환경에 따라 달라지거나 외부에 공개할 필요가 없기 때문에 Git의 추적 대상에서 제외하는 것이 일반적이다.

### 1-2. 주요 역할

- **불필요한 파일 제외:** 캐시, 로그, 임시 파일, 빌드 결과물 등을 Git의 추적 대상에서 제외한다.
- **민감정보 보호 보조:** API 키나 비밀번호가 포함된 로컬 설정 파일이 실수로 추가되는 것을 방지하는 데 도움을 준다.
- **저장소 관리:** 불필요한 변경 사항을 줄여 버전 관리 효율을 높인다.
- **협업 환경 개선:** 개발자마다 다른 환경설정 파일이 공유되는 문제를 줄인다.

단, `.gitignore`는 보안 도구 자체가 아니며 이미 커밋된 비밀정보를 보호하거나 삭제하지 않는다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 불필요한 파일의 업로드 방지

Python 프로그램을 실행하면 `__pycache__`라는 캐시 폴더가 생성될 수 있다.

이러한 파일은 Python이 필요에 따라 다시 생성할 수 있으므로 일반적으로 Git에 포함할 필요가 없다.

```text
project/
├── main.py
├── __pycache__/
├── .venv/
├── .env
└── .gitignore
```

위 구조에서 `main.py`는 소스코드이므로 관리하지만, `__pycache__`와 `.venv`는 일반적으로 제외한다.

### 2-2. 민감정보의 실수로 인한 커밋 방지

`.env` 파일에는 API 키, 데이터베이스 비밀번호 등의 정보가 저장될 수 있다.

```dotenv
API_KEY=example-secret-value
DB_PASSWORD=example-password
```

이러한 파일이 공개 GitHub 저장소에 업로드되면 인증정보가 외부에 노출될 수 있다.

따라서 `.gitignore`에 `.env`를 등록해 Git이 새로 추적하지 않도록 설정할 수 있다.

### 2-3. 협업 시 불필요한 충돌 감소

개발자마다 가상환경 경로나 IDE 설정 등이 다를 수 있다.

이러한 개인별 파일을 Git으로 관리하면 실제 소스코드와 관계없는 변경 사항이 발생할 수 있다.

`.gitignore`를 사용하면 이러한 문제를 줄일 수 있다.

---

## 3. 동작 원리 (How)

Git의 기본적인 파일 관리 과정은 다음과 같다.

```text
Working Directory
       ↓ git add
   Staging Area
       ↓ git commit
 Local Repository
       ↓ git push
 Remote Repository
```

- **Working Directory:** 실제 파일을 수정하는 작업 공간
- **Staging Area:** 다음 커밋에 포함할 변경 사항을 준비하는 공간
- **Local Repository:** 커밋된 변경 이력을 저장하는 로컬 저장소
- **Remote Repository:** GitHub처럼 원격에서 관리하는 저장소

`.gitignore`는 주로 **Git이 아직 추적하지 않는 파일을 추적 대상으로 추가할지 판단하는 과정**에서 적용된다.

중요한 점은 이미 추적 중인 파일에는 `.gitignore` 설정이 자동으로 적용되지 않는다는 것이다.

---

## 4. 사용 방법 (Usage)

### 4-1. .gitignore 파일 생성

프로젝트 최상위 디렉터리에 `.gitignore` 파일을 생성한다.

```text
project/
├── .gitignore
├── main.py
└── requirements.txt
```

### 4-2. Python 프로젝트 설정 예시

```gitignore
# 환경변수 파일
.env
.env.*
!.env.example

# Python 캐시
__pycache__/
*.py[cod]

# 가상환경
.venv/
venv/

# 로그 파일
*.log
logs/

# 테스트 및 분석 캐시
.pytest_cache/
.mypy_cache/
.ruff_cache/

# 운영체제 파일
.DS_Store
Thumbs.db
```

### 4-3. 주요 패턴 설명

| 패턴 | 의미 |
|---|---|
| `.env` | 이름이 `.env`인 파일 또는 디렉터리 제외 |
| `*.log` | `.log` 확장자를 가진 파일 제외 |
| `__pycache__/` | 해당 이름의 디렉터리 제외 |
| `temp/` | 해당 이름의 디렉터리 제외 |
| `!example.txt` | 이전 규칙으로 제외된 파일을 다시 포함하도록 지정 |
| `build/**` | `build` 디렉터리 아래의 내용 제외 |
| `/config.local` | 해당 `.gitignore`가 있는 디렉터리의 `config.local`만 제외 |

`!` 패턴은 상위 디렉터리가 제외된 상태에서는 원하는 파일을 다시 포함하지 못할 수 있으므로 주의해야 한다.

### 4-4. 적용 결과 확인

```bash
git status
```

Git에서 새로 추적하지 않는 일반 파일은 표시되지만, `.gitignore` 규칙에 의해 제외된 파일은 기본 출력에서 나타나지 않는다.

특정 파일에 적용되는 규칙을 확인하려면 다음 명령어를 사용한다.

```bash
git check-ignore -v .env
```

`-v` 옵션을 사용하면 어떤 ignore 규칙이 적용되었는지 확인할 수 있다. 다만 이미 추적 중인 파일은 기본 동작에서 제외되므로 필요한 경우 `--no-index` 옵션을 함께 사용한다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: Python/FastAPI 프로젝트

```text
backend/
├── app/
│   └── main.py
├── .env
├── .env.example
├── .gitignore
├── pyproject.toml
└── README.md
```

이 구조에서는 다음과 같이 관리한다.

| 파일 | Git 추적 | 이유 |
|---|---|---|
| `main.py` | O | 실제 소스코드 |
| `.env` | X | 비밀정보 및 로컬 설정 |
| `.env.example` | O | 환경변수 이름과 예시 공유 |
| `.gitignore` | O | 공통 추적 제외 규칙 |
| `pyproject.toml` | O | 프로젝트 및 도구 설정 |
| `README.md` | O | 프로젝트 사용 설명 |

이 구조는 일반적인 적용 예시이며, 실제 프로젝트의 정책에 따라 변경될 수 있다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. 이미 추적 중인 파일은 자동으로 제외되지 않는다

`.env` 파일을 이미 Git에 추가했다면 `.gitignore`에 등록하더라도 계속 추적된다.

이 경우 다음 명령어로 Git의 추적 대상에서 제외할 수 있다.

```bash
git rm --cached .env
git commit -m "Stop tracking .env"
```

`--cached` 옵션을 사용하면 로컬 작업 디렉터리의 파일은 유지하고 Git 인덱스에서만 제외한다.

### 6-2. .gitignore는 기존 커밋 기록을 삭제하지 않는다

`.env`에 실제 API 키가 포함되어 GitHub에 업로드되었다면 추적을 중단하는 것만으로는 충분하지 않다.

필요한 조치는 다음과 같다.

1. 노출된 API 키나 비밀번호를 폐기하고 재발급한다.
2. 관련 서비스의 접근 및 사용 기록을 확인한다.
3. 필요한 경우 Git 기록에서 민감정보를 제거한다.
4. GitHub Secret Scanning 등의 기능을 활용해 추가 노출 여부를 확인한다.

Git 기록에서 삭제하더라도 이미 복제되거나 유출된 비밀정보까지 회수되는 것은 아니다.

### 6-3. 모든 파일을 제외하면 안 된다

프로젝트 실행에 필요한 설정 파일이나 의존성 정의 파일을 무조건 제외하면 다른 개발자가 프로젝트를 재현하기 어려워질 수 있다.

따라서 Git으로 공유할 파일과 개인 환경에만 필요한 파일을 구분해야 한다.

---

## 7. 핵심 정리 (Summary)

- `.gitignore`는 Git이 새롭게 추적하지 않을 파일과 폴더를 지정하는 설정 파일이다.
- 캐시, 로그, 가상환경, 개인 설정 및 민감정보가 포함된 파일을 제외할 때 사용한다.
- 이미 Git에서 추적 중인 파일에는 자동으로 적용되지 않는다.
- 민감정보가 실제로 커밋되었다면 `.gitignore`만으로 보호할 수 없다.
- 프로젝트를 시작할 때 추적 제외 규칙을 먼저 정하는 것이 좋다.

---

## 8. 참고 자료 (References)

- [Git 공식 문서 - gitignore](https://git-scm.com/docs/gitignore)
- [GitHub Docs - Ignoring files](https://docs.github.com/en/get-started/git-basics/ignoring-files)
- [GitHub Docs - Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

---