# FastAPI 기본 개념 및 서버 구현 정리

> **한 줄 요약:** FastAPI는 Python의 타입 힌트를 활용해 API 서버를 개발할 수 있는 웹 프레임워크로, 요청 데이터 검증, OpenAPI 문서 생성, 비동기 처리 등을 지원한다.

## 1. 개념 (What)

### 1-1. FastAPI란?

FastAPI는 Python으로 웹 API를 개발하기 위한 프레임워크다.

HTTP 요청을 받아 처리하고 JSON 등의 형태로 응답하는 서버를 구현할 수 있다.

주요 특징은 다음과 같다.

- Python 타입 힌트 기반 개발
- Pydantic을 이용한 데이터 검증
- OpenAPI 기반 API 명세 자동 생성
- Swagger UI를 통한 API 테스트
- 비동기 프로그래밍 지원
- 의존성 주입(Dependency Injection) 지원

FastAPI는 자체적으로 모든 서버 기능을 구현하는 것이 아니라 Starlette, Pydantic 등 여러 라이브러리를 기반으로 동작한다.

### 1-2. 주요 용어

| 용어 | 의미 |
|---|---|
| API | 소프트웨어 간 기능이나 데이터를 주고받기 위한 인터페이스 |
| Endpoint | 클라이언트가 접근하는 API 경로와 HTTP 메서드의 조합 |
| HTTP | 클라이언트와 서버가 요청·응답을 교환하는 프로토콜 |
| REST | 리소스 중심으로 API를 설계하는 아키텍처 스타일 |
| JSON | 데이터를 주고받는 데 널리 사용하는 텍스트 형식 |
| Pydantic | Python 타입 정보를 활용하는 데이터 검증 라이브러리 |
| ASGI | 비동기 Python 웹 애플리케이션을 위한 서버 인터페이스 |
| Uvicorn | ASGI 애플리케이션을 실행하는 서버 |
| OpenAPI | HTTP API의 구조를 기술하는 표준 명세 |
| Swagger UI | OpenAPI 명세를 기반으로 API를 확인·시험하는 인터페이스 |

### 1-3. Flask, Django와의 비교

| 항목 | FastAPI | Flask | Django |
|---|---|---|---|
| 주요 용도 | API 개발 | 범용 웹 개발 | 통합형 웹 애플리케이션 |
| 자동 데이터 검증 | Pydantic 등과 연계 | 별도 구현·확장 필요 | Forms, serializers 등 활용 |
| API 문서 자동 생성 | 기본 지원 | 확장 도구 활용 | 별도 도구 활용 |
| 비동기 지원 | ASGI 기반 | 일부 비동기 뷰 지원 | ASGI 및 비동기 기능 지원 |
| 기본 구조 | 비교적 유연 | 비교적 유연 | 통합 구성 요소 제공 |

각 프레임워크의 특징은 버전과 확장 라이브러리에 따라 달라질 수 있다.

---

## 2. 사용하는 이유 (Why)

### 2-1. API 서버 구현

프론트엔드와 백엔드는 API를 통해 데이터를 주고받을 수 있다.

예를 들어 웹에서 사용자가 정보를 요청하면 백엔드 서버가 데이터를 조회한 뒤 JSON으로 응답할 수 있다.

```text
사용자
  ↓
React 프론트엔드
  ↓ HTTP 요청
FastAPI 백엔드
  ↓
데이터 처리
  ↓
JSON 응답
  ↓
React 화면 출력
```

### 2-2. 요청 데이터 검증

사용자가 잘못된 타입이나 형식의 데이터를 전송하면 서버에서 오류가 발생할 수 있다.

FastAPI는 Pydantic 모델을 이용해 요청 데이터의 형식과 조건을 검증할 수 있다.

예를 들어 나이는 정수, 이메일은 올바른 이메일 형식이어야 한다는 조건을 설정할 수 있다.

### 2-3. API 문서 관리

백엔드 개발 과정에서는 프론트엔드 개발자에게 API 사용법을 전달해야 한다.

FastAPI는 애플리케이션 정보를 기반으로 OpenAPI 명세와 대화형 문서를 생성할 수 있다.

기본 설정에서는 다음 주소에서 확인할 수 있다.

- `/docs`: Swagger UI
- `/redoc`: ReDoc
- `/openapi.json`: OpenAPI 명세

### 2-4. AI 모델과 웹 서비스 연동

Python으로 구현한 AI 모델을 FastAPI 서버와 연결할 수 있다.

