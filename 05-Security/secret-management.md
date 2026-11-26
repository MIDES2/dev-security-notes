# Secret Management 정리

> **한 줄 요약:** Secret Management는 API 키, 비밀번호, 인증 토큰, 개인키 등의 민감정보를 안전하게 저장하고, 필요한 사용자와 시스템에만 제공하며, 사용·교체·폐기 과정을 관리하는 보안 활동이다.

## 1. 개념 (What)

### 1-1. Secret이란?

Secret은 시스템이나 서비스의 인증 및 접근 권한과 관련된 민감정보를 의미한다.

대표적인 예시는 다음과 같다.

- API Key
- 데이터베이스 비밀번호
- Access Token
- Refresh Token
- 클라우드 서비스 인증정보
- SSH Private Key
- 암호화 키
- 서비스 계정 인증정보

이러한 정보가 노출되면 공격자가 해당 서비스에 접근하거나 권한을 악용할 수 있다.

### 1-2. Secret Management란?

Secret Management는 인증정보의 전체 생명주기를 안전하게 관리하는 것을 의미한다.

일반적으로 다음 활동을 포함한다.

- 비밀정보 생성
- 안전한 저장
- 접근 권한 관리
- 애플리케이션에 안전하게 전달
- 사용 이력 및 접근 기록 확인
- 정기적 또는 필요 시 교체
- 만료 및 폐기
- 유출 사고 대응

### 1-3. 주요 용어

| 용어 | 의미 |
|---|---|
| Secret | 보호해야 할 인증정보 또는 암호화 관련 값 |
| Credential | 사용자나 시스템의 신원을 증명하는 인증정보 |
| API Key | API 사용자를 식별하거나 접근을 제어하는 키 |
| Access Token | 특정 리소스에 접근할 권한을 나타내는 토큰 |
| Private Key | 공개키 암호 방식에서 비밀로 보관해야 하는 키 |
| Rotation | 인증정보를 새로운 값으로 교체하는 과정 |
| Revocation | 기존 인증정보의 사용 권한을 무효화하는 과정 |
| Least Privilege | 필요한 최소한의 접근 권한만 부여하는 원칙 |
| Secret Manager | 비밀정보의 저장·접근·관리 기능을 제공하는 시스템 |

---

## 2. 사용하는 이유 (Why)

### 2-1. 소스코드에 민감정보가 포함되는 문제

다음과 같이 API 키를 소스코드에 직접 작성했다고 가정한다.

```python
API_KEY = "example-secret-key"
```

이 코드를 GitHub에 Push하면 API 키가 저장소에 포함될 수 있다.

공개 저장소인 경우 외부에서 확인할 수 있고, 비공개 저장소에서도 접근 권한이 있는 사용자나 시스템을 통한 유출 위험이 존재한다.

따라서 인증정보를 소스코드와 분리해야 한다.

### 2-2. 인증정보 유출 시 피해 최소화

인증정보가 노출되면 다음과 같은 문제가 발생할 수 있다.

- 외부 API 무단 호출
- 클라우드 리소스 악용
- 데이터베이스 무단 접근
- 개인정보 유출
- 서비스 비용 증가
- 추가 시스템 침해

Secret Management를 적용하면 접근 권한과 인증정보의 유효 범위를 제한해 피해를 줄일 수 있다.

### 2-3. 개발 및 운영 환경 분리

개발 환경과 운영 환경에서 동일한 인증정보를 사용하면 개발 환경의 침해가 운영 환경으로 확산될 위험이 있다.

따라서 환경별로 인증정보를 분리하는 것이 좋다.

예시:

| 환경 | 인증정보 |
|---|---|
| Local | 로컬 개발용 API 키 |
| Development | 개발 서버 전용 인증정보 |
| Staging | 테스트 서버 전용 인증정보 |
| Production | 운영 서비스 전용 인증정보 |

인증정보뿐 아니라 해당 계정과 역할에 부여된 접근 권한도 환경별로 구분해야 한다.

### 2-4. 인증정보의 중앙 집중 관리

프로젝트가 커지면 많은 서비스와 개발자가 서로 다른 인증정보를 사용할 수 있다.

