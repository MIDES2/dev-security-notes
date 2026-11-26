# Dev & Security Notes

개발 및 정보보안 분야를 공부하면서 배운 기술과 개념을 정리하는 **개인 기술 학습 저장소**입니다.

단순히 기술의 정의를 기록하는 것을 넘어, **왜 사용하는지, 어떻게 동작하는지, 실제 개발 과정에서 어떻게 활용할 수 있는지**를 중심으로 정리합니다.

Git/GitHub, 프로젝트 환경 설정, AI 개발, 백엔드, 정보보안, Docker 등의 기술을 학습하고 있으며, 각 기술의 개념과 사용법, 주의사항, 공식 문서 등을 기록합니다.

---

## 📚 학습 분야

### 01. Git & GitHub

Git 버전 관리와 GitHub 협업 및 자동화 기능을 정리합니다.

| 주제 | 학습 내용 |
|---|---|
| [Git 기초](01-Git-GitHub/git-basics.md) | Git의 구조, Commit, Push, Pull, Fetch 등 |
| [.gitignore 정리](01-Git-GitHub/gitignore.md) | Git 추적 제외 파일 및 패턴 설정 |
| [브랜치 전략](01-Git-GitHub/branch-strategy.md) | Git Flow, GitHub Flow, Merge, Rebase |
| [Pull Request](01-Git-GitHub/pull-request.md) | PR 생성, 코드 리뷰, 병합 과정 |
| [GitHub Actions](01-Git-GitHub/github-actions.md) | CI/CD, 워크플로, 자동 테스트 |
| [Git Hooks](01-Git-GitHub/git-hooks.md) | .githooks, pre-commit, pre-push |
| [.github 디렉터리](01-Git-GitHub/github-directory.md) | PR 템플릿, CODEOWNERS, Dependabot 등 |

### 02. Project Configuration

프로젝트의 실행 환경과 의존성, 환경변수 관리 방법을 정리합니다.

| 주제 | 학습 내용 |
|---|---|
| [.env와 .env.example](02-Project-Configuration/env-and-env-example.md) | 환경변수 및 민감정보 분리 |
| [pyproject.toml](02-Project-Configuration/pyproject-toml.md) | Python 프로젝트 설정 및 의존성 |
| [Python 가상환경 (.venv)](02-Project-Configuration/python-venv.md) | venv 생성, 활성화, 패키지 관리 |

### 03. AI Development

AI를 활용한 개발 환경과 AI 에이전트의 작업 지침 및 검증 방법을 정리합니다.

| 주제 | 학습 내용 |
|---|---|
| [AGENTS.md](03-AI-Development/agents-md.md) | AI 에이전트를 위한 프로젝트 지침 |
| [Harness Engineering](03-AI-Development/harness-engineering.md) | AI 개발 환경, 도구, 테스트 및 피드백 체계 |

### 04. Backend

백엔드 서버 개발과 API 구현에 필요한 기술을 정리합니다.

| 주제 | 학습 내용 |
|---|---|
| [FastAPI 기초](04-Backend/fastapi-basics.md) | API 서버, HTTP 요청·응답, Pydantic, 테스트 |

### 05. Security

정보보안 기술과 공격 탐지·대응 및 민감정보 관리 방법을 정리합니다.

| 주제 | 학습 내용 |
|---|---|
| [Secret Management](05-Security/secret-management.md) | API 키, 인증정보, Secret 관리 및 유출 대응 |
| [EDR 기초](05-Security/edr-basics.md) | 엔드포인트 이벤트, 탐지, 경보, 조사 및 대응 |

### 06. Troubleshooting

개발 과정에서 발생한 오류와 해결 방법을 기록합니다.

오류가 발생했을 때 단순히 해결 방법만 남기는 것이 아니라 다음 항목을 함께 정리합니다.

- 발생 환경
- 오류 메시지 및 증상
- 원인 분석
- 시도한 해결 방법
- 최종 해결 과정
- 재발 방지 및 참고 자료

실제 문제를 해결한 경험을 바탕으로 문서를 추가할 예정입니다.

### 09. Cloud & DevOps

Docker 컨테이너 기술과 이미지 빌드, 데이터 저장, 네트워크, 실행 환경 보안을 정리합니다.

| 주제 | 학습 내용 |
|---|---|
| [Docker 기초](09-Cloud-DevOps/docker-basics.md) | 이미지, 컨테이너, Docker Engine 및 기본 명령어 |
| [Dockerfile](09-Cloud-DevOps/dockerfile.md) | 이미지 빌드, Dockerfile 명령어 및 최적화 |
| [.dockerignore](09-Cloud-DevOps/dockerignore.md) | 빌드 컨텍스트 및 불필요한 파일 제외 |
| [Docker Compose](09-Cloud-DevOps/docker-compose.md) | 다중 컨테이너 구성, 서비스 실행 및 관리 |
| [Docker Volume](09-Cloud-DevOps/docker-volumes.md) | 데이터 영속성, Named Volume, Bind Mount |
| [Docker Network](09-Cloud-DevOps/docker-network.md) | 컨테이너 간 통신, 네트워크 격리 및 포트 설정 |
| [Docker Security](09-Cloud-DevOps/docker-security.md) | 이미지 취약점, 권한 제한, Docker Socket, Secret 관리 |

