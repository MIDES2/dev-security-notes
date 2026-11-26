# Git 기본 개념 및 명령어 정리

> **한 줄 요약:** Git은 소스코드의 변경 이력을 기록하고, 이전 상태를 확인하거나 여러 개발자의 작업을 병합할 수 있도록 지원하는 분산 버전 관리 시스템이다.

## 1. 개념 (What)

### 1-1. Git이란?

Git은 파일의 변경 이력을 관리하는 **분산 버전 관리 시스템(Distributed Version Control System)**이다.

개발자가 소스코드를 수정할 때 변경된 내용을 기록하고, 필요한 경우 이전 버전으로 되돌리거나 다른 개발자가 작성한 코드와 병합할 수 있다.

Git은 각 개발자의 로컬 저장소에 프로젝트의 커밋 이력을 보관할 수 있다는 특징이 있다.

### 1-2. Git과 GitHub의 차이

| 구분 | Git | GitHub |
|---|---|---|
| 개념 | 분산 버전 관리 시스템 | Git 저장소를 호스팅하는 플랫폼 |
| 주요 역할 | 변경 이력 기록 및 관리 | 원격 저장소 제공과 협업 지원 |
| 설치 | 로컬 Git 사용 시 필요 | 웹사이트 이용만으로는 설치 불필요 |
| 인터넷 | 로컬 작업은 오프라인 가능 | 원격 기능은 네트워크 필요 |
| 주요 기능 | Commit, Branch, Merge | Pull Request, Issues, Actions |

Git은 버전 관리 자체를 수행하고, GitHub는 Git을 활용한 원격 저장소 관리와 협업 기능을 제공한다.

### 1-3. 주요 용어

| 용어 | 의미 |
|---|---|
| Repository | 프로젝트 파일과 Git 이력을 관리하는 저장소 |
| Working Directory | 파일을 실제로 수정하는 작업 공간 |
| Staging Area | 다음 커밋에 포함할 변경 사항을 준비하는 영역 |
| Commit | 특정 시점의 프로젝트 상태를 기록하는 작업 |
| Branch | 특정 커밋을 가리키는 독립적인 작업 흐름 |
| HEAD | 현재 체크아웃한 위치를 나타내는 참조 |
| Remote | 원격 Git 저장소 |
| Origin | 일반적으로 사용하는 기본 원격 저장소 이름 |
| Merge | 다른 개발 흐름의 변경 사항을 통합하는 작업 |
| Conflict | Git이 변경 사항을 자동으로 병합하지 못한 상태 |

---

## 2. 사용하는 이유 (Why)

### 2-1. 변경 이력 관리

프로젝트를 수정하다가 오류가 발생했을 때 이전 커밋과 비교해 어떤 부분이 변경되었는지 확인할 수 있다.

또한 특정 기능을 언제, 왜 수정했는지 기록할 수 있다.

### 2-2. 협업과 병렬 개발

여러 개발자가 각자의 브랜치에서 기능을 개발한 후 변경 사항을 병합할 수 있다.

예를 들어 팀 프로젝트에서 다음과 같이 작업할 수 있다.

- 백엔드 담당자: API 개발
- 프론트엔드 담당자: 사용자 인터페이스 개발
- AI 담당자: 모델 연동 기능 개발

Git을 사용하면 작업 내역을 구분하고 필요한 변경 사항을 통합할 수 있다.

### 2-3. 실험과 복구

새로운 기능을 별도 브랜치에서 실험하거나, 문제가 있는 변경 사항을 이전 상태로 되돌릴 수 있다.

다만 복구 가능 여부는 변경 사항이 커밋되었는지, 어떤 명령어를 사용했는지 등에 따라 달라진다.

---

## 3. 동작 원리 (How)

### 3-1. Git의 기본 구조

```text
Working Directory
       │
       │ git add
       ▼
  Staging Area
       │
       │ git commit
       ▼
Local Repository
       │
       │ git push
       ▼
Remote Repository
     (GitHub)
```

각 영역은 다음 역할을 한다.

**① Working Directory**

개발자가 실제로 파일을 수정하는 공간이다.

**② Staging Area**

다음 커밋에 포함할 변경 사항을 선택하는 공간으로, Git에서는 Index라고도 한다.

**③ Local Repository**

커밋과 브랜치 등의 Git 데이터가 저장되는 로컬 저장소다.

**④ Remote Repository**

GitHub 같은 원격 서버에 있는 Git 저장소다.

### 3-2. 파일 상태

Git은 파일의 변경 상태를 구분해 관리한다.