Secret Manager를 활용하면 일부 인증정보를 중앙에서 관리하고 접근 정책, 감사 기록, 교체 절차 등을 체계적으로 구성할 수 있다.

---

## 3. 동작 원리 (How)

### 3-1. Secret 관리의 일반적인 흐름

```text
Secret 생성
      ↓
안전한 저장소에 등록
      ↓
접근 권한 설정
      ↓
인증된 애플리케이션이 요청
      ↓
권한 검증
      ↓
Secret 전달 또는 사용
      ↓
접근 및 사용 기록 확인
      ↓
필요 시 Rotation
      ↓
만료 또는 Revocation
```

### 3-2. Secret 저장 방식

대표적인 방법은 다음과 같다.

**① 환경변수**

프로세스 실행 환경을 통해 인증정보를 전달하는 방식이다.

**② .env 파일**

개발 환경에서 인증정보를 별도 텍스트 파일에 작성해 사용하는 방식이다.

**③ GitHub Actions Secrets**

GitHub Actions 워크플로에서 사용할 비밀정보를 GitHub에 등록해 관리하는 기능이다.

**④ Secret Manager**

AWS Secrets Manager, Azure Key Vault 등의 전문 관리 서비스를 활용하는 방식이다.

### 3-3. 방식별 비교

| 방식 | 장점 | 한계 |
|---|---|---|
| 소스코드 하드코딩 | 구현이 단순함 | 유출 위험이 높아 피해야 함 |
| `.env` | 로컬 개발에서 간편함 | 평문 파일 관리와 유출 위험 |
| 환경변수 | 코드와 설정 분리 | 프로세스 환경 또는 로그를 통한 노출 가능성 |
| GitHub Secrets | CI/CD와 연동하기 편리함 | 실행 중 Secret을 사용하는 코드가 침해되면 유출될 수 있음 |
| Secret Manager | 접근 제어·감사·교체 기능 제공 | 구성과 운영 비용 발생 가능 |

어느 방법도 단독으로 모든 보안 문제를 해결하지는 않는다.

---

## 4. 사용 방법 (Usage)

### 4-1. Python 환경에서 Secret 관리

먼저 환경변수를 로드할 수 있도록 라이브러리를 설치한다.

```bash
python -m pip install python-dotenv
```

프로젝트 구조:

```text
project/
├── main.py
├── .env
├── .env.example
└── .gitignore
```

**.env**

```dotenv
API_KEY=local-placeholder-value
DATABASE_URL=sqlite:///./local.db
```

위 값은 실제 인증정보가 아닌 학습용 예시다.

**.env.example**

```dotenv
API_KEY=your-api-key-here
DATABASE_URL=sqlite:///./local.db
```

**.gitignore**

```gitignore
.env
.env.*
!.env.example
```

### 4-2. Python에서 Secret 읽기

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.getenv("API_KEY")

if not api_key:
    raise RuntimeError("API_KEY가 설정되지 않았습니다.")

print("API 키 설정 여부:", bool(api_key))
```

이 코드는 API 키가 존재하는지만 확인하며 실제 인증정보를 출력하지 않는다.

운영 환경에서는 `.env` 파일 대신 실행 환경의 환경변수나 Secret Manager를 사용할 수 있다.

### 4-3. GitHub Actions Secrets 등록

GitHub 저장소에서 일반적으로 다음 경로를 이용한다.

1. GitHub 저장소의 `Settings`로 이동한다.
2. `Secrets and variables`를 선택한다.
3. `Actions`로 이동한다.
4. `New repository secret`을 선택한다.
5. Secret 이름과 값을 입력한다.
6. 저장한다.

예시:

```text
Name: EXTERNAL_API_KEY
Secret: 실제 인증정보
```

이 인증정보는 소스코드에 직접 작성하지 않는다.

### 4-4. GitHub Actions에서 Secret 사용

`.github/workflows/example.yml`

```yaml
name: Secret Example

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest

    steps:
      - name: Check secret configuration
        env:
          EXTERNAL_API_KEY: ${{ secrets.EXTERNAL_API_KEY }}
        run: |
          if [ -z "$EXTERNAL_API_KEY" ]; then
            echo "Required secret is missing"
            exit 1
          fi

          echo "Required secret is configured"
