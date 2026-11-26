# Dockerfile 및 Docker 이미지 빌드 정리

> **한 줄 요약:** `Dockerfile`은 애플리케이션 실행에 필요한 운영체제 기반 환경, 라이브러리, 소스코드, 실행 명령어 등을 정의하여 Docker 이미지를 생성하는 설정 파일이다.

## 1. 개념 (What)

### 1-1. Dockerfile이란?

`Dockerfile`은 Docker 이미지를 만들기 위한 명령어를 순서대로 작성한 텍스트 파일이다.

일반적으로 확장자를 사용하지 않고 `Dockerfile`이라는 이름으로 작성한다.

Docker는 Dockerfile의 명령어를 읽고 이미지 빌드 작업을 수행한다.

예를 들어 Python 애플리케이션을 실행하기 위해 필요한 Python 실행 환경, 라이브러리, 소스코드, 실행 명령어를 하나의 파일로 정의할 수 있다.

### 1-2. Docker 이미지와 컨테이너

**Docker Image**

컨테이너 실행에 필요한 애플리케이션 코드, 라이브러리, 실행 환경 등을 포함하는 이미지다.

**Docker Container**

Docker 이미지를 기반으로 생성되어 실행되는 격리된 프로세스 환경이다.

**Dockerfile**

Docker 이미지를 어떻게 생성할지 정의하는 파일이다.

```text
Dockerfile
    ↓ docker build
Docker Image
    ↓ docker run
Docker Container
    ↓
Application 실행
```

Dockerfile 자체가 컨테이너는 아니며, Dockerfile을 통해 이미지를 빌드한 다음 해당 이미지에서 컨테이너를 실행한다.

### 1-3. 주요 Dockerfile 명령어

| 명령어 | 역할 |
|---|---|
| `FROM` | 기반 이미지 지정 |
| `WORKDIR` | 작업 디렉터리 지정 |
| `COPY` | 빌드 컨텍스트의 파일 복사 |
| `RUN` | 이미지 빌드 중 명령어 실행 |
| `CMD` | 컨테이너의 기본 실행 명령 지정 |
| `ENTRYPOINT` | 컨테이너의 기본 실행 프로그램 지정 |
| `EXPOSE` | 애플리케이션이 사용하는 포트 문서화 |
| `ENV` | 환경변수 설정 |
| `ARG` | 빌드 시 사용할 변수 선언 |
| `USER` | 이후 명령 및 실행 프로세스의 사용자 지정 |
| `ADD` | 파일·디렉터리 추가 등의 확장된 복사 기능 |

---

## 2. 사용하는 이유 (Why)

### 2-1. 개발 환경 차이 감소

개발자마다 운영체제, Python 버전, 라이브러리 버전이 다르면 동일한 코드도 다르게 실행될 수 있다.

Dockerfile을 사용하면 애플리케이션 실행에 필요한 환경을 이미지에 정의할 수 있다.

```text
개발자 A → Docker Image
개발자 B → Docker Image
운영 서버 → Docker Image
```

동일한 이미지로 실행 환경의 차이를 줄일 수 있지만, 호스트 커널, CPU 아키텍처, 외부 설정 등 모든 환경 차이를 제거하는 것은 아니다.

### 2-2. 배포 과정 단순화

Dockerfile을 사용하면 배포할 서버에서 개발 환경을 매번 수동으로 구성하는 대신 이미지를 빌드하거나 레지스트리에서 가져와 실행할 수 있다.

### 2-3. 실행 환경의 재현성 개선

사용할 기반 이미지와 의존성을 명시하면 여러 환경에서 일관된 애플리케이션 실행을 지원할 수 있다.

다만 이미지 태그와 라이브러리 버전이 변경될 수 있으므로 완전한 재현성이 필요한 경우 이미지 Digest 및 의존성 잠금 등을 고려해야 한다.

---

## 3. 동작 원리 (How)

### 3-1. Docker 이미지 빌드 과정

