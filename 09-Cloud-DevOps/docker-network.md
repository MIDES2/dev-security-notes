# Docker Network 및 컨테이너 통신 정리

> **한 줄 요약:** Docker Network는 컨테이너 간 통신과 외부 네트워크 연결을 관리하는 기능으로, 네트워크 드라이버와 포트 게시 설정을 통해 서비스 간 연결 및 네트워크 격리를 구성할 수 있다.

## 1. 개념 (What)

### 1-1. Docker Network란?

Docker Network는 컨테이너가 다른 컨테이너나 외부 시스템과 통신할 수 있도록 네트워크 연결을 구성하고 관리하는 기능이다.

일반적인 웹 애플리케이션은 여러 서비스로 구성된다.

예를 들어 다음과 같다.

- FastAPI: HTTP 요청 처리
- Redis: 캐시 및 세션 데이터 관리
- MySQL: 데이터베이스
- Nginx: 리버스 프록시

Docker Network를 이용하면 이러한 서비스가 서로 통신하도록 연결하거나 네트워크를 분리할 수 있다.

### 1-2. 주요 용어

| 용어 | 의미 |
|---|---|
| Network Driver | Docker 네트워크 연결 방식을 구현하는 구성 요소 |
| Bridge Network | 하나의 Docker 호스트 내 컨테이너 통신에 주로 사용하는 네트워크 |
| Host Network | 컨테이너가 호스트의 네트워크 네임스페이스를 사용하는 방식 |
| None Network | 컨테이너의 외부 네트워크 연결을 기본적으로 비활성화하는 방식 |
| Overlay Network | 여러 Docker 호스트에 걸친 컨테이너 통신을 지원하는 네트워크 |
| Port Publishing | 컨테이너 포트를 호스트의 주소와 포트에 연결하는 기능 |
| DNS | 이름을 IP 주소로 변환하는 시스템 |
| Service Discovery | 서비스 이름 등을 이용해 통신 대상을 찾는 기능 |
| Network Namespace | 프로세스가 사용하는 네트워크 자원과 설정을 격리하는 Linux 기능 |
| Internal Network | 외부 연결을 제한하도록 구성한 Docker 네트워크 |

### 1-3. 주요 네트워크 드라이버

| 드라이버 | 특징 | 대표적인 용도 |
|---|---|---|
| Bridge | 같은 Docker 호스트의 컨테이너 연결 | 일반적인 로컬 컨테이너 통신 |
| Host | 호스트의 네트워크 네임스페이스 사용 | 네트워크 오버헤드 감소가 필요한 환경 |
| None | 네트워크 연결 격리 | 네트워크가 필요 없는 작업 |
| Overlay | 여러 Docker 호스트 사이 통신 | Swarm 등 다중 호스트 환경 |
| Macvlan | 컨테이너에 별도 MAC 주소를 부여하는 방식 | 물리 네트워크에 직접 연결된 것처럼 동작 |
| IPvlan | IP 기반 네트워크 연결 구성 | 특정 네트워크 요구사항이 있는 환경 |

실제 지원 여부와 동작 방식은 Docker Engine의 실행 환경 및 드라이버 설정에 따라 달라진다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 컨테이너 간 통신

FastAPI와 Redis를 서로 다른 컨테이너에서 실행하더라도 같은 Docker 네트워크에 연결하면 통신할 수 있다.

```text
FastAPI Container
        │
        │ TCP
        ▼
Redis Container
```

사용자 정의 Bridge Network에서는 일반적으로 컨테이너 이름을 이용해 통신 대상을 찾을 수 있다.

### 2-2. 서비스별 네트워크 분리

모든 컨테이너를 하나의 네트워크에 연결할 필요는 없다.

예를 들어 프론트엔드와 백엔드 네트워크를 구분할 수 있다.

```text
Public Client
     ↓
Frontend Network
     ↓
FastAPI
     ↓
Backend Network
     ↓
Database
```

데이터베이스를 외부에 공개하지 않고 백엔드 서비스와 연결할 수 있다.

단, Docker 네트워크 분리는 인증 및 접근 제어를 완전히 대체하지 않는다.

### 2-3. 포트 충돌 관리

컨테이너 내부에서는 여러 서비스가 같은 포트를 사용하더라도 각각 별도의 네트워크 환경에서 실행할 수 있다.

하지만 같은 호스트 IP 주소와 포트 조합으로 여러 컨테이너의 포트를 게시하면 충돌이 발생할 수 있다.