```

**코드 설명**

- `workflow_dispatch`: 사용자가 수동으로 실행할 수 있는 이벤트
- `secrets.EXTERNAL_API_KEY`: GitHub에 등록한 Secret 참조
- `env`: 특정 Step에 환경변수 전달
- `-z`: 문자열이 비어 있는지 확인하는 Shell 조건
- `exit 1`: Secret이 없으면 Step 실패 처리

이 예제는 실제 비밀정보를 출력하지 않는다.

단, Secret을 환경변수로 전달했다고 해서 실행 코드나 Runner가 침해되었을 때의 유출 가능성까지 사라지는 것은 아니다.

### 4-5. Secret Rotation

Rotation은 기존 인증정보를 새로운 값으로 교체하는 과정이다.

일반적인 절차는 다음과 같다.

```text
새 Secret 생성
      ↓
사용 시스템 설정 변경
      ↓
새 Secret 정상 동작 확인
      ↓
기존 Secret 비활성화
      ↓
기존 Secret 폐기
      ↓
인증 및 접근 로그 확인
```

실제 교체 순서는 서비스가 여러 인증정보를 동시에 지원하는지 여부에 따라 달라질 수 있다.

### 4-6. Secret Manager 활용

클라우드 환경에서는 전문적인 비밀정보 관리 서비스를 사용할 수 있다.

대표적인 서비스:

- AWS Secrets Manager
- Azure Key Vault
- Google Cloud Secret Manager
- HashiCorp Vault

이러한 서비스에서는 제품과 설정에 따라 접근 정책, 암호화, 감사 기록, 버전 관리, Rotation 등의 기능을 제공한다.

클라우드 환경에서는 가능한 경우 장기 API 키 대신 IAM Role이나 Workload Identity 같은 단기 자격증명 기반 접근 방식을 고려할 수 있다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 적용 예시: AI API 서버

외부 AI 서비스를 호출하는 FastAPI 서버가 있다고 가정한다.

```text
backend/
├── app/
│   └── main.py
├── .env
├── .env.example
├── .gitignore
└── README.md
```

### 5-1. 인증정보 분리

API 키를 코드에 직접 작성하지 않고 환경변수로 관리한다.

```python
import os

api_key = os.getenv("AI_API_KEY")

if not api_key:
    raise RuntimeError("AI_API_KEY가 필요합니다.")