```text
프로젝트 소스코드
       ↓
Dockerfile 확인
       ↓
빌드 컨텍스트 준비
       ↓
.dockerignore 규칙 적용
       ↓
기반 이미지 확인
       ↓
Dockerfile 명령어 실행
       ↓
이미지 빌드
       ↓
이미지 저장 또는 배포
       ↓
컨테이너 실행
```

### 3-2. 이미지 레이어(Layer)

Docker 이미지는 여러 레이어를 활용하는 구조로 관리된다.

Dockerfile의 일부 명령어는 파일 시스템 변경 사항을 이미지 레이어에 기록한다.

```text
Base Image
    ↓
Dependencies
    ↓
Application Source
    ↓
Final Image
```

이미지 레이어와 빌드 캐시를 활용하면 변경되지 않은 부분을 재사용해 빌드 시간을 줄일 수 있다.

단, 모든 Dockerfile 명령어가 새로운 파일 시스템 레이어를 만드는 것은 아니다.

### 3-3. Docker Build Cache

Docker는 빌드 과정에서 기존 결과를 재사용할 수 있다.

예를 들어 다음과 같이 작성한다.

```dockerfile
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app/ ./app/
```

애플리케이션 코드만 변경되고 `requirements.txt`는 그대로라면, 조건이 맞을 때 라이브러리 설치 단계의 캐시를 재사용할 수 있다.

이처럼 변경 빈도가 낮은 파일을 먼저 복사하는 방식이 빌드 최적화에 도움이 된다.

---

## 4. 사용 방법 (Usage)

### 4-1. 프로젝트 구조

FastAPI 프로젝트를 예시로 사용한다.

```text
fastapi-docker/
├── Dockerfile
├── .dockerignore
├── requirements.txt
├── app/
│   ├── __init__.py
│   └── main.py
└── README.md
```

### 4-2. FastAPI 예제

**app/main.py**

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def root():
    return {"message": "Hello Docker"}


@app.get("/health")
def health():
    return {"status": "ok"}
```

**requirements.txt**

```text
fastapi>=0.115,<1
uvicorn>=0.30,<1
```

위 의존성 범위는 학습용 예시다. 실제 프로젝트에서는 사용 시점의 호환성을 확인하고 필요한 경우 버전을 고정한다.

### 4-3. Dockerfile 작성

**Dockerfile**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN python -m pip install \
    --no-cache-dir \
    -r requirements.txt

COPY app/ ./app/

RUN useradd \
    --create-home \
    --uid 10001 \
    appuser

USER appuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", \
     "--host", "0.0.0.0", "--port", "8000"]
```

이 예제는 Linux 기반 Python 이미지에서 FastAPI를 실행하도록 구성했다.

**주요 명령어 설명**

① `FROM`

```dockerfile
FROM python:3.12-slim
```

Python 3.12 기반의 Slim 이미지를 사용한다.

Slim 이미지는 일반적인 전체 기반 이미지보다 포함된 패키지가 적을 수 있지만, 모든 프로젝트에서 가장 작거나 안전한 이미지를 보장하지는 않는다.

② `WORKDIR`

```dockerfile
WORKDIR /app
```

컨테이너 내부의 작업 디렉터리를 `/app`으로 지정한다.

③ `COPY`

```dockerfile
COPY requirements.txt .
```

빌드 컨텍스트의 `requirements.txt`를 컨테이너 이미지의 현재 작업 디렉터리로 복사한다.

④ `RUN`

```dockerfile
RUN python -m pip install \
    --no-cache-dir \
    -r requirements.txt
```

이미지 빌드 중 필요한 Python 라이브러리를 설치한다.

⑤ `USER`

```dockerfile
USER appuser
```

이후 실행되는 프로세스의 기본 사용자를 `appuser`로 지정한다.

Root가 아닌 사용자로 실행하면 일부 권한 오용의 영향을 줄이는 데 도움이 된다.

⑥ `EXPOSE`

