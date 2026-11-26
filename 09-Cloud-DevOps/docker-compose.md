# Docker Compose 및 다중 컨테이너 관리 정리

> **한 줄 요약:** Docker Compose는 여러 컨테이너로 구성된 애플리케이션의 서비스, 네트워크, 볼륨, 환경변수 등을 YAML 파일로 정의하고 하나의 명령으로 실행·관리할 수 있는 도구다.

## 1. 개념 (What)

### 1-1. Docker Compose란?

Docker Compose는 여러 Docker 컨테이너를 하나의 애플리케이션으로 구성하고 관리하기 위한 도구다.

일반적으로 웹 애플리케이션은 하나의 프로그램으로만 구성되지 않는다.

예를 들어 다음과 같은 서비스가 함께 사용될 수 있다.

- FastAPI 백엔드
- MySQL 데이터베이스
- Redis 캐시
- Nginx 리버스 프록시

각 컨테이너를 개별 명령어로 생성하고 관리할 수도 있지만, 서비스가 많아지면 설정과 실행 순서를 관리하기 어려워질 수 있다.

Docker Compose는 이러한 설정을 YAML 파일에 선언해 관리한다.

### 1-2. compose.yaml이란?

`compose.yaml`은 Docker Compose가 읽는 대표적인 설정 파일이다.

서비스별 이미지, 빌드 방법, 포트, 볼륨, 환경변수, 네트워크 등을 정의한다.

다음과 같은 파일 이름도 사용할 수 있다.

- `compose.yaml` — 권장되는 기본 이름
- `compose.yml`
- `docker-compose.yaml`
- `docker-compose.yml`

새 프로젝트에서는 일반적으로 `compose.yaml`을 추천한다.

### 1-3. 주요 용어

| 용어 | 의미 |
|---|---|
| Compose Project | 여러 서비스를 하나의 애플리케이션 단위로 관리하는 구성 |
| Service | 컨테이너를 실행하기 위한 설정 단위 |
| Container | 서비스 설정으로 생성되는 실행 인스턴스 |
| `image` | 사용할 Docker 이미지 |
| `build` | Dockerfile을 이용한 이미지 빌드 설정 |
| `ports` | 호스트와 컨테이너 간 포트 연결 |
| `environment` | 컨테이너에 전달할 환경변수 |
| `env_file` | 환경변수 파일에서 컨테이너 환경변수 로드 |
| `volumes` | 데이터 저장소나 호스트 디렉터리 연결 |
| `networks` | 서비스 간 네트워크 설정 |
| `depends_on` | 서비스 간 시작 및 종료 의존성 |
| `healthcheck` | 서비스 상태 검사 |

### 1-4. Dockerfile과 Docker Compose의 차이

| 구분 | Dockerfile | Docker Compose |
|---|---|---|
| 주요 목적 | Docker 이미지 생성 | 여러 서비스 구성 및 실행 |
| 주요 파일 | `Dockerfile` | `compose.yaml` |
| 주요 명령어 | `docker build` | `docker compose up` |
| 설정 대상 | 이미지 빌드 과정 | 서비스·네트워크·볼륨 등 |
| 관계 | 이미지 제작 | 이미지를 빌드하거나 가져와 실행 |

두 기술은 경쟁 관계가 아니라 함께 사용하는 관계다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 여러 컨테이너의 통합 관리

FastAPI와 Redis를 각각 실행하려면 개별 Docker 명령어를 사용해야 한다.

반면 Docker Compose에서는 두 서비스를 하나의 설정 파일에 정의하고 함께 실행할 수 있다.

```text
Docker Compose
      │
      ├── FastAPI Container
      │
      └── Redis Container
```

### 2-2. 개발 환경 구성 단순화

팀원이 프로젝트를 Clone한 후 Docker와 필요한 설정을 준비했다면 다음 명령어로 서비스를 실행할 수 있다.

```bash
docker compose up -d
```

