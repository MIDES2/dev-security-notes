# .env와 .env.example 정리

> **한 줄 요약:** `.env`는 애플리케이션 실행에 필요한 환경설정 값을 관리할 때 주로 사용하는 파일이고, `.env.example`은 해당 설정에 필요한 환경변수 이름과 예시를 공유하기 위한 템플릿 파일이다.

## 1. 개념 (What)

### 1-1. 환경변수(Environment Variable)란?

환경변수는 운영체제나 프로세스의 실행 환경에서 프로그램에 전달할 수 있는 이름과 값의 쌍이다.

예를 들어 프로그램이 데이터베이스에 연결하거나 외부 API를 호출하려면 다음과 같은 설정값이 필요할 수 있다.

```text
DATABASE_URL
API_KEY
DEBUG
```

이러한 값을 소스코드에 직접 작성하는 대신 환경변수로 전달하면 실행 환경에 따라 설정을 변경하기 쉽다.

### 1-2. .env란?

`.env`는 환경변수로 사용할 설정값을 `KEY=VALUE` 형식으로 작성하는 데 주로 사용되는 파일이다.

```dotenv
APP_ENV=development
DEBUG=true
API_KEY=local-example-key
```

단, `.env` 파일을 생성했다고 운영체제의 환경변수에 자동으로 등록되는 것은 아니다.

프로그램이 이 파일을 읽으려면 `python-dotenv` 같은 라이브러리나 해당 파일 형식을 지원하는 도구가 필요하다.

`.env`는 보편적으로 사용되는 관례적인 파일 이름이지, 모든 프로그래밍 언어에서 동일하게 처리되는 표준 설정 파일은 아니다.

### 1-3. .env.example이란?

`.env.example`은 프로젝트 실행에 필요한 환경변수 목록과 설정 형식을 알려주기 위한 예시 파일이다.

실제 API 키나 비밀번호 대신 빈 값 또는 가상의 값을 작성한다.

```dotenv
APP_ENV=development
DEBUG=false
API_KEY=your-api-key-here
```

프로젝트를 처음 실행하는 개발자는 `.env.example`을 참고해 개인 환경에 맞는 `.env` 파일을 생성할 수 있다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 소스코드와 환경설정 분리

환경설정을 소스코드에 직접 작성하면 환경마다 코드를 수정해야 할 수 있다.

예를 들어 다음과 같은 방식은 피하는 것이 좋다.

```python
API_KEY = "actual-secret-key"
```

설정이 소스코드에 포함되면 실수로 GitHub에 업로드할 위험이 있으며, 인증정보를 변경할 때 코드 수정이 필요할 수도 있다.

환경변수를 사용하면 코드와 설정값을 분리할 수 있다.

### 2-2. 개발 환경과 운영 환경 구분

동일한 애플리케이션이라도 실행 환경에 따라 설정값이 달라질 수 있다.

| 설정 | 개발 환경 | 운영 환경 |
|---|---|---|
| `APP_ENV` | development | production |
| `DEBUG` | true | false |
| `DATABASE_URL` | 개발용 DB | 운영용 DB |
| `LOG_LEVEL` | DEBUG | INFO |

설정을 분리하면 코드 변경 없이 환경별 값을 적용하기 쉬워진다.

다만 운영 환경에서는 `.env` 파일보다 플랫폼의 환경변수 설정이나 Secret Manager 등을 사용하는 것이 적절할 수 있다.

### 2-3. 팀원 간 설정 형식 공유

개발자는 서로 다른 API 키나 데이터베이스 접속 정보를 사용할 수 있다.

따라서 실제 설정값이 저장된 `.env`는 공유하지 않고 `.env.example`을 통해 필요한 환경변수 이름을 공유하는 방식을 사용할 수 있다.

---

## 3. 동작 원리 (How)

Python 프로그램에서 `python-dotenv`를 사용하는 경우 다음과 같은 흐름으로 설정값을 읽을 수 있다.

```text
.env 파일 작성
      ↓
python-dotenv가 파일 읽기
      ↓
환경변수 값 로드
      ↓
Python 프로그램에서 값 조회
      ↓
API 또는 데이터베이스 설정에 활용
```

중요한 점은 다음과 같다.

- `.env`는 설정값을 저장하는 파일이다.
- 환경변수는 프로세스 실행 환경에서 제공되는 값이다.
- `python-dotenv`는 `.env` 내용을 읽어 환경변수 형태로 사용할 수 있게 도와준다.
- `os.getenv()`는 환경변수 값을 조회한다.
- `load_dotenv()`는 기본적으로 기존 환경변수를 덮어쓰지 않는다.

---

## 4. 사용 방법 (Usage)

### 4-1. 프로젝트 구조

```text
project/
├── main.py
├── .env
├── .env.example
├── .gitignore
└── requirements.txt
```

### 4-2. python-dotenv 설치

```bash
python -m pip install python-dotenv
```

### 4-3. .env 파일 작성

```dotenv
APP_ENV=development
DEBUG=true
API_KEY=local-test-key
```

위 `API_KEY`는 설명을 위한 가상의 값이다.

실제 서비스의 인증정보를 문서나 공개 저장소에 작성해서는 안 된다.

### 4-4. Python에서 환경변수 읽기

```python
import os
from dotenv import load_dotenv

load_dotenv()

app_env = os.getenv("APP_ENV", "development")
debug = os.getenv("DEBUG", "false").lower() == "true"
api_key = os.getenv("API_KEY")

if not api_key:
    raise RuntimeError("API_KEY가 설정되지 않았습니다.")

print(f"실행 환경: {app_env}")
print(f"디버그 모드: {debug}")
print(f"API 키 설정 여부: {bool(api_key)}")
```

**코드 설명**

