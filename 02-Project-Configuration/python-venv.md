# Python 가상환경 및 .venv 정리

> **한 줄 요약:** Python 가상환경은 프로젝트별로 독립적인 Python 실행 환경과 패키지를 관리하는 기능이며, `.venv/`는 해당 가상환경을 저장할 때 널리 사용하는 디렉터리 이름이다.

## 1. 개념 (What)

### 1-1. Python 가상환경이란?

Python 가상환경(Virtual Environment)은 프로젝트마다 별도의 Python 실행 환경과 패키지 설치 공간을 제공하는 기능이다.

하나의 컴퓨터에서 여러 Python 프로젝트를 개발할 때 프로젝트마다 필요한 라이브러리나 버전이 다를 수 있다.

가상환경을 사용하면 프로젝트별 패키지 설치를 구분해 의존성 충돌을 줄일 수 있다.

Python은 표준 라이브러리인 `venv` 모듈을 통해 가상환경 생성을 지원한다.

### 1-2. .venv란?

`.venv/`는 프로젝트 가상환경을 저장하는 데 자주 사용하는 디렉터리 이름이다.

반드시 `.venv`라는 이름을 사용해야 하는 것은 아니며, `venv`, `.envs` 등 다른 이름도 사용할 수 있다.

단, `.env`는 주로 환경설정 값을 저장하는 파일이고 `.venv`는 Python 가상환경 디렉터리라는 점에서 역할이 다르다.

### 1-3. 주요 용어

| 용어 | 의미 |
|---|---|
| Virtual Environment | 독립적인 Python 실행 환경 |
| venv | Python 표준 가상환경 생성 모듈 |
| pip | Python 패키지 설치·관리 도구 |
| Interpreter | Python 코드를 실행하는 프로그램 |
| Dependency | 프로젝트 실행에 필요한 라이브러리 |
| requirements.txt | pip 설치 요구사항을 정의하는 파일 |
| pyproject.toml | 프로젝트 메타데이터와 빌드 및 도구 설정 |
| Activation | 현재 Shell에서 가상환경 실행 파일을 우선 사용하도록 설정하는 과정 |
| site-packages | Python 패키지가 설치되는 디렉터리 |

---

## 2. 사용하는 이유 (Why)

### 2-1. 프로젝트별 패키지 버전 분리

다음과 같이 두 프로젝트가 있다고 가정한다.

```text
Project A
 ├── Python
 ├── FastAPI 특정 버전
 └── Pydantic 특정 버전

Project B
 ├── Python
 ├── FastAPI 다른 버전
 └── Pydantic 다른 버전
```

두 프로젝트의 의존성이 서로 다를 수 있다.

패키지를 하나의 공통 Python 환경에 설치하면 프로젝트 간 의존성 충돌이 발생할 수 있다.

가상환경을 사용하면 각 프로젝트에 필요한 패키지를 분리해 설치할 수 있다.

### 2-2. 시스템 Python 환경 보호

모든 패키지를 전역 Python 환경에 설치하면 다른 프로그램이나 프로젝트에 영향을 줄 수 있다.

가상환경은 프로젝트에 필요한 패키지를 별도로 설치하도록 해 이러한 문제를 줄인다.

### 2-3. 개발 환경 재현성 개선

가상환경을 사용하면서 필요한 라이브러리와 버전을 의존성 파일에 기록하면 다른 개발자가 동일하거나 유사한 환경을 구성하는 데 도움이 된다.

단, 가상환경 자체만으로 완전히 동일한 개발 환경이 보장되지는 않는다.

Python 버전, 운영체제, 시스템 라이브러리, 패키지 잠금 정보 등의 차이도 고려해야 한다.

---

## 3. 동작 원리 (How)

### 3-1. 가상환경의 기본 구조

Windows 기준으로 가상환경을 생성하면 일반적으로 다음과 같은 파일과 폴더가 만들어진다.

```text
project/
├── .venv/
│   ├── Include/
│   ├── Lib/
│   │   └── site-packages/
│   ├── Scripts/
│   │   ├── python.exe
│   │   ├── pip.exe
│   │   └── Activate.ps1
│   └── pyvenv.cfg
├── main.py
└── requirements.txt
```

### 3-2. 주요 구성 요소

