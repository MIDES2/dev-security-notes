# Docker Volume 및 데이터 영속성 정리

> **한 줄 요약:** Docker Volume은 컨테이너의 생명주기와 별도로 데이터를 저장하고 관리할 수 있도록 지원하는 Docker의 저장소 기능이다.

## 1. 개념 (What)

### 1-1. Docker Volume이란?

Docker Volume은 컨테이너에서 사용하는 데이터를 Docker가 관리하는 저장 공간에 보관할 수 있도록 지원하는 기능이다.

일반적으로 컨테이너 내부의 쓰기 계층에 저장된 데이터는 해당 컨테이너를 삭제하면 함께 사라진다.

하지만 데이터베이스나 파일 저장 서비스에서는 컨테이너가 삭제되거나 재생성되어도 데이터를 유지해야 하는 경우가 많다.

Docker Volume을 사용하면 이러한 데이터를 컨테이너의 쓰기 계층과 분리해서 관리할 수 있다.

대표적인 활용 사례는 다음과 같다.

- MySQL, PostgreSQL 데이터 저장
- Redis의 영속 데이터 저장
- 애플리케이션 업로드 파일 보관
- 컨테이너 재생성 후 데이터 유지
- 컨테이너 간 데이터 공유

### 1-2. 주요 용어

| 용어 | 의미 |
|---|---|
| Volume | Docker가 관리하는 영속 저장소 |
| Named Volume | 사용자가 이름을 지정한 Volume |
| Anonymous Volume | 명시적인 이름 없이 생성된 Volume |
| Bind Mount | 호스트의 특정 파일·디렉터리를 컨테이너에 연결 |
| tmpfs Mount | Linux에서 메모리 기반 임시 파일 시스템을 연결하는 방식 |
| Mount Point | 컨테이너 내부에서 저장소가 연결되는 경로 |
| Writable Layer | 컨테이너에서 파일 변경 사항을 기록하는 계층 |
| Persistence | 컨테이너가 재생성되어도 데이터를 유지하는 성질 |

### 1-3. 컨테이너 쓰기 계층과 Volume의 차이

**컨테이너 쓰기 계층**

컨테이너가 실행되는 동안 생성하거나 변경한 파일을 저장한다.

해당 컨테이너를 제거하면 쓰기 계층도 제거된다.

**Docker Volume**

컨테이너와 별도로 관리되므로 컨테이너가 제거되어도 Volume을 삭제하지 않았다면 데이터가 남을 수 있다.

```text
Docker Container A
       │
       │ /data
       ▼
   Named Volume
       ▲
       │ /data
Docker Container B
```

두 컨테이너가 같은 Volume을 연결하는 것도 가능하지만, 동일한 데이터에 동시에 접근할 때는 애플리케이션의 동시성 처리와 데이터 무결성을 고려해야 한다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 컨테이너 삭제 후 데이터 손실 방지

데이터베이스 컨테이너를 실행했다고 가정한다.

```text
MySQL Container
       ↓
데이터 저장
       ↓
컨테이너 삭제
       ↓
컨테이너 쓰기 계층의 데이터 삭제
```

데이터가 컨테이너 쓰기 계층에만 존재한다면 컨테이너 삭제 시 해당 데이터가 사라진다.

Volume을 사용하면 데이터를 별도로 유지할 수 있다.

### 2-2. 애플리케이션과 데이터 분리

컨테이너는 교체하거나 재생성할 수 있는 실행 단위로 사용하는 것이 일반적이다.

따라서 애플리케이션 실행 환경과 지속적으로 보관해야 하는 데이터를 분리하는 것이 유리하다.

### 2-3. 여러 컨테이너에서 데이터 사용

같은 Volume을 여러 컨테이너에 연결할 수 있다.

예를 들어 한 컨테이너에서 생성한 파일을 다른 컨테이너에서 읽는 구조를 구성할 수 있다.

단, 데이터베이스 파일처럼 여러 프로세스가 동시에 쓰면 안 되는 데이터는 공유 방식을 신중하게 설계해야 한다.

### 2-4. 개발 환경의 데이터 유지