예를 들어 AI 모델이 입력된 데이터를 분석한 후 결과를 JSON 형태로 반환하는 API를 구현할 수 있다.

단, 복잡한 AI 추론은 별도의 작업 큐, 모델 서버, GPU 환경 등이 필요할 수 있다.

---

## 3. 동작 원리 (How)

### 3-1. 기본 요청·응답 흐름

```text
클라이언트
     ↓
HTTP 요청 전송
     ↓
ASGI 서버(Uvicorn)
     ↓
FastAPI 애플리케이션
     ↓
요청 경로 및 메서드 확인
     ↓
요청 데이터 검증
     ↓
Python 함수 실행
     ↓
응답 데이터 처리
     ↓
HTTP 응답 반환
     ↓
클라이언트
```

### 3-2. HTTP 메서드

| 메서드 | 주요 용도 |
|---|---|
| GET | 리소스 조회 |
| POST | 리소스 생성 또는 처리 요청 |
| PUT | 리소스 전체 교체 |
| PATCH | 리소스 일부 수정 |
| DELETE | 리소스 삭제 |

HTTP 메서드는 관례와 의미에 맞게 사용해야 한다.

예를 들어 GET 요청은 서버 상태를 변경하지 않는 조회 작업에 사용하는 것이 원칙이다.

### 3-3. HTTP 상태 코드

| 상태 코드 | 의미 |
|---|---|
| 200 OK | 요청 성공 |
| 201 Created | 리소스 생성 성공 |
| 204 No Content | 요청 성공, 응답 본문 없음 |
| 400 Bad Request | 잘못된 요청 |
| 401 Unauthorized | 인증이 필요하거나 인증에 실패 |
| 403 Forbidden | 요청한 작업을 수행할 권한이 없음 |
| 404 Not Found | 요청한 리소스를 찾을 수 없음 |
| 422 Unprocessable Content | 요청 형식은 해석했지만 내용을 처리할 수 없음 |
| 500 Internal Server Error | 서버 내부 오류 |

FastAPI는 요청 데이터 검증에 실패하면 기본적으로 422 응답을 반환한다.

### 3-4. 동기와 비동기 처리

**동기 함수**

```python
def get_data():
    return {"message": "hello"}
```

**비동기 함수**

```python
async def get_data():
    return {"message": "hello"}
```

비동기는 주로 네트워크나 데이터베이스 요청처럼 대기 시간이 발생하는 I/O 작업에서 효율적인 동시성 처리에 활용할 수 있다.

다만 `async`를 사용한다고 모든 코드가 빨라지는 것은 아니다.

CPU 연산이 많은 작업이나 동기적인 차단 함수를 비동기 함수 내부에서 직접 실행하면 오히려 성능에 문제가 생길 수 있다.

---

## 4. 사용 방법 (Usage)

### 4-1. 프로젝트 생성

Windows PowerShell 기준으로 프로젝트 폴더를 생성한다.

```powershell
mkdir fastapi-study
cd fastapi-study
```

### 4-2. 가상환경 생성

```powershell
python -m venv .venv
```

가상환경 활성화:

```powershell
.\.venv\Scripts\Activate.ps1
```

PowerShell 실행 정책 등으로 활성화할 수 없다면 가상환경의 `python.exe`를 직접 사용할 수 있다.

### 4-3. 라이브러리 설치

```powershell
python -m pip install "fastapi[standard]" pytest httpx
```

`fastapi[standard]`는 일반적인 개발에 필요한 추가 구성 요소를 함께 설치하기 위한 설치 옵션이다.

패키지의 세부 의존성은 FastAPI 버전에 따라 달라질 수 있다.

### 4-4. 프로젝트 구조

```text
fastapi-study/
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
│   └── test_main.py
├── .gitignore
└── README.md
```

### 4-5. 기본 API 서버 작성

**app/main.py**

```python
from fastapi import FastAPI

app = FastAPI(
    title="FastAPI Study",
    description="FastAPI 학습용 API 서버",
    version="0.1.0"
)


@app.get("/")
def root():
    return {"message": "Hello FastAPI"}


@app.get("/health")
def health():
    return {"status": "ok"}
```

**코드 설명**

- `FastAPI()`: 애플리케이션 객체 생성
- `@app.get("/")`: GET 요청을 처리할 경로 등록
- `root()`: 해당 요청을 처리하는 함수
- `return`: 응답 데이터 반환

### 4-6. 서버 실행

```powershell
python -m uvicorn app.main:app --reload
```