서비스별 실행 명령어를 외울 필요 없이 설정 파일을 통해 환경을 구성할 수 있다.

### 2-3. 설정의 일관성 유지

서비스별 포트, 환경변수, 네트워크, 볼륨을 파일로 관리할 수 있다.

설정 파일을 Git으로 관리하면 팀원들이 동일한 서비스 구성을 참고할 수 있다.

단, 실제 인증정보는 공개 설정 파일에 포함하지 않아야 한다.

### 2-4. 서비스 간 통신 관리

Compose는 기본적으로 프로젝트용 네트워크를 생성한다.

동일한 네트워크에 연결된 컨테이너는 서비스 이름을 이용해 서로 통신할 수 있다.

예를 들어 FastAPI 컨테이너가 Redis에 연결할 때 `redis`라는 서비스 이름을 사용할 수 있다.

---

## 3. 동작 원리 (How)

### 3-1. Docker Compose 실행 흐름

```text
compose.yaml 작성
       ↓
docker compose up 실행
       ↓
설정 파일 분석
       ↓
필요한 이미지 빌드 또는 다운로드
       ↓
네트워크 및 볼륨 준비
       ↓
서비스별 컨테이너 생성
       ↓
컨테이너 실행
       ↓
애플리케이션 간 통신
```

### 3-2. 다중 컨테이너 아키텍처

```text
사용자 브라우저
       ↓
localhost:8000
       ↓
FastAPI Container
       │
       │ redis:6379
       ↓
Redis Container
       ↓
Redis Data Volume
```

FastAPI는 사용자 요청을 처리하고 Redis는 캐시나 임시 데이터 저장 등의 역할을 수행할 수 있다.

### 3-3. Service와 Container의 관계

Compose 파일의 `services`는 컨테이너 실행을 위한 설정을 정의한다.

하나의 서비스에서 하나 이상의 컨테이너를 실행할 수도 있다.

예를 들어 API 서버는 여러 인스턴스로 확장할 수 있지만, 서비스 확장 가능 여부는 포트 구성 및 애플리케이션 특성에 따라 달라진다.

### 3-4. 서비스 이름 기반 통신

동일한 Compose 네트워크에 연결된 서비스는 일반적으로 서비스 이름을 이용해 통신한다.

```text
api → redis:6379
```

여기서 `redis`는 Compose 서비스 이름이다.

컨테이너 안의 `localhost`는 일반적으로 해당 컨테이너 자신을 가리킨다.

따라서 FastAPI 컨테이너에서 Redis에 접속할 때 `localhost:6379`를 사용하면 의도한 Redis 컨테이너에 연결되지 않을 수 있다.

---

## 4. 사용 방법 (Usage)

### 4-1. 프로젝트 구조

FastAPI와 Redis를 함께 실행하는 학습용 프로젝트를 구성한다.

```text
docker-compose-study/
├── Dockerfile
├── .dockerignore
├── compose.yaml
├── requirements.txt
├── app/
│   ├── __init__.py
│   └── main.py
└── README.md
```

### 4-2. Python 의존성 작성

**requirements.txt**

```text
fastapi>=0.115,<1
uvicorn>=0.30,<1
redis>=5,<8
```

이 버전 범위는 학습용 예시다. 실제 프로젝트에서는 사용 시점의 호환성을 확인하고 필요에 따라 버전을 고정한다.

### 4-3. FastAPI 코드 작성

**app/main.py**

```python
import os

import redis
from fastapi import FastAPI, HTTPException

app = FastAPI()

redis_client = redis.Redis(
    host=os.getenv("REDIS_HOST", "redis"),
    port=int(os.getenv("REDIS_PORT", "6379")),
    decode_responses=True,
    socket_connect_timeout=2,
    socket_timeout=2,
)


@app.get("/health")
def health():
    return {"status": "ok"}


@app.get("/redis-check")
def redis_check():
    try:
        redis_client.ping()
    except redis.RedisError:
        raise HTTPException(
            status_code=503,
            detail="Redis unavailable"
        )

    return {"redis": "connected"}


@app.post("/counter")
def increase_counter():
    try:
        count = redis_client.incr("request_count")
    except redis.RedisError:
        raise HTTPException(
            status_code=503,
            detail="Redis unavailable"
        )

    return {"count": count}
```