개발 중 컨테이너를 다시 빌드하거나 실행해도 기존 테스트 데이터를 유지하고 싶을 수 있다.

Named Volume을 사용하면 서비스 실행 환경을 변경하면서 데이터를 별도로 관리할 수 있다.

---

## 3. 동작 원리 (How)

### 3-1. Docker Volume의 기본 구조

```text
Docker Host
    │
    ├── Docker Engine
    │      │
    │      └── Named Volume
    │              │
    │              ▼
    │         Persistent Data
    │
    └── Container
           │
           └── /data
                │
                └── Volume Mount
```

Docker Engine은 Volume의 생성, 연결, 조회 및 삭제를 관리한다.

기본 Local Volume 드라이버의 데이터는 Docker Engine이 관리하는 호스트 저장 공간에 보관된다.

Windows Docker Desktop에서는 이러한 저장 공간이 Linux VM 또는 WSL 2 환경 안에 존재할 수 있다.

### 3-2. Volume 연결 과정

```text
docker volume create
         ↓
Named Volume 생성
         ↓
docker run --mount
         ↓
Volume을 컨테이너 경로에 연결
         ↓
애플리케이션이 파일 생성
         ↓
Volume에 데이터 저장
         ↓
컨테이너 삭제
         ↓
Volume은 별도로 유지
         ↓
새 컨테이너에 다시 연결
```

Volume이 유지되어야 하는 경우에는 `docker volume rm`, `docker compose down -v` 같은 삭제 작업을 주의해야 한다.

### 3-3. Named Volume과 Bind Mount 비교

| 구분 | Named Volume | Bind Mount |
|---|---|---|
| 저장 위치 | Docker가 관리 | 사용자가 지정한 호스트 경로 |
| 관리 주체 | Docker Engine | 호스트 파일 시스템 |
| 대표 용도 | DB 데이터, 영속 데이터 | 소스코드, 개발 설정 파일 |
| 경로 이식성 | Docker가 관리해 상대적으로 편리 | 호스트 경로에 의존 |
| 접근 관리 | Docker와 호스트 권한에 의존 | 호스트 파일 권한에 의존 |

**Named Volume**

```text
my-data → /data
```

**Bind Mount**

```text
C:\project\app → /app
```

두 방식 모두 파일을 영속적으로 저장할 수 있지만 관리 방식과 사용 목적에 차이가 있다.

### 3-4. tmpfs Mount

tmpfs는 Linux 컨테이너에서 메모리 기반 임시 파일 시스템을 연결할 때 사용할 수 있다.

컨테이너가 중지되면 tmpfs에 저장된 데이터는 유지되지 않는다.

임시 데이터 저장에 활용할 수 있지만 메모리 사용량과 스왑 등 환경별 특성을 고려해야 한다.

---

## 4. 사용 방법 (Usage)

### 4-1. Volume 생성

Windows PowerShell:

```powershell
docker volume create study-data
```

이 명령어는 `study-data`라는 Named Volume을 생성한다.

### 4-2. Volume 목록 확인

```powershell
docker volume ls
```

### 4-3. Volume 상세 정보 확인

```powershell
docker volume inspect study-data
```

Volume 이름, 드라이버, 마운트 경로 등의 정보를 확인할 수 있다.

### 4-4. Volume을 연결해 컨테이너 실행

```powershell
docker run --rm `
  --mount type=volume,source=study-data,target=/data `
  alpine:3.22 `
  sh -c "echo Docker-Volume-Test > /data/message.txt"
```

**명령어 설명**

- `--rm`: 종료 후 컨테이너 자동 제거
- `type=volume`: Volume 방식 사용
- `source=study-data`: 연결할 Named Volume
- `target=/data`: 컨테이너 내부 연결 경로
- `alpine:3.22`: 실습에 사용할 기반 이미지

이 명령어는 Volume 내부에 `message.txt`를 생성한다.

### 4-5. 새 컨테이너에서 데이터 확인

```powershell
docker run --rm `
  --mount type=volume,source=study-data,target=/data `
  alpine:3.22 `
  cat /data/message.txt
```

정상적으로 저장되었다면 다음 문자열을 확인할 수 있다.

