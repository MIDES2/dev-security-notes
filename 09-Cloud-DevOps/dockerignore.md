# .dockerignore 및 Docker 빌드 컨텍스트 정리

> **한 줄 요약:** `.dockerignore`는 Docker 이미지 빌드 시 불필요한 파일과 디렉터리를 빌드 컨텍스트에서 제외하여 빌드 효율을 높이고 민감정보가 이미지에 포함될 위험을 줄이는 설정 파일이다.

## 1. 개념 (What)

### 1-1. .dockerignore란?

`.dockerignore`는 Docker 이미지 빌드 과정에서 빌드 컨텍스트에 포함하지 않을 파일과 디렉터리의 패턴을 정의하는 파일이다.

Docker는 이미지를 빌드할 때 지정된 빌드 컨텍스트의 파일을 빌더가 사용할 수 있도록 준비한다.

이 과정에서 프로젝트의 모든 파일이 필요한 것은 아니다.

예를 들어 다음 파일은 일반적으로 이미지 빌드에 필요하지 않을 수 있다.

- Python 가상환경
- 캐시 파일
- Git 저장소 데이터
- 개발용 로그
- 테스트 결과
- 로컬 환경변수 파일
- IDE 설정

`.dockerignore`를 사용하면 이러한 파일이 빌드 컨텍스트에 불필요하게 포함되는 것을 방지할 수 있다.

### 1-2. Build Context란?

Build Context(빌드 컨텍스트)는 Docker 이미지 빌드 시 빌더에 제공하는 파일 및 디렉터리 집합이다.

예를 들어 다음 명령어를 실행한다고 가정한다.

```bash
docker build -t myapp .
```

마지막에 위치한 `.`은 현재 디렉터리를 빌드 컨텍스트로 사용한다는 의미다.

따라서 해당 디렉터리 안의 파일들이 Docker 빌드 과정에서 사용될 수 있다.

### 1-3. .gitignore와 .dockerignore 차이

| 구분 | .gitignore | .dockerignore |
|---|---|---|
| 대상 | Git | Docker 빌드 |
| 주요 목적 | 파일 추적 제외 | 빌드 컨텍스트에서 제외 |
| 적용 시점 | Git이 미추적 파일을 처리할 때 | 이미지 빌드 컨텍스트를 준비할 때 |
| 대표 대상 | `.env`, 캐시, 로그 | `.env`, `.git`, `.venv`, 테스트 결과 |
| 이미지 크기에 영향 | 직접적인 영향 없음 | 이미지에 복사되는 파일을 줄일 수 있음 |

`.gitignore`에 등록했다고 Docker 빌드에서도 자동으로 제외되는 것은 아니다.

반대로 `.dockerignore`에 등록했다고 Git 추적 대상에서 제외되는 것도 아니다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 이미지 빌드 효율 개선

프로젝트에 필요하지 않은 파일이 많으면 빌드 컨텍스트가 커질 수 있다.

특히 다음과 같은 파일은 용량이 클 수 있다.

- Python 가상환경
- Node.js의 `node_modules`
- 빌드 결과물
- 테스트 결과
- 대용량 데이터 파일

`.dockerignore`로 제외하면 빌더에 전달할 데이터를 줄여 빌드 효율을 높일 수 있다.

단, 실제 성능 개선 정도는 빌드 환경과 파일 구성에 따라 달라진다.

### 2-2. 이미지에 불필요한 파일이 포함되는 문제 방지

다음 명령어는 빌드 컨텍스트에서 접근 가능한 파일을 이미지에 복사할 수 있다.

```dockerfile
COPY . .
```

만약 프로젝트에 `.env`, 로그 파일, 임시 파일이 존재한다면 의도하지 않은 파일까지 이미지에 포함될 수 있다.

`.dockerignore`를 사용하면 이러한 위험을 줄일 수 있다.

### 2-3. 보안상 민감정보 노출 위험 감소

로컬 환경에서 사용하는 API 키나 인증정보가 Docker 이미지에 포함되면 이미지가 공유되거나 배포될 때 외부로 노출될 수 있다.

따라서 `.env`, 개인키, 인증 파일 등을 빌드 컨텍스트에서 제외하는 것이 중요하다.

하지만 `.dockerignore`가 모든 인증정보 유출을 막는 것은 아니다.

