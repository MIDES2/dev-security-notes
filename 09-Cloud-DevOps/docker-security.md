# Docker Security 및 컨테이너 보안 정리

> **한 줄 요약:** Docker Security는 컨테이너 이미지, 실행 권한, 네트워크, 비밀정보, 저장소 및 Docker Engine을 안전하게 구성하여 애플리케이션과 호스트 시스템의 보안 위험을 줄이는 활동이다.

## 1. 개념 (What)

### 1-1. Docker Security란?

Docker Security는 Docker를 활용한 애플리케이션의 개발·배포·운영 과정에서 발생할 수 있는 보안 위협을 예방하고 탐지하며 대응하기 위한 보안 활동이다.

Docker는 컨테이너를 이용해 애플리케이션 실행 환경을 분리할 수 있지만, 컨테이너를 사용한다는 이유만으로 시스템의 보안이 보장되지는 않는다.

대표적인 위험은 다음과 같다.

- 취약점이 포함된 Docker 이미지 사용
- 불필요한 Root 권한으로 컨테이너 실행
- Docker Socket 노출
- Dockerfile에 API 키와 비밀번호 하드코딩
- 불필요한 포트의 외부 공개
- 과도한 Linux Capability 부여
- 컨테이너에 호스트 파일 시스템 접근 권한 제공
- 오래된 이미지 및 애플리케이션 의존성 사용

Docker 보안은 이미지 생성부터 실제 컨테이너 실행, 운영 환경까지 전체 과정에서 적용해야 한다.

### 1-2. 주요 보안 용어

| 용어 | 의미 |
|---|---|
| Container Isolation | 컨테이너와 호스트 또는 다른 컨테이너 사이의 자원 분리 |
| Least Privilege | 필요한 최소한의 권한만 부여하는 원칙 |
| Root User | Linux에서 높은 권한을 가진 사용자 |
| Rootless Mode | Docker Daemon과 컨테이너를 비Root 사용자 기반으로 실행하는 방식 |
| Linux Capability | Root 권한을 세분화한 커널 권한 |
| Seccomp | 시스템 호출을 제한하는 Linux 보안 기능 |
| AppArmor | 프로세스의 파일·시스템 접근 등을 제한하는 보안 모듈 |
| SELinux | 보안 정책에 따라 접근을 통제하는 Linux 보안 모듈 |
| Docker Socket | Docker Daemon을 제어하기 위한 통신 인터페이스 |
| Image Scanning | 컨테이너 이미지의 알려진 취약점 등을 검사하는 작업 |
| CVE | 공개적으로 식별된 취약점에 부여하는 식별자 |
| SBOM | 소프트웨어 구성 요소 목록 |
| Supply Chain Security | 소프트웨어 개발·배포 과정의 공급망 보안 |

### 1-3. Docker 보안의 주요 영역

| 보안 영역 | 주요 관리 내용 |
|---|---|
| Image Security | 기반 이미지 선택, 취약점 검사, 업데이트 |
| Build Security | Dockerfile, 빌드 컨텍스트, 빌드 Secret 관리 |
| Runtime Security | 사용자 권한, Capability, 파일 시스템 제한 |
| Network Security | 포트 공개, 네트워크 분리, 서비스 인증 |
| Data Security | Volume 접근 권한, 비밀정보, 백업 |
| Engine Security | Docker Daemon과 Socket 접근 제어 |
| Supply Chain Security | 이미지 출처, 의존성, SBOM, 무결성 검증 |

---

## 2. 사용하는 이유 (Why)

### 2-1. 취약한 이미지로 인한 위험

Docker 이미지는 운영체제 패키지와 애플리케이션 라이브러리를 포함할 수 있다.

이미지에 알려진 취약점이 존재한다면 이를 이용한 공격에 노출될 가능성이 있다.

따라서 신뢰할 수 있는 이미지를 선택하고 정기적으로 취약점을 검사해야 한다.

### 2-2. 높은 실행 권한의 위험