```text
Docker-Volume-Test
```

첫 번째 컨테이너는 이미 제거되었지만 Volume이 유지되었기 때문에 두 번째 컨테이너에서도 데이터를 확인할 수 있는 것이다.

### 4-6. 읽기 전용 연결

```powershell
docker run --rm `
  --mount type=volume,source=study-data,target=/data,readonly `
  alpine:3.22 `
  cat /data/message.txt
```

`readonly`를 지정하면 해당 마운트에서 쓰기 작업을 제한할 수 있다.

### 4-7. Bind Mount 사용

현재 프로젝트 디렉터리를 컨테이너의 `/app`에 읽기 전용으로 연결하는 예시:

```powershell
docker run --rm `
  --mount "type=bind,source=$((Get-Location).Path),target=/app,readonly" `
  alpine:3.22 `
  ls /app
```

이 방식은 로컬 소스코드나 설정 파일을 컨테이너에서 확인할 때 활용할 수 있다.

Docker Desktop의 파일 공유 설정과 호스트 경로 접근 권한에 따라 실행 결과는 달라질 수 있다.

### 4-8. Docker Compose에서 Volume 사용

**compose.yaml**

```yaml
services:
  redis:
    image: redis:7-alpine

    command:
      - redis-server
      - --appendonly
      - "yes"

    volumes:
      - redis-data:/data

volumes:
  redis-data:
```

이 설정은 Redis 컨테이너의 `/data` 경로에 Named Volume을 연결한다.

Redis의 AOF(Append Only File)는 데이터 변경 명령을 로그 형태로 기록하는 영속성 기능이다.

AOF를 사용하더라도 모든 장애 상황에서 데이터 손실이 발생하지 않는다고 보장할 수는 없다.

### 4-9. Compose 실행

```powershell
docker compose up -d
```

Volume 확인:

```powershell
docker volume ls
```

Compose는 일반적으로 프로젝트 이름을 포함해 Volume 이름을 생성한다.

예를 들어 `myproject_redis-data`와 같은 이름이 만들어질 수 있다.

### 4-10. Volume 삭제

```powershell
docker volume rm study-data
```

사용 중인 Volume은 즉시 삭제할 수 없을 수 있다.

사용하지 않는 Volume을 정리하려면 다음 명령어를 사용할 수 있다.

```powershell
docker volume prune
```

**주의:** 이 명령어는 현재 사용되지 않는 Volume을 삭제하므로 데이터가 필요한지 확인해야 한다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI + Redis

```text
Client
   ↓
FastAPI Container
   ↓
Redis Container
   ↓
Named Volume
(redis-data)
```

### 5-1. 실습 목표

1. Redis 컨테이너 실행
2. Redis에 데이터 저장
3. 컨테이너 제거
4. Volume 유지
5. Redis 컨테이너 재생성
6. 데이터 유지 여부 확인

### 5-2. Redis 데이터 생성

앞서 작성한 Docker Compose 실습의 Redis 서비스를 실행한 상태에서 다음 명령어를 사용한다.

```powershell
docker compose exec redis redis-cli SET study:key hello
```

데이터 확인:

```powershell
docker compose exec redis redis-cli GET study:key
```

### 5-3. 컨테이너 재생성

```powershell
docker compose down
docker compose up -d
```

다시 데이터 확인:

```powershell
docker compose exec redis redis-cli GET study:key
```

이 실습에서는 같은 Named Volume을 사용하고, Redis가 정상적으로 데이터를 영속 저장했다면 기존 값을 확인할 수 있다.

### 5-4. 검증 항목

| 항목 | 확인 방법 |
|---|---|
| Volume 생성 | `docker volume ls` |
| 데이터 저장 | Redis SET/GET |
| 컨테이너 제거 | `docker compose down` |
| 데이터 유지 | 재실행 후 GET |
| Volume 연결 | `docker volume inspect` |
| 삭제 영향 | 테스트 Volume으로 별도 확인 |

### 5-5. Volume과 백업의 차이

Volume을 사용한다고 자동으로 백업이 생성되는 것은 아니다.

Volume 자체가 삭제되거나 호스트 저장소가 손상되면 데이터를 잃을 수 있다.