### 2-4. 외부 접근 범위 제한

서비스가 외부에 공개될 필요가 없다면 포트를 게시하지 않는 것이 좋다.

특히 Redis와 데이터베이스는 내부 네트워크에서만 접근할 수 있도록 구성하는 것이 일반적으로 유리하다.

---

## 3. 동작 원리 (How)

### 3-1. Docker Network 통신 구조

```text
Docker Host
    │
    ├── Bridge Network
    │       │
    │       ├── FastAPI Container
    │       │       │
    │       │       └── api:8000
    │       │
    │       └── Redis Container
    │               │
    │               └── redis:6379
    │
    └── Host Port
            │
            └── 127.0.0.1:8000
```

FastAPI와 Redis가 같은 사용자 정의 Bridge Network에 연결되어 있으면 서비스 이름을 이용해 통신할 수 있다.

### 3-2. 컨테이너 내부 localhost의 의미

컨테이너에서 `localhost`는 일반적으로 해당 컨테이너 자신의 네트워크 환경을 의미한다.

따라서 FastAPI 컨테이너가 Redis 컨테이너에 접속할 때 다음 주소는 의도한 연결이 아닐 수 있다.

```text
localhost:6379
```

같은 Compose 네트워크에서 Redis 서비스 이름이 `redis`라면 다음과 같이 접근한다.

```text
redis:6379
```

### 3-3. Docker DNS

사용자 정의 Bridge Network에서는 Docker가 컨테이너 이름을 기반으로 이름 확인을 지원한다.

Compose에서는 서비스 이름으로 다른 서비스에 접근할 수 있다.

```text
Service Name
     ↓
Docker DNS
     ↓
Container IP
     ↓
TCP 연결
```

컨테이너가 재생성되면 IP 주소가 달라질 수 있기 때문에 특정 IP를 직접 사용하는 방식보다는 서비스 이름을 활용하는 것이 좋다.

### 3-4. 포트 게시(Publishing)

다음 명령어를 살펴보자.

```bash
docker run -p 127.0.0.1:8080:80 nginx:stable-alpine
```

의미:

```text
Host
127.0.0.1:8080
       ↓
Docker Port Publishing
       ↓
Nginx Container
Port 80
```

- `127.0.0.1`: 호스트에서 바인딩할 IP 주소
- `8080`: 호스트 포트
- `80`: 컨테이너 포트

호스트 주소를 생략하면 기본 설정에서 더 넓은 네트워크 인터페이스에 포트가 공개될 수 있다.

---

## 4. 사용 방법 (Usage)

### 4-1. 네트워크 목록 확인

Windows PowerShell:

```powershell
docker network ls
```

현재 Docker Engine에 존재하는 네트워크를 확인한다.

### 4-2. 사용자 정의 Bridge Network 생성

```powershell
docker network create study-network
```

기본적으로 사용자 정의 Bridge Network가 생성된다.

드라이버를 명시하려면 다음과 같이 작성한다.

```powershell
docker network create --driver bridge study-network
```

이미 같은 이름의 네트워크가 있다면 생성 명령어가 실패할 수 있다.

### 4-3. 네트워크 상세 정보 확인

```powershell
docker network inspect study-network
```

다음 정보를 확인할 수 있다.

- 네트워크 드라이버
- 네트워크 ID
- 연결된 컨테이너
- IP 주소 및 서브넷
- 네트워크 옵션

### 4-4. 컨테이너를 네트워크에 연결

Alpine Linux 컨테이너 두 개를 같은 네트워크에 실행한다.

```powershell
docker run -d `
  --name test-container-a `
  --network study-network `
  alpine:3.22 sleep 3600
```

```powershell
docker run -d `
  --name test-container-b `
  --network study-network `
  alpine:3.22 sleep 3600
```

### 4-5. 컨테이너 간 통신 확인

컨테이너 A에서 B로 통신해 본다.

```powershell
docker exec test-container-a ping -c 3 test-container-b
```

정상적인 경우 컨테이너 이름이 IP 주소로 변환되고 통신 결과가 출력된다.

단, ICMP 통신 여부는 네트워크 정책이나 컨테이너 도구 구성에 따라 달라질 수 있다.

### 4-6. 실행 중인 컨테이너 연결

다른 네트워크에서 실행 중인 컨테이너를 추가로 연결할 수 있다.

```powershell
docker network connect study-network another-container
```

해당 컨테이너가 존재하고 네트워크 연결을 지원해야 한다.