컨테이너 내부의 애플리케이션이 Root 권한으로 실행되면 침해 사고 발생 시 공격자가 사용할 수 있는 권한이 커질 수 있다.

Docker의 격리 기능이 존재하더라도 불필요한 권한을 제거하는 것이 좋다.

### 2-3. Docker Engine 침해 위험

Docker Daemon은 이미지, 컨테이너, Volume 등 중요한 리소스를 관리한다.

공격자가 Docker Socket에 접근할 수 있다면 Docker API를 통해 높은 권한의 작업을 수행할 수 있다.

따라서 Docker Socket에 대한 접근은 엄격하게 제한해야 한다.

### 2-4. 민감정보 노출 방지

Dockerfile이나 이미지에 인증정보를 포함하면 이미지가 공유되는 과정에서 Secret이 노출될 수 있다.

비밀정보는 코드와 이미지에 직접 포함하기보다 별도의 안전한 전달 및 관리 방식을 사용해야 한다.

### 2-5. 컨테이너 침해 시 피해 범위 제한

최소 권한 실행, 네트워크 분리, 파일 시스템 보호, 자원 제한 등을 적용하면 일부 공격의 수행 가능성과 피해 범위를 줄일 수 있다.

단, 이러한 통제는 취약점을 완전히 제거하는 것이 아니며 여러 보안 통제를 함께 사용해야 한다.

---

## 3. 동작 원리 (How)

### 3-1. Docker 보안 적용 흐름

```text
애플리케이션 소스코드
         ↓
의존성 및 Secret 검사
         ↓
Dockerfile 보안 설정
         ↓
신뢰할 수 있는 기반 이미지 선택
         ↓
Docker Image Build
         ↓
이미지 취약점 검사
         ↓
이미지 저장 및 배포
         ↓
컨테이너 실행
         ↓
사용자·권한·네트워크 제한
         ↓
로그 및 실행 상태 모니터링
         ↓
업데이트 및 사고 대응
```

Docker 보안은 이미지 빌드 단계와 컨테이너 실행 단계를 모두 고려해야 한다.

### 3-2. 컨테이너 격리

Linux 환경에서 컨테이너는 주로 다음 기술을 활용해 실행 환경을 분리한다.

**Namespaces**

프로세스, 네트워크, 파일 시스템 마운트 등 시스템 자원의 가시성을 분리한다.

**cgroups**

CPU, 메모리 등 시스템 자원의 사용량을 제한하거나 관리한다.

**Capabilities**

프로세스에 필요한 Linux 권한을 세분화해 부여하거나 제거한다.

**Seccomp**

프로세스가 실행할 수 있는 시스템 호출을 제한한다.

**AppArmor / SELinux**

보안 정책에 따라 파일, 프로세스, 시스템 자원에 대한 접근을 제한할 수 있다.

이러한 기능을 조합하면 컨테이너의 공격 표면을 줄일 수 있다.

### 3-3. Rootless Mode

Rootless Mode는 Docker Daemon과 컨테이너를 비Root 사용자 기반으로 실행하는 방식이다.

이는 컨테이너 내부 애플리케이션에 단순히 `USER`를 지정하는 것과 다르다.

| 구분 | 비Root 컨테이너 실행 | Docker Rootless Mode |
|---|---|---|
| 주요 대상 | 컨테이너 프로세스 | Docker Daemon과 컨테이너 |
| 설정 예시 | Dockerfile의 `USER` | Docker Engine의 Rootless 구성 |
| 주요 목적 | 애플리케이션 권한 최소화 | Daemon 및 Runtime의 Root 권한 의존성 감소 |
| 고려사항 | 파일 권한과 실행 계정 | 네트워크, 스토리지, 운영환경 호환성 |

Rootless Mode를 사용해도 모든 취약점이나 격리 위험이 사라지는 것은 아니다.

---

## 4. 사용 방법 (Usage)

### 4-1. 신뢰할 수 있는 기반 이미지 사용

학습용 FastAPI 이미지:

```dockerfile
FROM python:3.12-slim
```