---

## 📂 Repository Structure

```text
dev-security-notes/
├── README.md
│
├── 01-Git-GitHub/
│   ├── git-basics.md
│   ├── gitignore.md
│   ├── branch-strategy.md
│   ├── pull-request.md
│   ├── github-actions.md
│   ├── git-hooks.md
│   └── github-directory.md
│
├── 02-Project-Configuration/
│   ├── env-and-env-example.md
│   ├── pyproject-toml.md
│   └── python-venv.md
│
├── 03-AI-Development/
│   ├── agents-md.md
│   └── harness-engineering.md
│
├── 04-Backend/
│   └── fastapi-basics.md
│
├── 05-Security/
│   ├── secret-management.md
│   └── edr-basics.md
│
├── 06-Troubleshooting/
│
├── 09-Cloud-DevOps/
│   ├── docker-basics.md
│   ├── dockerfile.md
│   ├── dockerignore.md
│   ├── docker-compose.md
│   ├── docker-volumes.md
│   ├── docker-network.md
│   └── docker-security.md
│
└── assets/
    └── images/
```

---

## 📝 문서 작성 기준

모든 기술 학습 문서는 가능한 한 다음의 8개 항목을 기준으로 작성합니다.

| 순서 | 항목 | 내용 |
|---|---|---|
| 1 | 개념 (What) | 기술의 정의 및 주요 용어 |
| 2 | 사용하는 이유 (Why) | 해결하려는 문제와 도입 목적 |
| 3 | 동작 원리 (How) | 내부 구조와 처리 과정 |
| 4 | 사용 방법 (Usage) | 명령어, 설정 파일 및 예제 코드 |
| 5 | 실제 프로젝트 적용 (Practice) | 적용 사례, 실습 과정 및 검증 방법 |
| 6 | 주의사항 및 문제 해결 (Troubleshooting) | 오류, 한계, 보안 문제 및 해결 방법 |
| 7 | 핵심 정리 (Summary) | 중요 개념 및 학습 내용 요약 |
| 8 | 참고 자료 (References) | 공식 문서 및 참고 자료 |

### 문서 작성 원칙

- 단순 정의보다 **사용 목적과 동작 원리**를 이해하는 데 중점을 둡니다.
- 개념 설명과 실제 실행 결과를 구분합니다.
- 실행 가능한 예제 코드와 명령어를 포함하려고 합니다.
- 직접 수행하지 않은 실습은 예시 또는 실습 계획으로 표시합니다.
- 오류가 발생하면 원인과 해결 과정을 함께 기록합니다.
- 보안 관련 기술은 기능뿐 아니라 한계와 위험 요소도 정리합니다.
- 기술별 공식 문서와 신뢰할 수 있는 자료를 우선 참고합니다.
- 기술이나 서비스의 변경 사항이 확인되면 문서를 수정합니다.

---

## 🔧 학습 및 실습 기록 방식

기술 학습은 가능한 한 다음 과정으로 진행합니다.

```text
기술 개념 학습
       ↓
사용 목적 이해
       ↓
동작 원리 분석
       ↓
설정 및 코드 작성
       ↓
실행 및 결과 확인
       ↓
문제 해결
       ↓
GitHub 문서 정리
```

개념 정리와 실제 실습 결과는 구분해서 관리하며, 직접 확인한 명령어·로그·테스트 결과 등을 기록합니다.

특히 정보보안 관련 실습은 안전한 테스트 환경에서 진행하고 실제 인증정보나 개인정보가 저장소에 포함되지 않도록 주의합니다.

---

## 🎯 목표

이 저장소는 다음 목표를 가지고 관리합니다.

1. **기술 개념 이해:** 단순 암기가 아닌 구조와 동작 원리 이해
2. **개발 역량 강화:** 학습한 내용을 실제 개발 과정에 연결
3. **정보보안 학습:** 공격, 탐지, 대응 및 보안 설계 개념 정리
4. **문제 해결 기록:** 오류의 원인과 해결 과정을 재사용 가능한 지식으로 축적
5. **지속적인 학습:** 새로운 기술과 경험을 누적하고 기존 내용을 개선

최종적으로 학습한 기술을 체계적으로 기록하고, 개발 프로젝트에서 얻은 경험을 다시 활용할 수 있는 **개인 기술 지식 저장소**를 만드는 것을 목표로 합니다.

---

## 📖 참고 사항

이 저장소의 내용은 개인 학습과 실습을 목적으로 작성되었습니다.

기술별 설명과 예제는 사용한 버전 및 환경에 따라 달라질 수 있으며, 실제 프로젝트에 적용할 때는 공식 문서와 최신 보안 권고사항을 확인해야 합니다.