| 상태 | 설명 |
|---|---|
| Untracked | Git이 아직 추적하지 않는 파일 |
| Unmodified | 현재 커밋과 비교해 변경되지 않은 추적 파일 |
| Modified | 마지막으로 기록된 상태와 비교해 수정된 파일 |
| Staged | 다음 커밋에 포함하도록 준비한 변경 사항 |

예를 들어 새 파일을 생성하면 처음에는 Untracked 상태일 수 있다.

`git add`로 추가하면 Staging Area에 등록되고, `git commit`으로 해당 내용을 로컬 저장소에 기록한다.

---

## 4. 사용 방법 (Usage)

### 4-1. Git 설치 확인

```bash
git --version
```

설치된 Git 버전이 출력되면 Git 명령어를 사용할 수 있다.

### 4-2. 사용자 정보 설정

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Git 커밋 작성자 정보에 사용할 이름과 이메일을 설정한다.

GitHub 계정과 연결해 사용할 경우 GitHub의 비공개 이메일 주소를 선택할 수도 있다.

### 4-3. 저장소 생성

새로운 디렉터리에서 Git을 시작하는 방법:

```bash
git init
```

기본 브랜치 이름을 `main`으로 지정하려면 다음과 같이 실행할 수 있다.

```bash
git init -b main
```

이미 존재하는 GitHub 저장소를 가져오는 방법:

```bash
git clone https://github.com/OWNER/REPOSITORY.git
```

- `init`: 현재 디렉터리에 새 Git 저장소 생성
- `clone`: 기존 저장소의 데이터를 복제

기존 GitHub 저장소를 Clone했다면 일반적으로 다시 `git init`을 실행할 필요가 없다.

### 4-4. 상태 확인

```bash
git status
```

현재 브랜치와 변경 파일, Staging Area 상태 등을 확인한다.

### 4-5. 변경 사항 추가

특정 파일만 추가:

```bash
git add README.md
```

현재 디렉터리와 하위 경로의 변경 사항 추가:

```bash
git add .
```

`git add .`는 삭제된 파일의 변경 사항도 포함할 수 있으므로, 실행 전에 `git status`로 작업 내용을 확인하는 것이 좋다.

### 4-6. 커밋 생성

```bash
git commit -m "docs: add Git basics"
```

현재 Staging Area에 준비된 변경 사항을 하나의 커밋으로 기록한다.

커밋 메시지는 변경한 목적을 이해할 수 있도록 작성하는 것이 좋다.

예시:

| 메시지 | 의미 |
|---|---|
| `feat: add login API` | 새로운 기능 추가 |
| `fix: resolve authentication error` | 오류 수정 |
| `docs: update README` | 문서 수정 |
| `refactor: simplify validation` | 기능 유지 상태의 코드 구조 개선 |
| `test: add API tests` | 테스트 추가 |

이러한 접두사 사용은 널리 사용되는 커밋 메시지 규칙의 예시이며 Git에서 강제하는 문법은 아니다.

### 4-7. GitHub에 업로드

```bash
git push -u origin main
```

- `push`: 로컬 커밋을 원격 저장소로 전송
- `origin`: 원격 저장소 이름
- `main`: 업로드할 브랜치
- `-u`: 해당 원격 브랜치를 업스트림 추적 대상으로 설정

`origin` 원격 저장소가 이미 등록되어 있어야 하며, 해당 브랜치에 Push할 권한이 필요하다.

### 4-8. 원격 변경 사항 가져오기

```bash
git fetch origin
```

원격 저장소의 최신 커밋과 참조 정보를 가져오지만, 현재 작업 브랜치에 자동으로 병합하지는 않는다.

```bash
git pull --ff-only
```

원격 변경 사항을 가져온 뒤 현재 브랜치를 Fast-forward 방식으로 업데이트한다.

Fast-forward가 불가능하면 병합 커밋을 자동으로 만들지 않고 작업을 중단한다.

일반적인 `git pull`은 설정과 옵션에 따라 Fetch 이후 Merge 또는 Rebase를 수행할 수 있다.

### 4-9. 변경 내역 확인

커밋 이력 확인:

```bash
git log --oneline --graph --decorate --all
```

작업 디렉터리의 아직 Staging되지 않은 변경 사항 확인:

```bash
git diff
```

Staging Area에 추가된 변경 사항 확인:

```bash
git diff --staged
```

---

## 5. 실제 프로젝트 적용 (Practice)

### 실습: GitHub 학습 문서 업로드

