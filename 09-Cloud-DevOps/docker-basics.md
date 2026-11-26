# Docker 기본 개념 및 명령어 정리

> **한 줄 요약:** Docker는 애플리케이션과 실행에 필요한 구성 요소를 이미지로 패키징하고, 이를 컨테이너라는 격리된 환경에서 실행·관리할 수 있도록 지원하는 컨테이너 플랫폼이다.

## 1. 개념 (What)

### 1-1. Docker란?

Docker는 애플리케이션을 컨테이너 형태로 패키징하고 실행할 수 있도록 지원하는 플랫폼이다.

개발 환경과 배포 환경의 차이를 줄이고, 여러 애플리케이션을 독립적인 실행 환경에서 관리하는 데 활용할 수 있다.

대표적인 활용 사례는 다음과 같다.

- 백엔드 API 서버 실행
- 데이터베이스 및 Redis 실행
- 개발 환경 구성
- CI/CD 테스트 환경 구성
- 클라우드 서버 배포
- 격리된 테스트 환경 구성

Docker는 컨테이너를 이용하지만 컨테이너 기술 자체와 완전히 동일한 개념은 아니다.

### 1-2. 주요 용어

| 용어 | 의미 |
|---|---|
| Docker Engine | 컨테이너 생성·실행·관리 기능을 제공하는 소프트웨어 |
| Docker Client | `docker` 명령어를 사용해 Engine과 통신하는 도구 |
| Docker Daemon | 이미지와 컨테이너 등 Docker 리소스를 관리하는 서버 프로세스 |
| Docker Image | 컨테이너 생성에 사용하는 읽기 전용 템플릿 |
| Docker Container | 이미지를 기반으로 생성되는 실행 인스턴스 |
| Dockerfile | Docker 이미지를 만드는 방법을 정의한 파일 |
| Registry | Docker 이미지를 저장하고 배포하는 서비스 |
| Docker Hub | Docker에서 제공하는 대표적인 이미지 레지스트리 |
| Volume | 컨테이너와 별도로 데이터를 유지하기 위한 저장 기능 |
| Docker Network | 컨테이너 간 통신과 네트워크 연결 관리 |
| Build Context | 이미지 빌드 시 빌더에 제공하는 파일 집합 |

### 1-3. Docker Image와 Container의 차이

**Docker Image**

애플리케이션 실행에 필요한 파일과 설정을 포함하는 읽기 전용 템플릿이다.

하나의 이미지로 여러 컨테이너를 생성할 수 있다.

**Docker Container**

이미지에서 생성된 실행 인스턴스다.

컨테이너에는 일반적으로 쓰기 가능한 계층이 추가되며, 실행·중지·삭제 등의 상태를 가질 수 있다.

```text
Dockerfile
     ↓
docker build
     ↓
Docker Image
     │
     ├── Container A
     ├── Container B
     └── Container C
```

이미지는 실행 환경의 기반이고, 컨테이너는 이를 기반으로 생성한 실행 단위다.

### 1-4. Docker와 가상머신(VM) 비교

| 구분 | Docker Container | Virtual Machine |
|---|---|---|
| 가상화 대상 | 주로 운영체제 수준 | 하드웨어 수준 |
| 커널 | 일반적으로 호스트 커널 공유 | 게스트 운영체제 커널 사용 |
| 실행 단위 | 격리된 프로세스 | 가상 컴퓨터 |
| 자원 부담 | 일반적으로 상대적으로 적음 | 게스트 OS에 따른 추가 부담 |
| 격리 수준 | 컨테이너 설정과 커널에 의존 | 하이퍼바이저 기반 격리 |
| 주요 활용 | 애플리케이션 배포·실행 | 별도 OS 환경·시스템 테스트 |

Windows에서 Docker Desktop을 Linux 컨테이너 모드로 사용할 경우 WSL 2 또는 VM 기반 Linux 환경이 사용될 수 있다.

따라서 Docker가 모든 환경에서 호스트 운영체제 커널을 직접 공유한다고 단정해서는 안 된다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 개발 환경 차이 감소