기반 이미지를 선택할 때는 다음 요소를 확인한다.

- 이미지 제공자
- 유지보수 상태
- Python 등 런타임 버전
- 운영체제 패키지
- 알려진 취약점
- 업데이트 주기

`latest` 태그가 항상 안전하거나 안정적이라는 의미는 아니다.

운영 환경에서는 버전 및 이미지 Digest 고정을 고려할 수 있다.

### 4-2. Dockerfile에서 비Root 사용자 사용

**Dockerfile**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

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

**주요 보안 설정**

- `USER appuser`: 애플리케이션을 비Root 사용자로 실행
- `PYTHONDONTWRITEBYTECODE=1`: Python 바이트코드 파일 생성 방지
- `--no-cache-dir`: 이미지에 불필요한 pip 다운로드 캐시를 남기지 않도록 설정
- 필요한 소스코드만 `COPY`하여 이미지에 포함할 파일을 제한

비Root 사용자 실행은 일반적인 권한 최소화 방법이지만, 모든 애플리케이션에 동일한 UID나 파일 권한 구성을 적용할 수 있는 것은 아니다.

### 4-3. .dockerignore 설정

```dockerignore
.git/
.venv/
.env
.env.*
__pycache__/
**/__pycache__/
.pytest_cache/
*.log
*.pem
*.key
```

`.dockerignore`는 빌드 컨텍스트에서 불필요한 파일을 제외한다.

특히 `.env`, 개인키 등 민감정보가 실수로 이미지에 포함될 위험을 줄이는 데 도움이 된다.

단, `.dockerignore`만으로 모든 Secret 유출을 방지할 수는 없다.

### 4-4. 컨테이너 실행 권한 제한

아래는 앞의 FastAPI 이미지를 빌드해 `fastapi-secure:1.0`이라는 이름으로 저장한 경우의 예시다.

**Windows PowerShell**

```powershell
docker run -d `
  --name secure-api `
  --read-only `
  --tmpfs /tmp:rw,noexec,nosuid,size=64m `
  --cap-drop ALL `
  --security-opt no-new-privileges:true `
  --pids-limit 128 `
  --memory 512m `
  -p 127.0.0.1:8000:8000 `
  fastapi-secure:1.0
```

**옵션 설명**

| 옵션 | 역할 |
|---|---|
| `--read-only` | 컨테이너 루트 파일 시스템 쓰기 제한 |
| `--tmpfs /tmp` | 필요한 임시 쓰기 공간 제공 |
| `--cap-drop ALL` | 기본 Linux Capability 제거 |
| `no-new-privileges` | 실행 과정에서 추가 권한 획득 제한 |
| `--pids-limit` | 생성 가능한 프로세스 수 제한 |
| `--memory` | 컨테이너 메모리 사용량 제한 |
| `-p 127.0.0.1:8000:8000` | 호스트 루프백 주소에만 포트 게시 |

이 설정은 보안 옵션을 이해하기 위한 실습 예시다.

애플리케이션이 파일 시스템 쓰기나 특정 Capability를 필요로 한다면 해당 설정으로 실행에 실패할 수 있다.

실제 프로젝트에서는 필요한 권한을 분석해 조정해야 한다.

### 4-5. 컨테이너 사용자 확인

실행 중인 컨테이너의 사용자 정보를 확인한다.

```powershell
docker exec secure-api id
```

예상되는 출력 예시:

```text
uid=10001(appuser) gid=10001(appuser)
```

실제 그룹 ID와 이름은 이미지의 사용자 생성 설정에 따라 달라질 수 있다.

### 4-6. Docker Socket 접근 제한

Linux 환경에서 Docker Socket의 대표적인 경로는 다음과 같다.

```text
/var/run/docker.sock
```

다음과 같은 설정은 특별한 이유 없이 사용하지 않아야 한다.

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
```

컨테이너에 Docker Socket을 연결하면 Docker Daemon을 제어하는 강력한 권한을 제공할 수 있다.