- `load_dotenv()`: `.env` 파일의 값을 환경변수로 로드한다.
- `os.getenv()`: 환경변수의 값을 가져온다.
- 두 번째 인자는 환경변수가 없을 때 사용할 기본값이다.
- 환경변수는 일반적으로 문자열로 조회되므로 Boolean이나 숫자로 사용하려면 변환해야 한다.
- 인증정보 자체를 로그에 출력하지 않는다.

### 4-5. .env.example 작성

```dotenv
APP_ENV=development
DEBUG=false
API_KEY=your-api-key-here
```

팀원은 다음 명령어로 템플릿을 복사할 수 있다.

Linux / macOS / Git Bash:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

복사한 다음 각 환경에 맞는 값을 `.env`에 입력한다.

### 4-6. .gitignore 설정

```gitignore
.env
.env.*
!.env.example
```

이 설정은 `.env`와 `.env.local` 등 유사한 설정 파일을 제외하면서 `.env.example`은 Git으로 공유할 수 있도록 한다.

다른 템플릿 파일도 사용하는 경우 해당 파일을 추가로 허용해야 한다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI 서버

FastAPI 프로젝트에서 외부 API를 호출한다고 가정한다.

**프로젝트 구조**

```text
backend/
├── app/
│   └── main.py
├── .env
├── .env.example
├── .gitignore
└── requirements.txt
```

**.env**

```dotenv
APP_ENV=development
EXTERNAL_API_KEY=local-test-key
```

**.env.example**

```dotenv
APP_ENV=development
EXTERNAL_API_KEY=your-api-key-here
```

**app/main.py**

```python
import os

from dotenv import load_dotenv
from fastapi import FastAPI

load_dotenv()

app = FastAPI()

@app.get("/health")
def health_check():
    return {
        "status": "ok",
        "api_key_configured": bool(os.getenv("EXTERNAL_API_KEY"))
    }
```

이 예제에서는 환경변수가 설정되어 있는지만 확인하고 실제 키는 외부로 반환하지 않는다.

실제 운영 서비스에서는 API 키 유효성 검증, 설정값 검증, 접근 제어 등을 별도로 고려해야 한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. .env는 자동으로 로드되지 않는다

`.env`를 작성했더라도 프로그램에서 값을 읽지 못할 수 있다.

**가능한 원인**

- dotenv 라이브러리를 사용하지 않음
- 파일 경로가 잘못됨
- 환경변수 이름의 오타
- 다른 환경변수 값이 우선 적용됨

**확인 방법**

```python
import os
print(os.getenv("APP_ENV"))
```

값이 `None`이라면 해당 변수가 현재 프로세스 환경에서 조회되지 않는다는 의미다.

### 6-2. .env에 저장했다고 암호화되는 것은 아니다

`.env`는 일반적으로 평문 텍스트 파일이다.

파일에 API 키를 저장하더라도 자동으로 암호화되거나 안전하게 보호되는 것은 아니다.

따라서 다음 사항을 고려해야 한다.

- `.env`를 공개 저장소에 업로드하지 않는다.
- 실제 API 키를 예제 코드에 포함하지 않는다.
- 인증정보를 로그에 출력하지 않는다.
- 운영 환경에서는 Secret Manager 등의 사용을 검토한다.
- 최소 권한 원칙에 따라 인증정보 접근 범위를 제한한다.

### 6-3. 환경변수는 모두 문자열로 조회된다

예를 들어 다음과 같은 설정이 있다고 가정한다.

```dotenv
DEBUG=false
PORT=8000
```

Python에서 읽으면 다음과 같다.

```python
debug = os.getenv("DEBUG")
port = os.getenv("PORT")
```

`debug`는 문자열 `"false"`이며 `port`도 문자열 `"8000"`이다.

특히 `bool("false")`는 `True`가 되기 때문에 Boolean 변환에 주의해야 한다.

### 6-4. .env.example에 실제 비밀정보를 넣으면 안 된다

`.env.example`은 일반적으로 GitHub에 공개하는 파일이다.

따라서 다음과 같은 값은 넣지 않아야 한다.

- 실제 API 키
- 데이터베이스 비밀번호
- 사용자 인증 토큰
- 개인키
- 실제 서비스 인증정보

### 6-5. 운영 환경과 개발 환경을 구분해야 한다

개발 중에는 `.env`를 이용해 간단하게 환경설정을 관리할 수 있다.

반면 운영 환경에서는 서버 설정, 컨테이너 오케스트레이션 도구, 클라우드의 Secret Manager 등을 통해 인증정보를 제공할 수 있다.

환경변수 자체도 모든 유출 위험을 제거하지는 못하므로 접근 통제와 로그 관리가 필요하다.

---

## 7. 핵심 정리 (Summary)

- 환경변수는 프로그램 외부에서 설정값을 전달하는 방법이다.
- `.env`는 환경설정 값을 저장하는 데 널리 사용되는 파일이다.
- `.env.example`은 실제 비밀정보 없이 필요한 설정 항목을 공유하는 템플릿이다.
- `.env`는 자동으로 로드되지 않으며 사용하는 언어나 도구에 따라 별도의 로딩 과정이 필요하다.
- `.env`는 암호화 파일이 아니므로 민감정보 관리에 주의해야 한다.
- `.gitignore`를 사용해 실제 설정 파일이 실수로 커밋되지 않도록 관리한다.
- 운영 환경에서는 별도의 안전한 비밀정보 관리 체계를 고려해야 한다.

---

## 8. 참고 자료 (References)

- [python-dotenv 공식 문서](https://pypi.org/project/python-dotenv/)
- [Python 공식 문서 - os.environ](https://docs.python.org/3/library/os.html#os.environ)
- [The Twelve-Factor App - Config](https://12factor.net/config)
- [GitHub Docs - Secret Scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)

---