개발자마다 Python 버전, 라이브러리, 운영체제 설정 등이 다르면 동일한 코드도 다르게 동작할 수 있다.

Docker 이미지를 사용하면 애플리케이션과 의존성을 함께 패키징해 실행 환경 차이를 줄일 수 있다.

### 2-2. 배포 과정 단순화

개발자가 이미지를 빌드한 뒤 Registry에 업로드하면 다른 서버에서 해당 이미지를 가져와 실행할 수 있다.

```text
개발 환경
   ↓
이미지 빌드
   ↓
Registry 업로드
   ↓
서버에서 이미지 Pull
   ↓
컨테이너 실행
```

### 2-3. 서비스별 실행 환경 분리

하나의 서버에서 여러 서비스를 컨테이너로 구분해 실행할 수 있다.

예를 들어 다음과 같다.

- FastAPI 컨테이너
- Redis 컨테이너
- MySQL 컨테이너

각 서비스는 별도 컨테이너에서 실행하면서 네트워크를 통해 통신할 수 있다.

### 2-4. 테스트 환경 구성

Docker는 테스트에 필요한 서비스를 일시적으로 실행하는 데 유용하다.

실습이나 테스트가 끝나면 컨테이너를 제거할 수 있다.

다만 컨테이너 내부 데이터의 보존 여부는 Volume과 저장 방식에 따라 달라진다.

---

## 3. 동작 원리 (How)

### 3-1. Docker 아키텍처

```text
사용자
   ↓
Docker CLI
(docker 명령어)
   ↓
Docker API
   ↓
Docker Daemon
(dockerd)
   │
   ├── Image 관리
   ├── Container 관리
   ├── Network 관리
   └── Volume 관리
```

**Docker Client**

사용자가 실행한 명령을 Docker Daemon에 전달한다.

**Docker Daemon**

이미지 빌드, 컨테이너 관리 등 Docker 작업을 처리한다.

**Docker Registry**

이미지를 저장하고 다른 시스템에서 가져올 수 있게 한다.

### 3-2. 이미지 실행 과정

```text
docker run 실행
       ↓
로컬 이미지 확인
       ↓
이미지가 없다면 Registry에서 Pull
       ↓
컨테이너 생성
       ↓
쓰기 가능한 계층 추가
       ↓
네트워크 및 저장소 설정
       ↓
컨테이너 프로세스 시작
       ↓
애플리케이션 실행
```

이미지가 로컬에 없을 때의 동작은 이미지 가져오기 정책과 설정에 따라 달라질 수 있다.

### 3-3. 컨테이너 격리 원리

Linux 컨테이너는 대표적으로 다음 기능들을 활용한다.

**Namespaces**

프로세스, 네트워크, 마운트 등 시스템 자원의 가시성을 분리하는 데 사용된다.

**cgroups**

CPU, 메모리 등의 자원 사용량을 제한하고 관리하는 데 사용된다.

**Filesystem Layers**

이미지의 읽기 전용 계층과 컨테이너의 쓰기 계층을 활용해 파일 시스템을 구성한다.

이러한 기술은 격리에 도움을 주지만, 컨테이너를 완전한 보안 경계로 간주해서는 안 된다.

---

## 4. 사용 방법 (Usage)

Windows PowerShell과 Docker Desktop을 사용하는 환경을 기준으로 설명한다.

### 4-1. Docker 설치 확인

```powershell
docker --version
```

Docker Client 및 Server 정보 확인:

```powershell
docker version
```

Docker Engine의 실행 상태 확인:

```powershell
docker info
```

Docker Desktop이 실행되지 않았거나 Engine과 연결되지 않으면 일부 명령이 실패할 수 있다.

### 4-2. 첫 번째 컨테이너 실행

```powershell
docker run --rm hello-world
```

`hello-world` 이미지를 이용해 Docker가 컨테이너를 정상적으로 실행할 수 있는지 확인한다.

- `docker run`: 컨테이너 생성 및 실행
- `--rm`: 종료 후 컨테이너 자동 제거

### 4-3. 이미지 다운로드

```powershell
docker pull nginx:stable-alpine
```