**① Scripts/**

Windows에서 가상환경의 Python 실행 파일과 관련 스크립트를 저장한다.

Linux 및 macOS에서는 일반적으로 `bin/` 디렉터리가 사용된다.

**② Lib/site-packages/**

가상환경에 설치한 Python 패키지가 저장되는 주요 위치다.

**③ pyvenv.cfg**

가상환경의 기반 Python 설치 위치와 시스템 패키지 사용 여부 등의 정보를 저장한다.

### 3-3. 가상환경 활성화 흐름

```text
프로젝트 디렉터리
       ↓
.venv 생성
       ↓
가상환경 활성화
       ↓
Shell 환경의 PATH 등 변경
       ↓
가상환경 Python 사용
       ↓
pip로 패키지 설치
       ↓
프로젝트 실행
```

가상환경을 활성화하면 해당 Shell에서 가상환경의 Python과 설치 도구를 우선 사용할 수 있다.

하지만 가상환경 활성화는 필수 조건이 아니다.

가상환경의 Python 실행 파일을 직접 지정해도 사용할 수 있다.

---

## 4. 사용 방법 (Usage)

### 4-1. Python 설치 확인

Windows PowerShell:

```powershell
python --version
```

Python 실행 파일의 경로 확인:

```powershell
Get-Command python
```

### 4-2. 가상환경 생성

프로젝트 디렉터리로 이동한다.

```powershell
mkdir python-study
cd python-study
```

가상환경 생성:

```powershell
python -m venv .venv
```

이 명령어를 실행하면 `.venv/` 폴더가 생성된다.

### 4-3. 가상환경 활성화

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Windows CMD:

```cmd
.venv\Scripts\activate.bat
```

Linux/macOS Bash:

```bash
source .venv/bin/activate
```

활성화 후 터미널 프롬프트에 `(.venv)`가 표시될 수 있다.

### 4-4. 가상환경 Python 직접 사용

PowerShell에서 활성화하지 않고 실행하려면 다음 명령어를 사용할 수 있다.

```powershell
.\.venv\Scripts\python.exe --version
```

패키지 설치:

```powershell
.\.venv\Scripts\python.exe -m pip install requests
```

이 방법은 PowerShell 실행 정책으로 활성화가 제한되었을 때도 활용할 수 있다.

### 4-5. 패키지 설치

가상환경이 활성화된 상태에서:

```bash
python -m pip install fastapi
```

설치한 패키지 확인:

```bash
python -m pip list
```

특정 패키지 정보 확인:

```bash
python -m pip show fastapi
```

### 4-6. requirements.txt 사용

설치된 패키지 정보를 저장하는 예시:

```bash
python -m pip freeze > requirements.txt
```

`pip freeze`는 현재 환경에 설치된 패키지 목록을 출력한다.

직접 사용하지 않는 간접 의존성도 포함될 수 있으므로 파일을 검토하는 것이 좋다.

다른 환경에서는 다음과 같이 설치할 수 있다.

```bash
python -m pip install -r requirements.txt
```

### 4-7. 가상환경 비활성화

```bash
deactivate
```

현재 Shell에서 가상환경 활성화 상태를 해제한다.

가상환경 디렉터리 자체가 삭제되는 것은 아니다.

### 4-8. .gitignore 설정

```gitignore
.venv/
venv/
__pycache__/
*.py[cod]
```

가상환경 자체를 GitHub에 Commit하지 않도록 설정한다.

필요한 패키지 정보는 `requirements.txt`, `pyproject.toml`, 잠금 파일 등을 통해 관리할 수 있다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI 프로젝트

```text
backend/
├── .venv/
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
├── requirements.txt
├── .gitignore
└── README.md
```

### 5-1. 개발 환경 구성

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install fastapi uvicorn pytest httpx
```

### 5-2. API 서버 실행

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

위 명령어는 `app/main.py`에 `app`이라는 FastAPI 객체가 존재한다고 가정한다.

### 5-3. 테스트 실행

```powershell
.\.venv\Scripts\python.exe -m pytest
```

### 5-4. 의존성 기록

```powershell
.\.venv\Scripts\python.exe -m pip freeze > requirements.txt
```

### 5-5. 실습 검증 항목

- `.venv/`가 정상적으로 생성되었는가?
- 가상환경의 Python을 사용하는가?
- 필요한 라이브러리가 설치되었는가?
- API 서버가 실행되는가?
- 테스트가 통과하는가?
- `.venv/`가 Git 추적에서 제외되는가?
- 다른 환경에서 의존성 파일로 패키지를 설치할 수 있는가?

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. ModuleNotFoundError

라이브러리를 설치했는데 모듈을 찾지 못하는 경우가 있다.

**가능한 원인**

- 다른 Python 환경에 설치
- 가상환경 미활성화
- 패키지 미설치
- VS Code 인터프리터 설정 오류

확인 명령어:

```powershell
python -c "import sys; print(sys.executable)"
```

출력된 경로가 의도한 가상환경의 Python인지 확인한다.

### 6-2. PowerShell에서 활성화 오류

PowerShell 실행 정책에 따라 `Activate.ps1` 실행이 제한될 수 있다.

이 경우 가상환경의 Python을 직접 지정하는 방법을 사용할 수 있다.

```powershell
.\.venv\Scripts\python.exe main.py
```

보안 정책을 무조건 완화하기보다 직접 실행하는 방식을 우선 검토하는 것이 좋다.

### 6-3. VS Code가 다른 Python을 사용할 수 있다

VS Code에서 Python 인터프리터를 잘못 선택하면 가상환경에 설치한 패키지를 인식하지 못할 수 있다.

다음 순서로 확인한다.

1. `Ctrl + Shift + P` 실행
2. `Python: Select Interpreter` 선택
3. `.venv\Scripts\python.exe` 선택
4. 실행 및 테스트 환경 확인

### 6-4. .venv는 GitHub에 업로드하지 않는다

가상환경에는 설치된 패키지와 실행 파일, 환경별 경로 정보 등이 포함된다.

따라서 일반적으로 가상환경 디렉터리 자체는 Git으로 관리하지 않는다.

대신 환경 생성 방법과 의존성 정보를 기록한다.

### 6-5. 가상환경은 다른 컴퓨터로 복사하기보다 재생성한다

가상환경에는 원래 Python 설치 경로 등 환경에 종속적인 정보가 포함될 수 있다.

다른 컴퓨터에서는 가상환경을 그대로 복사하기보다 새로 만들고 필요한 패키지를 다시 설치하는 것이 좋다.

### 6-6. venv와 Docker는 다르다

| 구분 | venv | Docker |
|---|---|---|
| 주요 목적 | Python 패키지 환경 분리 | 애플리케이션 실행 환경 컨테이너화 |
| 운영체제 환경 | 호스트 운영체제 공유 | 호스트 커널 기반 격리 |
| Python 전용 여부 | Python 전용 | 다양한 언어 지원 |
| 시스템 의존성 분리 | 제한적 | 이미지 안에 필요한 구성 요소 포함 가능 |
| 대표적인 활용 | 로컬 Python 개발 | 배포 및 실행 환경 구성 |

Docker가 가상머신과 동일한 수준의 운영체제 격리를 제공하는 것은 아니다.

### 6-7. 가상환경만으로 재현성이 보장되지는 않는다

같은 패키지 이름을 설치하더라도 버전이나 운영체제 차이로 실행 결과가 달라질 수 있다.

따라서 다음 요소를 함께 관리하는 것이 좋다.

- Python 버전
- 패키지 버전
- 의존성 잠금 정보
- 운영체제 및 시스템 의존성
- 환경변수 설정

---

## 7. 핵심 정리 (Summary)

- Python 가상환경은 프로젝트별로 독립적인 패키지 설치 공간을 제공한다.
- `venv`는 Python의 표준 가상환경 생성 모듈이다.
- `.venv/`는 가상환경 디렉터리의 관례적인 이름이다.
- `.env`와 `.venv`는 서로 다른 목적을 가진다.
- 가상환경을 활성화하면 해당 환경의 Python을 우선 사용할 수 있다.
- 활성화하지 않고도 가상환경의 Python을 직접 실행할 수 있다.
- 가상환경 자체는 일반적으로 GitHub에 업로드하지 않는다.
- `requirements.txt` 또는 `pyproject.toml` 등을 활용해 의존성을 관리한다.
- 환경이 달라지면 가상환경을 복사하기보다 재생성하는 것이 좋다.
- Python 버전과 의존성 정보까지 관리해야 재현성을 높일 수 있다.

---

## 8. 참고 자료 (References)

- [Python 공식 문서 - venv](https://docs.python.org/3/library/venv.html)
- [Python 공식 문서 - Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)
- [Python Packaging - Installing Packages](https://packaging.python.org/en/latest/tutorials/installing-packages/)
- [pip 공식 문서](https://pip.pypa.io/en/stable/)
- [Python Packaging - pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)

---