연결 해제:

```powershell
docker network disconnect study-network another-container
```

### 4-7. Docker Compose 네트워크 구성

다음은 FastAPI와 Redis를 함께 실행하는 예시다.

**compose.yaml**

```yaml
services:
  api:
    build: .
    ports:
      - "127.0.0.1:8000:8000"
    environment:
      REDIS_HOST: redis
      REDIS_PORT: "6379"
    networks:
      - backend

  redis:
    image: redis:7-alpine
    networks:
      - backend

networks:
  backend:
    driver: bridge
```

두 서비스는 `backend` 네트워크를 공유한다.

Redis는 호스트에 포트를 게시하지 않았기 때문에 일반적인 호스트 포트 접근 방식으로는 공개되지 않는다.

이 예제의 `api` 서비스는 프로젝트 루트에 Dockerfile이 존재한다고 가정한다.

### 4-8. Frontend와 Backend 네트워크 분리

다음과 같은 구성을 사용할 수 있다.

```yaml
services:
  nginx:
    image: nginx:stable-alpine
    ports:
      - "127.0.0.1:8080:80"
    networks:
      - frontend
      - backend

  api:
    build: .
    networks:
      - backend

  redis:
    image: redis:7-alpine
    networks:
      - backend

networks:
  frontend:
    driver: bridge

  backend:
    driver: bridge
    internal: true
```

이 예제는 네트워크 배치를 설명하기 위한 구성이다.

`nginx`와 `api`는 실제 서비스 설정에 따라 통신할 수 있지만, Nginx가 API 요청을 전달하려면 별도의 리버스 프록시 설정이 필요하다.

`internal: true`는 해당 네트워크의 외부 연결을 제한하기 위한 설정이다.

따라서 외부 API 통신이나 패키지 다운로드가 필요한 서비스에서는 네트워크 구성을 추가로 검토해야 한다.

### 4-9. 네트워크 삭제

먼저 실습 컨테이너를 제거한다.

```powershell
docker rm -f test-container-a test-container-b
```

이후 네트워크를 제거한다.

```powershell
docker network rm study-network
```

네트워크에 다른 컨테이너가 연결되어 있다면 삭제가 제한될 수 있다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI + Redis + MySQL

```text
Client
   ↓ HTTP
Nginx
   ↓
FastAPI
   ├── Redis
   └── MySQL
```

서비스별 역할은 다음과 같다.

| 서비스 | 역할 | 외부 포트 공개 |
|---|---|---|
| Nginx | 외부 HTTP 요청 수신 | 필요에 따라 공개 |
| FastAPI | API 및 비즈니스 로직 | 내부 통신만으로 운영 가능 |
| Redis | 캐시 및 임시 데이터 | 일반적으로 불필요 |
| MySQL | 데이터베이스 | 일반적으로 불필요 |

### 5-1. 실습 목표

1. Docker 네트워크 생성
2. 서비스별 컨테이너 연결
3. 서비스 이름을 통한 DNS 확인
4. 컨테이너 간 통신 확인
5. 호스트 포트 게시 여부 비교
6. 네트워크 분리 시 통신 범위 확인

### 5-2. 확인할 사항

**DNS 확인**

서비스 이름을 통해 다른 컨테이너의 IP를 확인할 수 있는가?

**내부 통신**

FastAPI에서 Redis로 연결할 수 있는가?

**외부 통신**

호스트에 공개한 서비스로 접근할 수 있는가?

**격리**

다른 네트워크에만 연결된 컨테이너는 접근할 수 없는가?

### 5-3. 보안 관점의 설계

가능하면 다음과 같은 원칙을 적용한다.

- 외부 공개가 필요한 서비스만 포트 게시
- 데이터베이스의 불필요한 외부 접근 제한
- 서비스별 네트워크 연결 범위 최소화
- 컨테이너에 불필요한 권한 부여 금지
- 서비스 간 인증 및 암호화 고려
- 네트워크 연결 및 접근 로그 점검

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. localhost 사용 오류

FastAPI에서 다음과 같이 Redis에 연결하려고 하면 문제가 발생할 수 있다.

```python
redis.Redis(host="localhost", port=6379)
```

FastAPI와 Redis가 다른 컨테이너에 있다면 `localhost`는 Redis 컨테이너를 의미하지 않는다.

Compose 네트워크에서는 다음과 같이 서비스 이름을 사용할 수 있다.