따라서 일반 애플리케이션 컨테이너에 Docker Socket을 마운트하지 않는 것을 기본 원칙으로 삼는 것이 좋다.

원격 Docker Engine에 연결할 때도 인증과 암호화가 적용된 SSH 또는 TLS 기반 연결을 검토해야 한다.

### 4-7. 이미지 취약점 검사

Docker Scout를 사용할 수 있는 환경에서는 다음과 같은 명령어로 이미지의 취약점을 분석할 수 있다.

```powershell
docker scout cves fastapi-secure:1.0
```

Docker Scout는 이미지의 구성 요소와 알려진 취약점 정보를 분석하는 기능을 제공한다.

실행 가능 여부는 Docker Scout 설치 상태, 계정 및 사용 환경에 따라 달라질 수 있다.

취약점이 발견되면 다음 사항을 확인한다.

- CVE 식별자
- 취약한 패키지
- 영향받는 버전
- 수정 버전 존재 여부
- 실제 사용 환경에서의 노출 가능성
- 업데이트에 따른 호환성

취약점 스캔 결과가 없더라도 해당 이미지가 완전히 안전하다는 의미는 아니다.

### 4-8. 빌드 Secret 관리

Dockerfile에서 인증정보를 직접 작성하는 방식은 피해야 한다.

잘못된 예시:

```dockerfile
ARG API_KEY
ENV API_KEY=$API_KEY
```

빌드 인자나 환경변수로 비밀정보를 전달하면 이미지 이력 또는 메타데이터 등에 노출될 위험이 있다.

빌드 과정에서 반드시 Secret이 필요한 경우에는 BuildKit Secret Mount를 사용할 수 있다.

**학습용 예시**

```dockerfile
# syntax=docker/dockerfile:1

FROM alpine:3.22

RUN --mount=type=secret,id=build_token \
    test -s /run/secrets/build_token
```

호스트에서 실행:

```powershell
docker build `
  --secret id=build_token,env=BUILD_TOKEN `
  -t secret-build-demo .
```

위 예시는 `BUILD_TOKEN` 환경변수가 설정된 환경에서 빌드 단계에 일시적으로 Secret을 제공하는 구조를 보여준다.

Secret Mount는 해당 빌드 단계에 Secret을 제공하며, 일반적인 `ARG`나 `ENV`보다 빌드 인증정보 관리에 적합하다.

다만 빌드 스크립트가 Secret을 다른 파일로 복사하거나 외부로 전송하면 유출될 수 있으므로 빌드 명령도 신뢰할 수 있어야 한다.

### 4-9. 네트워크 노출 최소화

외부에 공개할 필요가 없는 Redis, MySQL 등의 서비스는 불필요하게 포트를 게시하지 않는다.

예를 들어 다음 Compose 구성은 Redis를 내부 서비스로 사용한다.

```yaml
services:
  api:
    build: .
    ports:
      - "127.0.0.1:8000:8000"
    environment:
      REDIS_HOST: redis

  redis:
    image: redis:7-alpine
```

이 설정에서는 Redis 포트를 호스트에 게시하지 않는다.

다만 같은 네트워크에서 접근 가능한 컨테이너를 신뢰할 수 있다는 의미는 아니므로 실제 운영에서는 인증과 접근 제어를 함께 적용해야 한다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI 보안 설정 검증

다음은 FastAPI 애플리케이션을 Docker로 실행하는 학습용 프로젝트를 가정한다.

```text
secure-fastapi/
├── Dockerfile
├── .dockerignore
├── compose.yaml
├── requirements.txt
├── app/
│   ├── __init__.py
│   └── main.py
└── tests/
    └── test_main.py
```

### 5-1. 실습 목표

1. 신뢰할 수 있는 기반 이미지 선택
2. 비Root 사용자로 애플리케이션 실행
3. `.dockerignore`로 불필요한 파일 제외
4. 이미지 빌드
5. 컨테이너 실행 권한 제한
6. 이미지 취약점 분석
7. API 정상 작동 여부 확인
8. 보안 설정 적용 전후 비교