따라서 운영 환경에서는 다음 사항이 필요할 수 있다.

- 정기 백업
- 외부 저장소에 백업 보관
- 백업 파일 암호화
- 백업 접근 권한 관리
- 복구 테스트

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. docker compose down과 down -v의 차이

```powershell
docker compose down
```

일반적으로 컨테이너와 프로젝트 네트워크를 제거하지만 Named Volume은 유지한다.

```powershell
docker compose down -v
```

Compose 파일에 선언된 Named Volume과 연결된 익명 Volume 등을 삭제할 수 있다.

실제 데이터가 저장된 Volume에 사용하면 데이터 손실이 발생할 수 있다.

### 6-2. Volume이 있다고 데이터가 무조건 안전한 것은 아니다

다음 문제가 발생할 수 있다.

- Volume의 실수로 인한 삭제
- 저장 장치 고장
- 데이터 손상
- 애플리케이션의 잘못된 데이터 수정
- 악성코드나 침해 사고

Volume은 데이터 영속성을 지원하지만 백업 및 복구 체계를 대체하지 않는다.

### 6-3. Bind Mount는 호스트 파일에 직접 영향을 줄 수 있다

쓰기 가능한 Bind Mount를 사용하면 컨테이너의 변경 사항이 호스트 파일에 반영될 수 있다.

따라서 필요에 따라 읽기 전용 옵션을 적용하는 것이 좋다.

### 6-4. Volume 권한 문제

컨테이너에서 사용하는 UID/GID와 Volume 파일의 소유권이 맞지 않으면 파일 쓰기 오류가 발생할 수 있다.

이 경우 컨테이너 사용자 권한과 마운트된 파일의 소유권을 확인해야 한다.

### 6-5. 저장 데이터 암호화

Volume에 저장된 데이터가 기본적으로 모두 암호화되는 것은 아니다.

민감정보를 저장한다면 호스트 디스크 암호화, 애플리케이션 암호화, 접근 제어 등을 검토해야 한다.

### 6-6. 동일한 Volume의 동시 사용

여러 컨테이너가 동일한 Volume을 연결할 수 있지만 데이터베이스 파일을 여러 프로세스가 임의로 동시에 수정하면 손상 가능성이 있다.

서비스가 제공하는 데이터 공유 및 동시 접근 방식을 따라야 한다.

### 6-7. 볼륨 마운트 시 기존 파일이 가려질 수 있다

컨테이너 내부에 기존 파일이 존재하는 경로에 Volume을 연결하면 해당 경로의 파일이 마운트된 저장소에 의해 가려질 수 있다.

빈 Volume의 초기 연결에서는 Docker가 기존 파일을 복사하는 경우도 있으므로 마운트 동작을 이해해야 한다.

---

## 7. 핵심 정리 (Summary)

- Docker Volume은 컨테이너와 별도로 데이터를 관리하는 기능이다.
- 컨테이너 쓰기 계층과 Volume은 데이터 생명주기가 다르다.
- Named Volume은 Docker가 저장 위치를 관리한다.
- Bind Mount는 호스트의 지정된 경로를 컨테이너에 연결한다.
- tmpfs는 메모리 기반 임시 파일 시스템이다.
- 데이터베이스처럼 지속적으로 데이터를 저장해야 하는 서비스에서 Volume이 중요하다.
- `docker compose down`과 `down -v`는 Volume 삭제 여부가 다르다.
- Volume을 사용한다고 자동으로 백업되거나 암호화되는 것은 아니다.
- 데이터 손실에 대비하려면 백업과 복구 테스트가 필요하다.

---

## 8. 참고 자료 (References)

- [Docker Docs - Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker Docs - Bind Mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Docker Docs - Storage](https://docs.docker.com/engine/storage/)
- [Docker Docs - Volumes in Compose](https://docs.docker.com/reference/compose-file/volumes/)
- [Docker Docs - Compose Down](https://docs.docker.com/reference/cli/docker/compose/down)

---

**분류:** Docker / Storage / Volume / DevOps / Data Persistence

**학습일:** YYYY-MM-DD

**최종 수정일:** YYYY-MM-DD