Dockerfile이나 빌드 명령어를 통해 직접 전달되는 Secret 등은 별도로 안전하게 관리해야 한다.

### 2-4. 빌드 오류 및 불필요한 변경 감소

프로젝트에 생성되는 캐시와 임시 파일이 빌드 컨텍스트에 포함되면 일부 빌드 단계의 캐시 재사용에 영향을 줄 수 있다.

필요한 파일만 전달하면 빌드 환경을 보다 단순하고 예측 가능하게 관리할 수 있다.

---

## 3. 동작 원리 (How)

### 3-1. .dockerignore 적용 흐름

```text
docker build 실행
        ↓
빌드 컨텍스트 경로 확인
        ↓
.dockerignore 확인
        ↓
파일 제외 패턴 적용
        ↓
빌드 컨텍스트 준비
        ↓
Docker Builder에 전달
        ↓
Dockerfile 명령어 실행
        ↓
Docker Image 생성
```

### 3-2. 예시 프로젝트

```text
project/
├── Dockerfile
├── .dockerignore
├── .env
├── .venv/
├── requirements.txt
├── app/
│   └── main.py
└── logs/
    └── app.log
```

`.dockerignore`에 다음과 같이 작성한다고 가정한다.

```dockerignore
.env
.venv/
logs/
```

그러면 해당 파일과 디렉터리가 빌드 컨텍스트에서 제외된다.

일반적으로 `requirements.txt`와 `app/`은 빌드에 필요한 파일이므로 포함한다.

### 3-3. Dockerfile과의 관계

Dockerfile에서 다음과 같이 작성했다고 가정한다.

```dockerfile
COPY . .
```

`.dockerignore`에 의해 제외된 파일은 일반적인 COPY 작업의 복사 대상에서 제외된다.

즉, `.dockerignore`는 빌드 과정에서 COPY 등이 접근할 수 있는 파일 집합에 영향을 준다.

---

## 4. 사용 방법 (Usage)

### 4-1. .dockerignore 파일 생성

일반적으로 빌드 컨텍스트의 최상위 디렉터리에 `.dockerignore`를 생성한다.

```text
project/
├── Dockerfile
├── .dockerignore
├── requirements.txt
└── app/
```

### 4-2. Python/FastAPI 프로젝트 예시

**.dockerignore**

```dockerignore
# Git 관련 파일
.git
.gitignore

# Python 가상환경
.venv/
venv/

# Python 캐시
__pycache__/
**/__pycache__/
*.py[cod]

# 환경변수 및 인증정보
.env
.env.*
*.pem
*.key

# 로그 파일
*.log
logs/

# 테스트 및 분석 캐시
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/

# IDE 설정
.vscode/
.idea/

# 운영체제 파일
.DS_Store
Thumbs.db
```

이 설정은 일반적인 Python API 프로젝트의 예시다.

프로젝트에 따라 필요한 파일은 제외 대상에서 제거해야 한다.

예를 들어 애플리케이션이 빌드 과정에서 특정 인증서의 공개 부분을 필요로 한다면 파일의 역할을 확인해 별도로 관리해야 한다.

### 4-3. 주요 패턴 문법

| 패턴 | 의미 |
|---|---|
| `.venv/` | 해당 이름의 디렉터리 제외 |
| `*.log` | 로그 확장자 파일 제외 |
| `**/*.log` | 여러 하위 디렉터리의 로그 파일 제외 |
| `logs/` | 해당 이름의 로그 디렉터리 제외 |
| `!README.md` | 앞선 제외 규칙의 예외 지정 |
| `# comment` | 주석 |

`.dockerignore`는 Git의 ignore 패턴과 유사한 부분이 있지만 완전히 동일한 규칙을 사용하지는 않는다.

Docker의 패턴 처리에는 Docker 고유의 매칭 규칙과 예외 처리 방식이 존재한다.

### 4-4. 제외 규칙의 예외 처리

다음과 같이 작성할 수 있다.

```dockerignore
*.md
!README.md
```

이 예제에서는 일치하는 Markdown 파일을 제외하되 루트의 `README.md`는 포함하도록 지정한다.

다만 하위 경로의 패턴, 상위 디렉터리 제외 여부 등에 따라 결과가 달라질 수 있으므로 실제 빌드 컨텍스트에서 확인해야 한다.

### 4-5. 규칙의 순서