```dockerfile
EXPOSE 8000
```

애플리케이션이 사용하는 컨테이너 포트를 문서화한다.

`EXPOSE`만으로 호스트에 포트가 공개되는 것은 아니다.

⑦ `CMD`

```dockerfile
CMD ["uvicorn", "app.main:app",
     "--host", "0.0.0.0", "--port", "8000"]
```

컨테이너를 실행할 때 사용할 기본 명령어다.

JSON 배열 형식의 `CMD`는 실행 파일과 인자를 명확하게 전달할 수 있다.

### 4-4. 이미지 빌드

Docker가 설치되고 실행 중인 환경에서 프로젝트 루트로 이동한다.

```powershell
docker build -t fastapi-study:1.0 .
```

- `docker build`: 이미지 빌드
- `-t`: 이미지 이름과 태그 지정
- `fastapi-study`: 이미지 이름
- `1.0`: 이미지 태그
- `.`: 현재 디렉터리를 빌드 컨텍스트로 사용

### 4-5. 이미지 확인

```powershell
docker image ls
```

생성된 Docker 이미지 목록을 확인한다.

### 4-6. 컨테이너 실행

```powershell
docker run -d --name fastapi-test -p 8000:8000 fastapi-study:1.0
```

- `-d`: 백그라운드 실행
- `--name`: 컨테이너 이름 지정
- `-p 8000:8000`: 호스트 포트와 컨테이너 포트 연결

로컬 PC에서만 접근하도록 제한하고 싶다면 다음처럼 호스트 주소를 지정할 수 있다.

```powershell
docker run -d --name fastapi-test -p 127.0.0.1:8000:8000 fastapi-study:1.0
```

이미 같은 이름의 컨테이너가 존재한다면 제거하거나 이름을 변경해야 한다.

### 4-7. 실행 결과 확인

```powershell
docker ps
```

컨테이너 로그:

```powershell
docker logs fastapi-test
```

API 테스트:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
```

정상적인 경우 다음 응답을 기대할 수 있다.

```json
{
  "status": "ok"
}
```

### 4-8. 컨테이너 종료 및 삭제

```powershell
docker stop fastapi-test
docker rm fastapi-test
```

사용하지 않는 이미지 삭제:

```powershell
docker image rm fastapi-study:1.0
```

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI 백엔드 서버

FastAPI 서버를 Docker로 실행하는 경우 다음 구조를 사용할 수 있다.

```text
사용자
   ↓
HTTP 요청
   ↓
호스트 포트 8000
   ↓
Docker Container
   ↓
Uvicorn
   ↓
FastAPI
   ↓