**코드 설명**

- `os.getenv()`: 환경변수 조회
- `redis.Redis()`: Redis 클라이언트 생성
- `ping()`: Redis 연결 확인
- `incr()`: 지정한 키의 숫자 값 증가
- `HTTPException`: 연결 실패 시 HTTP 오류 응답

이 예제는 학습 목적이며 별도의 사용자 인증이나 요청 제한은 구현하지 않았다.

### 4-4. Dockerfile 작성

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

### 4-5. .dockerignore 작성

**.dockerignore**

```dockerignore
.git/
.venv/
.env
.env.*
__pycache__/
**/__pycache__/
*.py[cod]
.pytest_cache/
*.log
```

빌드에 불필요한 파일을 제외한다.

### 4-6. compose.yaml 작성

**compose.yaml**

```yaml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile

    ports:
      - "127.0.0.1:8000:8000"

    environment:
      REDIS_HOST: redis
      REDIS_PORT: "6379"

    depends_on:
      redis:
        condition: service_healthy

    restart: unless-stopped

  redis:
    image: redis:7-alpine

    command:
      - redis-server
      - --appendonly
      - "yes"

    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s

    volumes:
      - redis-data:/data

volumes:
  redis-data:
```

위 예제는 로컬 개발 환경을 위한 구성이다.

Redis는 호스트에 포트를 게시하지 않았으며 Compose 내부 네트워크에서 API 서비스가 접근한다.

실제 운영 환경에서는 인증, 네트워크 제한, 이미지 버전 고정, Secret 관리 등 추가 보안 구성이 필요하다.

### 4-7. 주요 설정 설명

**① services**

```yaml
services:
  api:
  redis:
```

실행할 서비스를 정의한다.

**② build**

```yaml
build:
  context: .
  dockerfile: Dockerfile
```

현재 디렉터리를 빌드 컨텍스트로 사용하고 지정된 Dockerfile로 이미지를 생성한다.

**③ ports**

```yaml
ports:
  - "127.0.0.1:8000:8000"
```

호스트의 루프백 주소 8000 포트와 컨테이너의 8000 포트를 연결한다.

**④ environment**

```yaml
environment:
  REDIS_HOST: redis
  REDIS_PORT: "6379"
```

API 컨테이너에서 사용할 환경변수를 설정한다.

**⑤ depends_on**

```yaml
depends_on:
  redis:
    condition: service_healthy
```

Redis가 Health Check를 통과한 후 API 서비스를 시작하도록 의존성을 지정한다.

단순 `depends_on`만 사용하는 경우에는 상대 서비스의 준비 완료까지 보장하지 않는다.

**⑥ healthcheck**

```yaml
healthcheck:
  test: ["CMD", "redis-cli", "ping"]
```

Redis 컨테이너가 정상적으로 응답할 수 있는지 검사한다.

실제 운영 환경에서는 인증 설정과 네트워크 정책에 맞는 Health Check를 설계해야 한다.

**⑦ volumes**

```yaml
volumes:
  - redis-data:/data
```

Redis 데이터를 Named Volume에 저장한다.

컨테이너를 제거하더라도 Volume이 유지된다면 저장된 데이터를 보존할 수 있다.

### 4-8. Compose 설정 검사

```powershell
docker compose config
```

Compose가 해석한 최종 설정을 확인한다.

환경변수를 사용한 경우 출력에 실제 값이 포함될 수 있으므로 로그 공유 시 주의해야 한다.

### 4-9. 서비스 실행

```powershell
docker compose up -d --build
```

- `up`: 서비스 생성 및 실행
- `-d`: 백그라운드 실행
- `--build`: 서비스 시작 전 이미지 빌드