Registry에서 Nginx 이미지를 가져온다.

이미지 확인:

```powershell
docker image ls
```

태그는 이미지 버전을 구분하는 데 사용하지만, 태그 이름만으로 항상 불변의 이미지가 보장되는 것은 아니다.

### 4-4. Nginx 컨테이너 실행

```powershell
docker run -d `
  --name nginx-study `
  -p 127.0.0.1:8080:80 `
  nginx:stable-alpine
```

- `-d`: 백그라운드 실행
- `--name`: 컨테이너 이름 지정
- `-p`: 호스트와 컨테이너 포트 연결

브라우저에서 다음 주소로 접속한다.

```text
http://127.0.0.1:8080
```

정상 실행되었다면 Nginx 기본 페이지를 확인할 수 있다.

### 4-5. 컨테이너 확인

실행 중인 컨테이너:

```powershell
docker ps
```

중지된 컨테이너까지 확인:

```powershell
docker ps -a
```

### 4-6. 로그 확인

```powershell
docker logs nginx-study
```

실시간 로그 확인:

```powershell
docker logs -f nginx-study
```

### 4-7. 컨테이너 내부 명령 실행

```powershell
docker exec nginx-study ls /usr/share/nginx/html
```

실행 중인 컨테이너 내부에서 명령어를 실행한다.

컨테이너 내부 Shell 접속:

```powershell
docker exec -it nginx-study sh
```

이미지에 Shell이 없거나 컨테이너가 실행 중이지 않으면 해당 명령은 실패할 수 있다.

### 4-8. 컨테이너 중지·시작·삭제

중지:

```powershell
docker stop nginx-study
```

재시작:

```powershell
docker start nginx-study
```

삭제:

```powershell
docker stop nginx-study
docker rm nginx-study
```

실행 중인 컨테이너는 일반적으로 먼저 중지한 뒤 삭제한다.

### 4-9. 이미지 삭제

```powershell
docker image rm nginx:stable-alpine
```

해당 이미지를 사용하는 컨테이너가 존재하면 삭제가 제한될 수 있다.

### 4-10. 주요 명령어 정리

| 명령어 | 역할 |
|---|---|
| `docker pull` | 이미지 다운로드 |
| `docker build` | 이미지 빌드 |
| `docker image ls` | 이미지 목록 |
| `docker run` | 컨테이너 생성 및 실행 |
| `docker ps` | 컨테이너 목록 |
| `docker logs` | 컨테이너 로그 |
| `docker exec` | 실행 중인 컨테이너 내부 명령 실행 |
| `docker stop` | 컨테이너 중지 |
| `docker start` | 중지된 컨테이너 시작 |
| `docker rm` | 컨테이너 삭제 |
| `docker image rm` | 이미지 삭제 |
| `docker inspect` | 리소스 상세 정보 확인 |
| `docker stats` | 컨테이너 자원 사용량 확인 |

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI 백엔드 컨테이너화

프로젝트 구조:

```text
backend/
├── Dockerfile
├── .dockerignore
├── requirements.txt
├── app/
│   ├── __init__.py
│   └── main.py
└── README.md
```

### 5-1. 이미지 빌드

```powershell
docker build -t fastapi-study:1.0 .
```

### 5-2. 컨테이너 실행

```powershell
docker run -d `
  --name fastapi-study `
  -p 127.0.0.1:8000:8000 `
  fastapi-study:1.0
```

### 5-3. 실행 상태 확인

```powershell
docker ps
docker logs fastapi-study
```