### 5-2. 검증 항목

| 구분 | 검증 방법 |
|---|---|
| 실행 사용자 | `docker exec secure-api id` |
| Root 파일 시스템 | `docker inspect` |
| Capability | `docker inspect` |
| 메모리 제한 | `docker inspect` |
| 이미지 취약점 | Docker Scout 등 |
| 외부 포트 | `docker ps`, `docker port` |
| 애플리케이션 동작 | `/health` 요청 |
| 비밀정보 | Dockerfile 및 빌드 설정 검토 |

### 5-3. 보안 설정 비교

| 항목 | 기본적인 구성 | 보안을 고려한 구성 |
|---|---|---|
| 실행 사용자 | 이미지 기본 사용자 | 비Root 사용자 |
| 파일 시스템 | 쓰기 가능 | 필요한 부분만 쓰기 허용 |
| Capability | 기본 설정 사용 | 필요 없는 권한 제거 |
| 포트 공개 | 기본 주소에 게시 | 필요한 주소와 포트만 게시 |
| 이미지 관리 | 임의의 태그 사용 | 출처 검토, 버전 관리, 스캔 |
| Secret | 소스코드나 이미지에 포함 | 별도 Secret 관리 체계 |
| 모니터링 | 로그 확인 부족 | 로그, 상태, 이상행위 점검 |

위 표는 권장 설계 방향을 비교한 것이며 모든 환경에서 동일한 설정이 적합하다는 의미는 아니다.

### 5-4. EDR과 컨테이너 보안의 관계

컨테이너 보안도 실행 중인 프로세스와 시스템 활동을 모니터링하는 기술과 연관된다.

예를 들어 컨테이너에서 다음과 같은 이벤트를 조사할 수 있다.

- 예상하지 못한 프로세스 실행
- 의심스러운 외부 네트워크 연결
- 중요한 설정 파일 수정 시도
- 비정상적인 권한 획득 시도
- 허용되지 않은 실행 파일 사용

컨테이너 실행 환경에 따라 일반적인 엔드포인트 EDR 외에 컨테이너 전용 Runtime Security 도구나 클라우드 워크로드 보호 기술을 사용할 수 있다.

실제 탐지 가능 범위는 센서와 플랫폼의 지원 기능에 따라 달라진다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. 비Root 사용자 실행만으로 완전한 격리는 불가능하다

컨테이너의 `USER`를 비Root로 설정해도 Docker Socket, 과도한 호스트 마운트, 커널 취약점 등 다른 공격 경로가 존재할 수 있다.

따라서 여러 보안 설정을 함께 적용해야 한다.

### 6-2. privileged 옵션 사용 주의

다음 옵션은 일반 애플리케이션에서 피하는 것이 좋다.

```bash
docker run --privileged ...
```

`--privileged`는 컨테이너에 매우 광범위한 권한을 제공해 보안 격리를 약화시킨다.

특별한 목적이 있는 경우에도 권한 필요성을 검토해야 한다.

### 6-3. Docker Socket 접근 위험

Docker Socket에 접근할 수 있는 사용자는 Docker Daemon을 통해 호스트 리소스에 높은 수준의 영향을 줄 수 있다.

따라서 컨테이너에 Docker Socket을 연결하거나 신뢰할 수 없는 사용자에게 Docker 제어 권한을 부여하지 않도록 주의해야 한다.

### 6-4. 이미지 스캔 결과의 한계

이미지 취약점 스캔은 알려진 취약점 정보를 기반으로 한다.

다음 문제는 자동 스캔만으로 완전히 발견되지 않을 수 있다.

- 애플리케이션의 인증 오류
- 잘못된 권한 검증
- 비즈니스 로직 취약점
- 새롭게 발견된 취약점
- 런타임 설정 문제

따라서 정적 분석, 동적 테스트, 코드 리뷰와 함께 활용해야 한다.

### 6-5. Read-only 파일 시스템 관련 오류

`--read-only`를 사용하면 애플리케이션이 임시 파일이나 로그를 작성하지 못할 수 있다.