JSON 응답
```

### 5-1. 개발 목적

- Python 실행 환경 통일
- 애플리케이션 실행 방법 문서화
- 패키지 의존성 관리
- 서버 배포 절차 단순화
- 다른 개발 환경에서 실행 가능 여부 확인

### 5-2. 실습 검증 항목

| 확인 항목 | 검증 방법 |
|---|---|
| 이미지 생성 | `docker image ls` |
| 컨테이너 실행 | `docker ps` |
| 정상 응답 | `/health` 요청 |
| 오류 확인 | `docker logs` |
| Python 환경 | 컨테이너 내부 Python 버전 확인 |
| 비Root 실행 | `docker exec fastapi-test id` |

위 항목은 실습용 검증 계획이며 실제 성공 결과는 실행 후 기록한다.

### 5-3. 이미지 빌드 최적화

이미지 빌드가 느린 경우 다음 사항을 확인한다.

- 불필요한 파일이 빌드 컨텍스트에 포함되었는가?
- 의존성 설치 레이어가 불필요하게 다시 빌드되는가?
- 기반 이미지에 필요하지 않은 패키지가 포함되었는가?
- `.dockerignore`가 적용되었는가?

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. Dockerfile과 Docker Image는 다르다

- Dockerfile: 이미지를 만드는 방법을 정의
- Image: 빌드된 실행 환경
- Container: 이미지를 기반으로 생성된 실행 인스턴스

### 6-2. EXPOSE만으로 외부 접근이 가능하지 않다

`EXPOSE 8000`은 이미지에서 사용할 포트를 선언하는 역할이다.

호스트에서 접근하려면 일반적으로 `docker run -p` 등의 포트 게시 설정이 필요하다.

### 6-3. COPY 경로 오류

```dockerfile
COPY requirements.txt .
```

이 명령어는 빌드 컨텍스트에 `requirements.txt`가 존재해야 정상 동작한다.

파일 경로가 잘못되었거나 `.dockerignore`에서 제외되었다면 빌드에 실패할 수 있다.

### 6-4. CMD와 RUN의 차이

| 구분 | RUN | CMD |
|---|---|---|
| 실행 시점 | 이미지 빌드 중 | 컨테이너 실행 시 |
| 주요 목적 | 패키지 설치, 파일 생성 등 | 기본 실행 프로그램 지정 |
| 실행 결과 | 이미지 빌드에 반영 | 컨테이너 실행 동작 |

### 6-5. 비밀정보를 이미지에 포함하지 않는다

다음과 같이 API 키를 Dockerfile에 작성하는 방식은 피해야 한다.

```dockerfile
ENV API_KEY=actual-secret-value
```

또한 빌드용 Secret을 `ARG`로 전달하는 방식도 정보가 빌드 메타데이터나 이력에 남을 수 있어 적절하지 않다.

빌드 과정에서 인증정보가 필요한 경우 Docker BuildKit의 Secret Mount 등의 기능을 활용할 수 있다.

### 6-6. 기반 이미지의 신뢰성 검토

외부 이미지를 사용하기 전에 다음 사항을 확인한다.

- 이미지의 공식 제공 여부
- 지원 및 유지보수 상태
- 운영체제와 런타임 버전
- 알려진 취약점
- 이미지 업데이트 정책

운영 환경에서는 변경되지 않는 이미지 Digest로 고정하는 방식도 고려할 수 있다.

### 6-7. Docker는 가상머신과 다르다

컨테이너는 일반적으로 호스트 커널을 공유한다.

따라서 Docker가 가상머신과 동일한 격리 수준을 제공한다고 가정해서는 안 된다.

---

## 7. 핵심 정리 (Summary)

- Dockerfile은 Docker 이미지를 생성하는 방법을 정의하는 파일이다.
- Dockerfile → Image → Container 순서로 이해할 수 있다.
- `FROM`은 기반 이미지, `WORKDIR`은 작업 디렉터리를 지정한다.
- `COPY`는 파일을 복사하고 `RUN`은 이미지 빌드 중 명령어를 실행한다.
- `CMD`는 컨테이너의 기본 실행 명령을 지정한다.
- `EXPOSE`는 포트를 문서화하지만 실제 호스트 공개 설정은 아니다.
- 빌드 캐시를 고려해 Dockerfile 명령어 순서를 구성하면 효율성을 높일 수 있다.
- 가능하면 최소 권한 사용자로 애플리케이션을 실행해야 한다.
- Dockerfile에 API 키와 비밀번호를 직접 작성해서는 안 된다.
- 실제 프로젝트에서는 `.dockerignore`를 함께 사용하는 것이 좋다.

---

## 8. 참고 자료 (References)

- [Docker 공식 문서 - Dockerfile Reference](https://docs.docker.com/reference/dockerfile/)
- [Docker 공식 문서 - Dockerfile Overview](https://docs.docker.com/build/concepts/dockerfile/)
- [Docker 공식 문서 - Building Best Practices](https://docs.docker.com/build/building/best-practices/)
- [Docker 공식 문서 - Build Cache](https://docs.docker.com/build/cache/)
- [Docker 공식 문서 - Build Secrets](https://docs.docker.com/build/building/secrets)
- [Docker 공식 문서 - Running Containers](https://docs.docker.com/engine/containers/run/)

---