### 5-4. API 테스트

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
```

이 예제는 기존에 정리한 `dockerfile.md`의 FastAPI 프로젝트와 `/health` 엔드포인트를 활용한다고 가정한다.

### 5-5. 실습 검증 항목

| 항목 | 확인 방법 |
|---|---|
| 이미지 빌드 | `docker image ls` |
| 컨테이너 실행 | `docker ps` |
| 서버 로그 | `docker logs` |
| API 동작 | HTTP 요청 |
| 리소스 사용량 | `docker stats` |
| 컨테이너 정보 | `docker inspect` |

실제 실행 결과는 실습 이후 기록한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. Docker Engine 연결 오류

**가능한 원인**

- Docker Desktop 미실행
- Docker Engine 미시작
- WSL 2 관련 문제
- Docker Context 설정 문제

확인 명령어:

```powershell
docker info
docker context ls
```

### 6-2. 포트 충돌

다른 프로그램이 8080 포트를 사용하고 있다면 컨테이너의 포트 게시가 실패할 수 있다.

다른 호스트 포트를 지정해 해결할 수 있다.

```powershell
docker run -d -p 127.0.0.1:8081:80 nginx:stable-alpine
```

### 6-3. 컨테이너가 바로 종료되는 경우

컨테이너의 주 프로세스가 종료되면 일반적으로 컨테이너도 중지된다.

원인을 확인하려면 다음 명령어를 사용한다.

```powershell
docker ps -a
docker logs <container-name>
```

### 6-4. 컨테이너 삭제 시 데이터 손실 가능성

컨테이너의 쓰기 계층에만 저장된 데이터는 컨테이너를 삭제하면 함께 사라질 수 있다.

중요한 데이터는 Volume이나 적절한 외부 저장소를 사용해야 한다.

### 6-5. 컨테이너는 완벽한 보안 격리를 제공하지 않는다

컨테이너는 호스트 커널과 관련 자원을 공유할 수 있으므로 잘못된 권한 설정이나 취약점이 있으면 호스트에도 영향을 줄 수 있다.

특히 다음 설정은 주의해야 한다.

- `--privileged` 사용
- Docker Socket 마운트
- 불필요한 Root 실행
- 과도한 Linux Capability
- 신뢰할 수 없는 이미지 실행

### 6-6. Docker와 .venv는 다른 기술이다

`venv`는 Python 패키지 환경을 분리한다.

Docker는 애플리케이션 실행에 필요한 파일과 시스템 의존성 등을 이미지로 패키징해 컨테이너에서 실행할 수 있도록 한다.

따라서 Docker가 Python 가상환경의 역할을 포함할 수는 있지만, 두 기술은 동일한 것은 아니다.

### 6-7. 사용하지 않는 리소스 정리

Docker는 이미지, 컨테이너, Volume 등이 쌓이면 디스크 공간을 많이 사용할 수 있다.

다음 명령어로 사용량을 확인할 수 있다.

```powershell
docker system df
```

`docker system prune`과 같은 정리 명령어는 삭제 대상에 주의해야 한다.

특히 데이터를 보관하는 Volume을 삭제하는 경우 복구가 어려울 수 있다.

---

## 7. 핵심 정리 (Summary)

- Docker는 애플리케이션을 컨테이너 형태로 실행·관리하는 플랫폼이다.
- Docker Image는 컨테이너 실행에 사용하는 읽기 전용 템플릿이다.
- Docker Container는 이미지 기반의 실행 인스턴스다.
- Docker Client는 Docker Daemon에 명령을 전달한다.
- 컨테이너는 일반적으로 Namespaces, cgroups 등을 활용해 격리된다.
- Docker는 VM과 다르며 호스트 커널 공유 여부와 격리 구조를 이해해야 한다.
- `docker build`, `run`, `ps`, `logs`, `exec` 등의 기본 명령어가 중요하다.
- 컨테이너를 삭제하면 쓰기 계층의 데이터가 손실될 수 있다.
- 중요한 데이터는 Volume 등 별도의 저장 방식으로 관리해야 한다.
- 컨테이너 사용 시에도 최소 권한 및 이미지 보안 검토가 필요하다.

---

## 8. 참고 자료 (References)

- [Docker 공식 문서 - Docker Overview](https://docs.docker.com/get-started/docker-overview/)
- [Docker 공식 문서 - Docker Engine](https://docs.docker.com/engine/)
- [Docker 공식 문서 - Running Containers](https://docs.docker.com/engine/containers/run/)
- [Docker 공식 문서 - Docker CLI](https://docs.docker.com/reference/cli/docker/)
- [Docker 공식 문서 - Get Started](https://docs.docker.com/get-started/)

---