이 경우 필요한 경로에만 쓰기 가능한 tmpfs 또는 Volume을 연결하는 방식을 고려한다.

전체 파일 시스템의 쓰기 제한을 무조건 해제하기보다 실제로 쓰기가 필요한 경로를 확인하는 것이 좋다.

### 6-6. Capability 제거에 따른 기능 제한

`--cap-drop ALL`을 사용하면 애플리케이션이 필요로 하는 일부 시스템 작업이 실패할 수 있다.

필요한 Capability를 확인한 후 최소한의 권한만 추가하는 것이 좋다.

### 6-7. Docker Engine 및 이미지 업데이트

Docker Engine, 기반 이미지, 애플리케이션 패키지는 지속적으로 보안 업데이트가 제공될 수 있다.

따라서 정기적인 버전 확인과 취약점 관리가 필요하다.

단, 무조건 최신 버전으로 변경하기보다 호환성과 테스트 결과를 함께 확인해야 한다.

### 6-8. 컨테이너 네트워크 격리의 한계

Docker 네트워크를 분리하더라도 애플리케이션의 인증·인가, 네트워크 정책, 호스트 방화벽 등이 적절하지 않으면 위험이 남을 수 있다.

따라서 서비스 간 접근 제어를 함께 구성해야 한다.

### 6-9. 로그와 민감정보

컨테이너 로그에는 API 키, 인증 토큰, 개인정보 등이 포함되지 않도록 해야 한다.

로그 접근 권한과 보존 기간을 관리하고 필요한 경우 마스킹이나 필터링을 적용한다.

### 6-10. 보안 옵션은 실행 환경에 따라 다를 수 있다

Docker Engine, Docker Desktop, Linux, Windows 컨테이너는 지원하는 격리 기능과 설정이 다를 수 있다.

특히 Seccomp, Linux Capability, Rootless Mode는 Linux 기반 Docker Engine의 보안 기능과 연관되어 있으므로 실제 환경의 지원 여부를 확인해야 한다.

---

## 7. 핵심 정리 (Summary)

- Docker를 사용한다고 자동으로 안전한 실행 환경이 보장되는 것은 아니다.
- 이미지 생성, 배포, 실행, 운영까지 전체 과정에서 보안을 고려해야 한다.
- 신뢰할 수 있는 기반 이미지와 검증된 의존성을 사용해야 한다.
- 컨테이너는 가능하면 비Root 사용자로 실행한다.
- Rootless Mode와 Dockerfile의 `USER` 설정은 서로 다른 기능이다.
- 불필요한 Capability와 실행 권한을 제거해야 한다.
- Docker Socket에 대한 접근 권한을 엄격히 제한해야 한다.
- Secret을 Dockerfile과 이미지에 직접 포함하지 않아야 한다.
- Docker Scout 등의 도구로 알려진 이미지 취약점을 확인할 수 있다.
- 네트워크 공개 범위를 최소화하고 서비스 인증을 적용해야 한다.
- Read-only 파일 시스템과 자원 제한으로 일부 위험을 줄일 수 있다.
- 컨테이너 보안은 이미지 검사, 실행 보안, 모니터링을 함께 적용해야 한다.

---

## 8. 참고 자료 (References)

- [Docker Docs - Docker Engine Security](https://docs.docker.com/engine/security/)
- [Docker Docs - Rootless Mode](https://docs.docker.com/engine/security/rootless/)
- [Docker Docs - Protect the Docker Daemon Socket](https://docs.docker.com/engine/security/protect-access/)
- [Docker Docs - Seccomp Security Profiles](https://docs.docker.com/engine/security/seccomp/)
- [Docker Docs - Build Best Practices](https://docs.docker.com/build/building/best-practices/)
- [Docker Docs - Build Secrets](https://docs.docker.com/build/building/secrets/)
- [Docker Docs - Docker Scout](https://docs.docker.com/scout/)
- [Docker Docs - Port Publishing](https://docs.docker.com/engine/network/port-publishing/)

---