`.dockerignore`에서는 여러 규칙이 같은 파일에 일치할 경우 마지막으로 일치하는 규칙이 포함 여부를 결정한다.

예를 들어 다음과 같이 작성한다.

```dockerignore
*.md
!README*.md
README-secret.md
```

일반적인 Markdown 파일은 제외하고 README로 시작하는 Markdown 파일은 다시 포함하되, `README-secret.md`는 제외하는 예시다.

### 4-6. Dockerfile별 Ignore 파일

여러 Dockerfile을 사용하는 경우 Dockerfile마다 다른 Ignore 파일을 사용할 수 있다.

```text
project/
├── Dockerfile
├── .dockerignore
└── docker/
    ├── build.Dockerfile
    ├── build.Dockerfile.dockerignore
    ├── test.Dockerfile
    └── test.Dockerfile.dockerignore
```

Dockerfile별 Ignore 파일이 존재하면 해당 빌드에서 루트의 `.dockerignore`보다 우선 적용된다.

이는 빌드 목적에 따라 제외 대상을 다르게 설정할 때 활용할 수 있다.

### 4-7. 빌드 테스트

```bash
docker build --progress=plain -t dockerignore-study .
```

`--progress=plain` 옵션을 사용하면 빌드 진행 로그를 비교적 자세히 확인할 수 있다.

빌드 컨텍스트 관련 로그를 확인해 설정 적용 여부를 검토할 수 있다.

단, 출력되는 크기만으로 모든 파일의 포함 여부를 정확하게 판단할 수 있는 것은 아니다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: FastAPI 프로젝트

다음 프로젝트를 가정한다.

```text
fastapi-docker/
├── Dockerfile
├── .dockerignore
├── .env
├── .venv/
├── requirements.txt
├── app/
│   └── main.py
└── tests/
    └── test_main.py
```

### 5-1. Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN python -m pip install \
    --no-cache-dir \
    -r requirements.txt

COPY app/ ./app/

EXPOSE 8000

CMD ["uvicorn", "app.main:app",
     "--host", "0.0.0.0", "--port", "8000"]