- `app.main`: `app/main.py` 모듈
- `app`: 모듈 안의 FastAPI 애플리케이션 객체
- `--reload`: 코드 변경 시 개발 서버 자동 재시작

기본적으로 다음 주소에서 확인할 수 있다.

```text
http://127.0.0.1:8000
http://127.0.0.1:8000/docs
```

`--reload`는 개발 환경에서 사용하는 옵션이며, 운영 환경에서는 적절한 서버 설정과 배포 구성이 필요하다.

### 4-7. Path Parameter

경로를 통해 값을 전달할 수 있다.

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):
    return {"user_id": user_id}
```

요청 예시:

```text
GET /users/10
```

응답:

```json
{
  "user_id": 10
}
```

`user_id`를 정수로 선언했기 때문에 정수로 변환할 수 없는 값이 전달되면 검증 오류가 발생한다.

### 4-8. Query Parameter

URL의 쿼리 문자열로 값을 전달할 수 있다.

```python
@app.get("/search")
def search(keyword: str, limit: int = 10):
    return {
        "keyword": keyword,
        "limit": limit
    }
```

요청 예시:

```text
GET /search?keyword=security&limit=5
```

### 4-9. Pydantic을 이용한 요청 검증

```python
from pydantic import BaseModel, Field


class UserCreate(BaseModel):
    name: str = Field(min_length=1)
    age: int = Field(ge=0, le=120)


@app.post("/users", status_code=201)
def create_user(user: UserCreate):
    return {
        "name": user.name,
        "age": user.age
    }
```

요청:

```json
{
  "name": "Kim",
  "age": 24
}
```

`name`은 비어 있으면 안 되고, `age`는 0 이상 120 이하의 정수여야 한다.

### 4-10. 예외 처리

```python
from fastapi import HTTPException


@app.get("/items/{item_id}")
def get_item(item_id: int):
    if item_id != 1:
        raise HTTPException(
            status_code=404,
            detail="Item not found"
        )

    return {
        "item_id": 1,
        "name": "Example"
    }
```

요청한 리소스를 찾지 못하면 HTTP 404를 반환한다.

### 4-11. Response Model

응답 데이터의 형식을 명시할 수 있다.

```python
from pydantic import BaseModel


class UserResponse(BaseModel):
    user_id: int
    name: str


@app.get("/profile", response_model=UserResponse)
def get_profile():
    return {
        "user_id": 1,
        "name": "Kim",
        "internal_note": "Do not expose"
    }
```

`response_model`을 적용하면 반환 데이터가 선언된 응답 모델에 맞게 검증·직렬화되며, 일반적으로 모델에 없는 필드는 응답에서 제외된다.

단, 민감정보 보호는 응답 모델에만 의존하지 말고 별도의 권한 검사와 데이터 접근 통제를 적용해야 한다.

### 4-12. API 테스트

**tests/test_main.py**

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)


def test_root():
    response = client.get("/")

    assert response.status_code == 200
    assert response.json() == {
        "message": "Hello FastAPI"
    }


def test_health():
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json() == {
        "status": "ok"
    }


def test_user_validation():
    response = client.post(
        "/users",
        json={
            "name": "",
            "age": -1
        }
    )

    assert response.status_code == 422
```

위 테스트는 4-9의 `create_user` 엔드포인트까지 `main.py`에 추가했다고 가정한다.

테스트 실행:

```powershell
python -m pytest
```

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: AI 분석 API 서버

AI 모델을 사용하는 프로젝트에서 FastAPI는 프론트엔드와 AI 모델 사이의 API 서버 역할을 할 수 있다.

```text
사용자
   ↓
웹 프론트엔드
   ↓
FastAPI 서버
   ↓
입력값 검증
   ↓
AI 모델 호출
   ↓
모델 결과 검증
   ↓
JSON 응답
   ↓
화면에 분석 결과 표시
```

### 5-1. 역할 분리

| 구성 요소 | 역할 |
|---|---|
| Frontend | 사용자 입력 및 결과 표시 |
| FastAPI | 요청 처리, 검증, 응답 관리 |
| AI Model | 실제 추론 및 분석 |
| Database | 필요한 데이터 저장 |
| Authentication | 사용자 인증과 접근 제어 |

### 5-2. 학습용 분석 API 구현

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()


class AnalysisRequest(BaseModel):
    text: str = Field(min_length=1)


class AnalysisResponse(BaseModel):
    text_length: int
    result: str


@app.post(
    "/analyze",
    response_model=AnalysisResponse
)
def analyze(request: AnalysisRequest):
    return AnalysisResponse(
        text_length=len(request.text),
        result="example"
    )