### 4-10. 실행 상태 확인

```powershell
docker compose ps
```

로그 확인:

```powershell
docker compose logs
```

API 로그만 확인:

```powershell
docker compose logs -f api
```

### 4-11. API 테스트

Health Check:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
```

Redis 연결 확인:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/redis-check
```

정상적인 Redis 연결 응답 예시:

```json
{
  "redis": "connected"
}
```

카운터 증가:

```powershell
Invoke-RestMethod `
  -Method Post `
  -Uri http://127.0.0.1:8000/counter
```

요청을 반복하면 Redis에 저장된 `request_count`가 증가하는 결과를 기대할 수 있다.

### 4-12. 서비스 중지 및 제거

서비스 중지:

```powershell
docker compose stop
```

중지된 서비스 재시작:

```powershell
docker compose start
```

서비스 컨테이너 및 기본 네트워크 제거:

```powershell
docker compose down
```

Named Volume까지 삭제:

```powershell
docker compose down -v
```

**주의:** `down -v`는 Compose에서 관리하는 Named Volume을 제거하므로 저장된 데이터가 삭제될 수 있다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: AI 분석 백엔드

FastAPI 서버가 분석 요청을 처리하고 Redis를 이용해 세션이나 임시 데이터를 관리하는 프로젝트를 가정한다.

```text
Client
   ↓
FastAPI Service
   │
   ├── Request Validation
   │
   ├── Analysis Logic
   │
   └── Redis Service
          ↓
       Redis Volume
```

### 5-1. 서비스 역할

| 서비스 | 역할 |
|---|---|
| FastAPI | 요청 처리, 검증, API 응답 |
| Redis | 임시 데이터, 캐시, 세션 등의 저장 |
| Docker Compose | 서비스 실행 및 네트워크 구성 |
| Docker Volume | Redis 데이터 영속성 지원 |

### 5-2. 실습 목표

1. Compose 파일을 이용해 서비스를 함께 실행한다.
2. FastAPI에서 Redis 서비스 이름으로 연결한다.
3. Redis 연결 상태를 확인한다.
4. 카운터 데이터를 저장하고 조회한다.
5. 컨테이너를 재생성한 후 Volume의 데이터 유지 여부를 확인한다.
6. 서비스 중지 및 제거 방법을 구분한다.

### 5-3. 데이터 유지 확인

카운터 API를 호출한 뒤 다음 명령어로 서비스를 내린다.

```powershell
docker compose down
```

다시 실행한다.

```powershell
docker compose up -d
```

동일한 Named Volume과 Redis 데이터 저장 설정이 유지된다면 카운터 값이 보존될 수 있다.

데이터 보존 여부는 Redis의 지속성 설정과 데이터 기록 시점에도 영향을 받으므로 실제 결과를 확인해야 한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. Docker Compose와 Dockerfile은 다르다

Dockerfile은 이미지 빌드 설정이고 Docker Compose는 여러 서비스의 실행 구성을 정의한다.

Compose는 Dockerfile을 이용해 이미지를 빌드할 수도 있다.

### 6-2. localhost와 서비스 이름의 차이

컨테이너 내부에서 `localhost`는 일반적으로 해당 컨테이너 자신을 의미한다.

FastAPI 컨테이너에서 Redis에 접근하려면 같은 Compose 네트워크에서 `redis:6379`처럼 서비스 이름을 사용하는 것이 적절하다.

### 6-3. depends_on이 준비 완료를 보장하지 않을 수 있다

단순히 서비스를 먼저 시작했다고 해당 애플리케이션이 요청을 받을 준비가 완료되었다는 의미는 아니다.

서비스 준비 상태를 확인하려면 Health Check와 `service_healthy` 조건을 활용할 수 있다.

### 6-4. 환경변수와 Secret을 구분해야 한다

다음과 같이 실제 비밀번호를 Compose 파일에 직접 작성하는 것은 피해야 한다.

```yaml
environment:
  DB_PASSWORD: actual-password
```