```

### 5-2. .dockerignore

```dockerignore
.env
.venv/
.git/
__pycache__/
**/__pycache__/
.pytest_cache/
*.log
tests/
```

이 예시에서는 애플리케이션 실행에 필요한 소스코드와 의존성 파일만 복사하도록 구성했다.

다만 CI나 이미지 빌드 중에 테스트를 실행하려면 `tests/`를 제외하지 않거나 별도의 테스트 빌드 구성을 사용해야 한다.

### 5-3. 빌드 및 실행

```bash
docker build -t fastapi-docker:1.0 .
```

```bash
docker run -d --name fastapi-docker -p 127.0.0.1:8000:8000 fastapi-docker:1.0
```

### 5-4. 적용 효과 확인

| 검증 항목 | 확인 방법 |
|---|---|
| 빌드 성공 | 이미지 생성 여부 |
| 실행 성공 | 컨테이너 상태 확인 |
| API 응답 | `/health` 요청 |
| 파일 제외 | 이미지 내부 파일 확인 |
| 빌드 효율 | 적용 전후 빌드 시간 및 컨텍스트 크기 비교 |
| 민감정보 | 테스트용 가상 Secret이 이미지에 포함되지 않았는지 확인 |

비교 실습에서는 실제 API 키 대신 가상의 문자열만 사용해야 한다.

### 5-5. 이미지 내부 확인

컨테이너가 실행 중인 경우 다음과 같이 파일 목록을 확인할 수 있다.

```bash
docker exec fastapi-docker ls -la /app
```

이 예제의 Dockerfile에서는 `.env`나 `.venv`를 복사하지 않았기 때문에 해당 파일들이 이미지에 존재하지 않을 것으로 예상된다.

다만 이미지 내부에 파일이 없다는 사실만으로 이미지의 과거 레이어, 빌드 이력 또는 외부 저장소에 민감정보가 존재하지 않는다고 단정할 수는 없다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. .gitignore와 .dockerignore는 별도로 관리해야 한다

`.gitignore`는 Git 추적에 영향을 주며, `.dockerignore`는 Docker 빌드 컨텍스트에 영향을 준다.

따라서 중요한 로컬 설정 파일은 두 설정 모두에서 제외해야 할 수 있다.

### 6-2. 필요한 파일을 제외하면 빌드가 실패할 수 있다

예를 들어 다음과 같이 작성했다고 가정한다.

```dockerignore
requirements.txt
```

Dockerfile에서 다음 파일을 복사하려고 하면 오류가 발생할 수 있다.

```dockerfile
COPY requirements.txt .
```

빌드에 필요한 파일을 제외하지 않았는지 확인해야 한다.

### 6-3. .dockerignore는 완전한 보안 통제가 아니다

`.dockerignore`에 `.env`를 추가했다고 모든 Secret이 보호되는 것은 아니다.

다음 경로를 통한 노출이 가능할 수 있다.

- Dockerfile에 직접 작성한 인증정보
- 빌드 인자로 전달한 Secret
- 이미지 레이어에 저장된 파일
- 애플리케이션 실행 로그
- 외부 이미지에 포함된 인증정보

따라서 별도의 비밀정보 관리 방식이 필요하다.

### 6-4. Dockerfile과 .dockerignore를 제외할 때 주의

Docker는 해당 파일이 빌드에 필요하기 때문에 `.dockerignore` 규칙에서 제외 대상으로 지정하더라도 빌더에 전달할 수 있다.

다만 제외된 Dockerfile과 `.dockerignore`를 `COPY` 또는 `ADD`를 통해 이미지로 복사하는 것은 제한된다.

### 6-5. 이미지 크기가 반드시 줄어드는 것은 아니다

`.dockerignore`는 빌드 컨텍스트에서 파일을 제외하는 설정이다.

해당 파일이 원래 이미지에 복사되지 않았다면 `.dockerignore`를 추가해도 최종 이미지 크기에 큰 변화가 없을 수 있다.

따라서 다음 두 항목을 구분해야 한다.

- 빌드 컨텍스트 크기
- 최종 Docker 이미지 크기

### 6-6. 모든 개발 파일을 제외하는 것은 적절하지 않다

테스트 코드나 설정 파일이 빌드 과정에서 필요할 수 있다.

프로젝트가 개발·테스트·운영 환경별로 서로 다른 파일을 필요로 한다면 Dockerfile별 Ignore 규칙이나 Multi-stage Build를 고려할 수 있다.

### 6-7. COPY . . 사용 시 주의

```dockerfile
COPY . .
```

이 명령은 현재 빌드 컨텍스트의 많은 파일을 이미지에 복사할 수 있다.

가능하다면 다음과 같이 필요한 파일을 명시적으로 복사하는 것이 좋다.

```dockerfile
COPY requirements.txt .
COPY app/ ./app/
```

이렇게 하면 복사 범위를 명확하게 관리할 수 있다.

---

## 7. 핵심 정리 (Summary)

- `.dockerignore`는 Docker 빌드 컨텍스트에서 불필요한 파일을 제외한다.
- 빌드 컨텍스트는 Docker Builder가 이미지 생성에 사용할 수 있는 파일 집합이다.
- `.gitignore`와 `.dockerignore`는 목적과 적용 대상이 다르다.
- `.env`, `.venv`, 로그, 캐시 등은 일반적으로 제외를 고려해야 한다.
- 불필요한 파일을 제외하면 빌드 효율을 높이는 데 도움이 될 수 있다.
- 필요한 파일을 잘못 제외하면 Docker 이미지 빌드가 실패할 수 있다.
- `.dockerignore`는 비밀정보 유출을 완전히 방지하는 보안 장치가 아니다.
- 빌드 컨텍스트 크기와 최종 이미지 크기는 구분해야 한다.
- Dockerfile에서 필요한 파일만 명시적으로 복사하는 방식이 파일 관리에 도움이 된다.
- Dockerfile과 `.dockerignore`는 함께 설계하는 것이 좋다.

---

## 8. 참고 자료 (References)

- [Docker 공식 문서 - Build Context](https://docs.docker.com/build/concepts/context/)
- [Docker 공식 문서 - Dockerfile Reference](https://docs.docker.com/reference/dockerfile/)
- [Docker 공식 문서 - Build Best Practices](https://docs.docker.com/build/building/best-practices/)
- [Docker 공식 문서 - Optimize Cache Usage](https://docs.docker.com/build/cache/optimize/)
- [Docker 공식 문서 - Build Secrets](https://docs.docker.com/build/building/secrets)

---