```

### 5-2. 개발 및 운영 환경 구분

| 구분 | 권장 방식 |
|---|---|
| 개인 로컬 개발 | `.env`와 `.gitignore` |
| GitHub Actions | Repository 또는 Environment Secrets |
| AWS EC2 | IAM Role과 필요 시 AWS Secrets Manager |
| 운영 서버 | 최소 권한 기반 Secret 접근 |

실제 구성은 애플리케이션과 인프라의 요구사항에 따라 달라진다.

### 5-3. 실습 검증 항목

- 소스코드에 실제 인증정보가 없는가?
- `.env`가 Git의 추적 대상에서 제외되었는가?
- `.env.example`에는 가상의 값만 존재하는가?
- Secret이 없을 때 프로그램이 안전하게 실패하는가?
- 로그 및 API 응답에 비밀정보가 노출되지 않는가?
- 개발과 운영 인증정보가 분리되어 있는가?

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. .gitignore만으로 Secret을 보호할 수 없다

`.gitignore`는 Git이 새롭게 추적할 파일을 제외하는 설정이다.

이미 커밋한 인증정보나 다른 방식으로 노출된 Secret을 보호하지는 못한다.

### 6-2. Secret이 GitHub에 유출되었다면?

API 키가 실제로 커밋되었다면 다음 순서로 대응한다.

**① 인증정보 폐기**

해당 API 키나 토큰을 즉시 폐기하거나 비활성화한다.

**② 새 인증정보 발급**

새로운 인증정보를 생성하고 필요한 시스템에 안전하게 반영한다.

**③ 사용 기록 확인**

유출된 인증정보를 이용한 비정상 접근이나 호출 여부를 확인한다.

**④ Git 추적 대상에서 제거**

예를 들어 `.env`가 추적 중이라면 다음과 같이 처리할 수 있다.

```bash
git rm --cached .env
git commit -m "security: stop tracking environment file"
```

**⑤ 과거 Git 기록 처리**

기존 커밋에 포함된 민감정보는 별도 이력 정리 과정이 필요할 수 있다.

이력 재작성은 협업자의 저장소에 영향을 줄 수 있으므로 공식 문서를 확인하고 신중하게 진행해야 한다.

**⑥ 추가 유출 점검**

동일한 인증정보가 로그, 이슈, PR, 다른 저장소 등에 포함되어 있지 않은지 확인한다.

가장 중요한 것은 Git 기록 삭제보다 먼저 실제 인증정보를 무효화하는 것이다.

### 6-3. GitHub Secret은 완전한 보안 장치가 아니다

GitHub Actions Secrets를 사용하면 비밀정보를 워크플로 파일에 직접 작성하지 않아도 된다.

그러나 실행 중인 코드가 Secret에 접근할 수 있다면 악의적인 코드가 이를 외부로 전송할 가능성도 있다.

따라서 신뢰할 수 없는 코드를 높은 권한으로 실행하지 않아야 한다.

### 6-4. 로그에 민감정보를 출력하지 않는다

다음과 같은 코드는 피해야 한다.

```python
print(api_key)
```

GitHub Actions는 일부 Secret 값을 로그에서 마스킹할 수 있지만, 모든 형태의 노출을 완벽하게 방지한다고 가정해서는 안 된다.

로그에는 인증정보 자체가 아니라 상태, 오류 코드, 요청 식별자 등 필요한 정보만 기록하는 것이 좋다.

### 6-5. 최소 권한 원칙 적용

애플리케이션에 필요하지 않은 권한을 부여하지 않는다.

예를 들어 데이터 조회만 수행하는 서비스라면 가능할 경우 데이터베이스 계정에도 읽기 권한만 부여한다.

이렇게 하면 인증정보가 노출되었을 때 공격자가 수행할 수 있는 작업 범위를 제한할 수 있다.

### 6-6. 장기 인증정보 사용 최소화

만료되지 않는 장기 API 키는 유출 후 악용될 수 있는 기간이 길어질 수 있다.

가능하다면 짧은 유효기간의 토큰이나 자동으로 갱신할 수 있는 자격증명 방식을 사용하는 것이 좋다.

### 6-7. Secret Scanning과 Push Protection

GitHub에서는 인증정보 노출을 탐지하거나 Push 단계에서 차단하는 보안 기능을 제공한다.

**Secret Scanning**

저장소에 포함된 지원 대상 인증정보 패턴을 탐지하는 기능이다.

**Push Protection**

지원되는 Secret이 포함된 변경 사항이 Push되는 것을 차단하거나 경고하는 기능이다.

두 기능은 탐지 가능한 Secret 유형과 저장소별 지원 조건에 제한이 있으므로 모든 민감정보 노출을 막는다고 볼 수 없다.

---

## 7. 핵심 정리 (Summary)

- Secret은 API 키, 비밀번호, 토큰, 개인키 등 보호해야 하는 민감정보를 의미한다.
- Secret Management는 생성부터 저장, 접근, 교체, 폐기까지 전체 생명주기를 관리하는 활동이다.
- 비밀정보를 소스코드에 하드코딩하지 않아야 한다.
- `.env`는 편리하지만 평문 파일이므로 별도의 보안 관리가 필요하다.
- GitHub Actions에서는 Secrets 기능으로 민감한 설정을 전달할 수 있다.
- 전문적인 Secret Manager를 이용하면 접근 제어와 Rotation 등을 체계적으로 관리할 수 있다.
- 최소 권한 원칙과 개발·운영 환경 분리가 중요하다.
- 비밀정보가 유출되었다면 가장 먼저 해당 인증정보를 폐기하거나 무효화해야 한다.
- Secret Scanning과 Push Protection은 보조적인 탐지·예방 수단이다.

---

## 8. 참고 자료 (References)

- [GitHub Docs - Keeping API Credentials Secure](https://docs.github.com/en/rest/authentication/keeping-your-api-credentials-secure)
- [GitHub Docs - Using Secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
- [GitHub Docs - Removing Sensitive Data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [GitHub Docs - Secret Scanning](https://docs.github.com/en/code-security/secret-scanning)
- [AWS Secrets Manager 공식 문서](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---