```python
redis.Redis(host="redis", port=6379)
```

### 6-2. EXPOSE와 ports의 차이

**Dockerfile**

```dockerfile
EXPOSE 8000
```

컨테이너 이미지가 사용하는 포트를 문서화한다.

**Docker Compose**

```yaml
ports:
  - "127.0.0.1:8000:8000"
```

컨테이너 포트를 호스트에 게시한다.

`EXPOSE`만으로 호스트의 외부 포트가 자동으로 열리는 것은 아니다.

### 6-3. 네트워크가 다르면 통신이 제한될 수 있다

서로 다른 사용자 정의 Bridge Network에 연결된 컨테이너는 기본적으로 직접 통신이 제한된다.

다만 포트 게시, 라우팅 및 네트워크 설정에 따라 다른 경로로 접근할 수 있는 경우가 있으므로 네트워크 분리만으로 완전한 접근 차단을 보장하지는 않는다.

### 6-4. Docker 네트워크는 인증을 대체하지 않는다

Redis나 MySQL이 내부 네트워크에만 존재하더라도 해당 네트워크에 접근할 수 있는 다른 컨테이너가 침해되면 위험할 수 있다.

따라서 서비스 자체의 인증 및 최소 권한 설정이 필요하다.

### 6-5. 0.0.0.0 포트 게시 주의

다음 명령어는 기본 설정에서 여러 호스트 네트워크 인터페이스에 포트를 게시할 수 있다.

```bash
docker run -p 8000:8000 myapp
```

로컬 개발에서만 사용하는 서비스라면 다음과 같이 제한하는 방법을 고려할 수 있다.

```bash
docker run -p 127.0.0.1:8000:8000 myapp
```

다만 Docker Engine 버전과 네트워크 설정에 따라 접근 제한의 구체적인 동작이 달라질 수 있으므로 실제 환경에서 확인해야 한다.

### 6-6. 컨테이너 IP는 변경될 수 있다

컨테이너를 재생성하면 IP 주소가 바뀔 수 있다.

따라서 컨테이너 IP 주소를 애플리케이션 코드에 고정하기보다 Docker DNS와 서비스 이름을 활용하는 것이 좋다.

### 6-7. Host Network 사용 주의

Host Network는 컨테이너가 호스트의 네트워크 네임스페이스를 사용하도록 구성하는 방식이다.

기본 Bridge Network와 격리 구조가 다르며, `-p`를 통한 포트 게시 설정이 일반적으로 적용되지 않는다.

특별한 이유가 없다면 기본적인 사용자 정의 Bridge Network부터 사용하는 것을 추천한다.

### 6-8. Docker Socket 접근 제한

Docker Socket은 Docker Daemon을 제어하는 인터페이스다.

컨테이너에 Docker Socket을 마운트하면 Docker 호스트를 제어할 수 있는 강력한 권한을 제공할 수 있다.

따라서 신뢰할 수 없는 컨테이너에 Docker Socket을 제공하지 않아야 한다.

---

## 7. 핵심 정리 (Summary)

- Docker Network는 컨테이너 간 통신과 외부 연결을 관리한다.
- Bridge는 같은 Docker 호스트에서 사용하는 대표적인 네트워크 드라이버다.
- 사용자 정의 Bridge Network에서는 컨테이너 이름을 통한 DNS 확인이 가능하다.
- Compose에서는 서비스 이름으로 다른 컨테이너에 접근할 수 있다.
- 컨테이너의 `localhost`는 일반적으로 컨테이너 자신을 가리킨다.
- `EXPOSE`와 실제 포트를 게시하는 `ports` 또는 `-p`는 다르다.
- 외부에서 접근할 필요가 없는 서비스의 포트는 게시하지 않는 것이 좋다.
- 네트워크 분리는 보안에 도움이 되지만 인증과 접근 제어를 대체하지 않는다.
- 컨테이너 IP는 변경될 수 있으므로 서비스 이름을 활용하는 것이 좋다.
- Docker Socket과 Host Network 사용은 보안상 주의가 필요하다.

---

## 8. 참고 자료 (References)

- [Docker Docs - Networking Overview](https://docs.docker.com/engine/network/)
- [Docker Docs - Network Drivers](https://docs.docker.com/engine/network/drivers/)
- [Docker Docs - Bridge Network Driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker Docs - Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)
- [Docker Docs - Port Publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Docker Docs - Network Create](https://docs.docker.com/reference/cli/docker/network/create/)

---