개발 환경에서는 `.env`를 이용할 수 있지만 `.env`도 평문 파일이므로 별도의 보호가 필요하다.

운영 환경에서는 적절한 Secret 관리 방식과 서비스 인증 체계를 적용해야 한다.

### 6-5. env_file과 .env는 같은 기능이 아니다

`.env`는 Compose 파일의 변수 치환에 활용될 수 있다.

반면 `env_file`은 파일에 정의된 환경변수를 컨테이너에 전달하기 위한 서비스 설정이다.

따라서 두 기능을 구분해야 한다.

### 6-6. Volume 삭제에 주의해야 한다

```bash
docker compose down -v
```

이 명령어는 일반적인 `down`과 달리 관리 대상 Volume까지 삭제할 수 있다.

데이터베이스를 사용하는 프로젝트에서는 저장된 데이터가 사라지지 않도록 주의해야 한다.

### 6-7. 포트를 외부에 불필요하게 공개하지 않는다

MySQL이나 Redis를 내부 컨테이너에서만 사용한다면 호스트 포트를 게시하지 않는 방식을 고려할 수 있다.

외부 접근이 필요한 서비스도 방화벽과 인증 등을 함께 설정해야 한다.

### 6-8. restart 설정만으로 서비스 장애가 해결되지는 않는다

`restart: unless-stopped`는 컨테이너 종료 시 재시작 정책을 적용한다.

하지만 애플리케이션이 정상적으로 동작하지 않는 상태에서도 프로세스가 계속 실행 중이라면 재시작만으로 문제를 해결할 수 없다.

따라서 Health Check와 애플리케이션 모니터링도 필요하다.

### 6-9. Docker Compose와 Kubernetes는 다르다

Docker Compose는 여러 컨테이너 서비스의 구성을 정의하고 실행하는 데 유용하다.

Kubernetes는 컨테이너화된 워크로드의 배포, 확장, 복구 등을 관리하는 오케스트레이션 플랫폼이다.

Compose가 모든 대규모 운영 기능을 대체하는 것은 아니다.

---

## 7. 핵심 정리 (Summary)

- Docker Compose는 여러 컨테이너 서비스를 하나의 YAML 파일로 관리한다.
- `compose.yaml`은 대표적인 Compose 설정 파일이다.
- `services`에 애플리케이션별 실행 설정을 정의한다.
- `build`는 이미지 빌드, `image`는 사용할 이미지를 지정한다.
- `ports`는 호스트와 컨테이너 사이의 포트를 연결한다.
- 동일한 Compose 네트워크에서는 서비스 이름으로 통신할 수 있다.
- `depends_on`만으로 서비스 준비 완료가 보장되지는 않는다.
- `healthcheck`와 `service_healthy`를 활용해 의존 서비스 준비 상태를 확인할 수 있다.
- Named Volume은 컨테이너와 별도로 데이터를 유지하는 데 사용된다.
- `docker compose up`, `ps`, `logs`, `down`은 기본적인 관리 명령어다.
- 실제 비밀번호와 API 키를 Compose 파일에 직접 작성해서는 안 된다.
- 운영 환경에서는 인증, 접근 제어, 네트워크 보안, 모니터링 등을 추가로 고려해야 한다.

---

## 8. 참고 자료 (References)

- [Docker 공식 문서 - Docker Compose](https://docs.docker.com/compose/)
- [Docker 공식 문서 - Compose Quickstart](https://docs.docker.com/compose/gettingstarted/)
- [Docker 공식 문서 - Compose File Reference](https://docs.docker.com/reference/compose-file/)
- [Docker 공식 문서 - Define Services](https://docs.docker.com/reference/compose-file/services/)
- [Docker 공식 문서 - Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)
- [Docker 공식 문서 - Startup Order](https://docs.docker.com/compose/how-tos/startup-order/)
- [Docker 공식 문서 - Manage Data in Docker](https://docs.docker.com/engine/storage/)

---