```

이 코드는 실제 AI 모델이 아닌 학습용 예시이며, 입력 문자열의 길이를 계산해 반환한다.

실제 AI 기능을 연결하려면 모델 호출, 실패 처리, 요청 제한, 타임아웃, 인증 등 추가 설계가 필요하다.

### 5-3. 실습 검증 항목

- API 서버가 정상적으로 실행되는가?
- `/docs`에서 API 명세를 확인할 수 있는가?
- 정상 요청이 처리되는가?
- 잘못된 입력이 거부되는가?
- 응답 JSON 형식이 유지되는가?
- 테스트를 자동으로 실행할 수 있는가?

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. ModuleNotFoundError

**가능한 원인**

- 패키지 미설치
- 잘못된 가상환경 사용
- 프로젝트 실행 경로 문제
- 잘못된 Python 모듈 경로

확인 방법:

```powershell
python -m pip show fastapi
python -m pip show uvicorn
```

그리고 프로젝트 루트에서 서버를 실행했는지 확인한다.

### 6-2. 422 오류

FastAPI에서 요청 데이터가 선언한 모델의 검증 조건을 충족하지 못하면 기본적으로 422 오류가 반환될 수 있다.

예를 들어 정수가 필요한 필드에 문자열이 전달되거나 필수 필드가 누락된 경우다.

오류 응답의 `detail` 항목을 확인하고 요청 형식과 검증 조건을 비교해야 한다.

### 6-3. CORS 오류

프론트엔드와 백엔드의 Origin이 다르면 브라우저의 동일 출처 정책에 따라 요청이 제한될 수 있다.

FastAPI에서는 `CORSMiddleware`를 사용해 허용할 Origin 등을 설정할 수 있다.

개발 과정에서 모든 Origin을 무분별하게 허용하기보다 실제 필요한 Origin을 명시하는 것이 좋다.

### 6-4. async를 사용한다고 무조건 빨라지지 않는다

동기 함수와 비동기 함수는 호출하는 라이브러리와 작업 특성에 따라 적절히 선택해야 한다.

CPU 연산이 많은 작업은 별도 프로세스나 작업 큐 등으로 분리하는 방식을 검토할 수 있다.

### 6-5. API 문서가 보안을 보장하지 않는다

Swagger UI에서 API가 정상 동작하더라도 다음 문제가 존재할 수 있다.

- 인증 누락
- 권한 검증 누락
- 과도한 데이터 반환
- 입력값 검증 부족
- 비밀정보 노출
- 요청 제한 부재

특히 운영 환경에서는 API 문서 공개 범위도 정책에 따라 결정해야 한다.

### 6-6. 서버를 외부에 공개할 때 주의

로컬 테스트용 서버를 그대로 인터넷에 노출하지 않아야 한다.

운영 환경에서는 HTTPS, 인증 및 인가, 로깅, 프록시, 방화벽, 보안 업데이트, 모니터링 등을 고려해야 한다.

---

## 7. 핵심 정리 (Summary)

- FastAPI는 Python으로 API 서버를 개발하기 위한 웹 프레임워크다.
- HTTP 요청을 받아 Python 함수로 처리하고 JSON 등의 응답을 반환한다.
- Pydantic을 이용해 입력값과 응답 데이터의 형식을 검증할 수 있다.
- OpenAPI와 Swagger UI를 통해 API 문서를 생성할 수 있다.
- Path Parameter와 Query Parameter는 값을 전달하는 위치와 목적이 다르다.
- `HTTPException`을 이용해 오류 응답을 처리할 수 있다.
- `TestClient`와 pytest를 통해 API 테스트를 자동화할 수 있다.
- 비동기 처리는 작업 특성에 따라 활용해야 한다.
- FastAPI의 데이터 검증만으로 인증 및 보안 문제를 모두 해결할 수는 없다.

---

## 8. 참고 자료 (References)

- [FastAPI 공식 문서](https://fastapi.tiangolo.com/)
- [FastAPI - First Steps](https://fastapi.tiangolo.com/tutorial/first-steps/)
- [FastAPI - Request Body](https://fastapi.tiangolo.com/tutorial/body/)
- [FastAPI - Response Model](https://fastapi.tiangolo.com/tutorial/response-model/)
- [FastAPI - Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/)
- [FastAPI - Testing](https://fastapi.tiangolo.com/tutorial/testing/)
- [Pydantic 공식 문서](https://docs.pydantic.dev/latest/)

---