다음과 같은 개인 학습 저장소가 있다고 가정한다.

```text
dev-security-notes/
├── README.md
└── 01-Git-GitHub/
    └── git-basics.md
```

### 5-1. 변경 내용 확인

```bash
git status
```

### 5-2. 작성한 문서 추가

```bash
git add 01-Git-GitHub/git-basics.md
```

### 5-3. 커밋

```bash
git commit -m "docs: add Git fundamentals"
```

### 5-4. Push

```bash
git push
```

Push가 성공하면 GitHub에서 커밋 내역과 업로드된 Markdown 파일을 확인할 수 있다.

위 과정은 실습 예시이며, 실제 성공 여부는 직접 실행한 결과를 통해 확인해야 한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. git add와 git commit은 다르다

- `git add`: 변경 사항을 Staging Area에 준비
- `git commit`: 준비된 변경 사항을 커밋으로 기록
- `git push`: 로컬 커밋을 원격 저장소로 전송

`git add`만 실행했다고 GitHub에 업로드되는 것은 아니다.

### 6-2. git fetch와 git pull의 차이

| 명령어 | 동작 |
|---|---|
| `git fetch` | 원격 변경 사항을 가져오되 현재 브랜치에는 자동 반영하지 않음 |
| `git pull` | 원격 변경 사항을 가져오고 현재 브랜치에 통합 |

협업 중에는 `fetch`로 변경 내용을 확인한 뒤 통합하는 방법을 사용할 수 있다.

### 6-3. 변경 사항 되돌리기

Git에는 변경 사항을 되돌리는 여러 방법이 있다.

**① git restore**

작업 디렉터리 파일의 변경 내용을 되돌릴 때 사용한다.

```bash
git restore README.md
```

이 명령은 해당 파일의 Staging되지 않은 변경 사항을 버릴 수 있으므로 주의해야 한다.

**② git restore --staged**

Staging Area에서 파일의 변경 사항을 제외한다.

```bash
git restore --staged README.md
```

일반적으로 작업 디렉터리의 수정 내용은 유지된다.

**③ git revert**

기존 커밋의 변경 사항을 반대로 적용하는 새로운 커밋을 생성한다.

```bash
git revert <commit-hash>
```

이미 공유된 브랜치에서 특정 커밋의 변경 사항을 취소할 때 유용하다.

**④ git reset**

브랜치의 현재 위치를 다른 커밋으로 이동시키는 명령어다.

```bash
git reset --soft HEAD~1
```

위 명령은 최근 커밋 하나를 되돌리되 변경 사항은 Staging Area에 남기는 예시다.

반면 `git reset --hard`는 추적 파일의 로컬 변경 사항을 잃게 할 수 있으므로 매우 주의해야 한다.

### 6-4. Push가 거부되는 경우

원격 브랜치에 로컬에 없는 커밋이 존재하거나 브랜치 보호 규칙으로 인해 Push가 거부될 수 있다.

이 경우 원격 상태와 오류 메시지를 확인한 뒤 Fetch, Merge, Rebase 또는 Pull Request 등의 적절한 방법을 선택해야 한다.

무조건 `--force`를 사용하는 것은 피해야 한다.

### 6-5. 민감정보를 커밋하지 않도록 주의

공개 저장소에 실제 API 키, 비밀번호, 인증 토큰 등을 추가하지 않아야 한다.

`.gitignore`를 설정하고 커밋 전에 변경 사항을 확인해야 한다.

---

## 7. 핵심 정리 (Summary)

- Git은 변경 이력을 관리하는 분산 버전 관리 시스템이다.
- GitHub는 Git 저장소를 호스팅하고 협업 기능을 제공하는 플랫폼이다.
- Git의 기본 흐름은 `Working Directory → Staging Area → Local Repository → Remote Repository`이다.
- `add`, `commit`, `push`는 각각 다른 작업이다.
- `fetch`는 원격 변경 사항을 가져오고, `pull`은 현재 브랜치에 통합하는 과정까지 수행한다.
- `restore`, `reset`, `revert`는 목적과 변경 이력에 미치는 영향이 다르다.
- 명령어 실행 전 `git status`와 `git diff`로 변경 사항을 확인하는 습관이 중요하다.

---

## 8. 참고 자료 (References)

- [Git 공식 문서](https://git-scm.com/docs)
- [Pro Git - Getting Started](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)
- [Pro Git - Git Basics](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository)
- [GitHub Docs - Git 시작하기](https://docs.github.com/en/get-started/using-git/about-git)

---
