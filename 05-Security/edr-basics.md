# EDR 기본 개념 및 탐지·대응 원리 정리

> **한 줄 요약:** EDR(Endpoint Detection and Response)은 PC와 서버 등 엔드포인트에서 발생하는 행위를 수집·분석해 의심스러운 활동을 탐지하고, 보안 담당자가 위협을 조사하고 대응할 수 있도록 지원하는 보안 기술이다.

## 1. 개념 (What)

### 1-1. EDR이란?

EDR은 Endpoint Detection and Response의 약자로, 엔드포인트에서 발생하는 보안 이벤트를 수집하고 분석해 위협을 탐지하며 대응을 지원하는 보안 솔루션이다.

엔드포인트(Endpoint)는 기업 네트워크에 연결된 PC, 노트북, 서버 등의 단말을 의미한다.

EDR은 이러한 단말에서 발생하는 프로세스 실행, 파일 변경, 네트워크 연결 등의 이벤트를 분석해 악성 행위의 가능성을 확인한다.

EDR의 핵심 기능은 다음과 같다.

- 엔드포인트 활동 모니터링
- 보안 이벤트 수집 및 저장
- 의심스러운 행위 탐지
- 경보 생성 및 위험도 평가
- 프로세스 및 파일 활동 조사
- 위협 대응 및 단말 격리
- 침해 사고 분석 지원

EDR은 특정 악성코드 파일의 탐지뿐 아니라 공격 과정에서 나타나는 행위와 이벤트 간 관계를 분석하는 데 활용될 수 있다.

### 1-2. 주요 보안 용어

| 용어 | 의미 |
|---|---|
| Endpoint | PC, 서버 등 보안 관리 대상 단말 |
| Agent | 엔드포인트에서 이벤트를 수집하거나 대응 작업을 수행하는 프로그램 |
| Telemetry | 분석을 위해 수집하는 시스템 활동 및 상태 정보 |
| IOC | 침해 여부를 판단하는 데 참고하는 파일 해시, IP 주소 등의 지표 |
| IOA | 공격 행위나 공격 시도를 나타내는 행동 기반 지표 |
| Detection Rule | 특정 조건에 해당하는 활동을 탐지하기 위한 규칙 |
| Alert | 탐지 조건이 충족되었을 때 생성되는 경보 |
| Process Tree | 부모·자식 프로세스 관계를 나타내는 구조 |
| Triage | 경보를 초기 분류하고 우선순위를 결정하는 과정 |
| Containment | 침해 확산을 막기 위한 격리 및 제한 조치 |
| Remediation | 위협의 원인과 영향을 제거하거나 복구하는 활동 |
| False Positive | 정상 행위를 악성으로 잘못 탐지하는 오탐 |
| False Negative | 실제 악성 행위를 탐지하지 못하는 미탐 |

### 1-3. AV, EPP, EDR, XDR의 차이

| 구분 | 주요 목적 | 주요 특징 |
|---|---|---|
| AV | 악성코드 탐지 및 차단 | 파일 및 악성 행위 검사 |
| EPP | 엔드포인트 위협 예방 | 여러 예방 기능을 통합 |
| EDR | 엔드포인트 위협 탐지·조사·대응 | 이벤트 추적, 분석, 대응 |
| XDR | 여러 보안 영역의 탐지 정보 연계 | 엔드포인트, 네트워크, 클라우드 등의 정보 상관분석 |

현대적인 보안 제품에서는 이러한 기능이 서로 중복되거나 통합되어 제공될 수 있다.

따라서 특정 제품이 AV 또는 EDR로 분류된다고 다른 기능이 반드시 없다고 볼 수는 없다.

---

## 2. 사용하는 이유 (Why)

### 2-1. 악성코드 파일 탐지만으로 부족한 경우

공격자는 정상적인 시스템 도구나 관리 프로그램을 악용할 수 있다.

예를 들어 정상적인 PowerShell 프로세스라도 어떤 프로그램에서 실행되었는지, 어떤 인자를 사용했는지, 어떤 네트워크 연결을 생성했는지에 따라 조사 필요성이 달라진다.

따라서 파일 자체만 확인하는 것보다 실행 맥락과 후속 행위를 함께 분석하는 것이 중요하다.

### 2-2. 침해 사고의 원인 조사

EDR이 충분한 이벤트를 수집하고 보존하면 보안 담당자는 다음 사항을 조사할 수 있다.

- 어떤 프로그램이 최초 실행되었는가?
- 부모 프로세스는 무엇이었는가?
- 어떤 파일을 생성하거나 변경했는가?
- 어떤 네트워크 주소와 연결했는가?
- 다른 프로세스와 어떤 관계가 있었는가?
- 탐지 전후 어떤 활동이 발생했는가?

이를 통해 개별 경보뿐 아니라 공격 흐름을 파악할 수 있다.

### 2-3. 공격 확산 방지

침해가 의심되는 엔드포인트에서 공격 활동이 지속되면 피해가 확산될 수 있다.

EDR 제품은 지원 기능과 정책에 따라 다음 조치를 수행할 수 있다.

- 특정 프로세스 종료
- 악성 파일 격리
- 단말 네트워크 격리
- 악성 실행 차단
- 추가 분석 자료 수집

단, 대응 기능과 자동화 수준은 제품 및 라이선스에 따라 다르다.

### 2-4. 보안 담당자의 조사 효율 향상

EDR은 대량의 이벤트에서 의심스러운 행위를 찾아 경보를 생성할 수 있다.

또한 이벤트를 시간순으로 정리하거나 관련된 프로세스의 연결 관계를 제공해 사고 분석을 지원한다.

다만 경보가 너무 많거나 오탐이 발생하면 분석 부담이 커질 수 있다.

---

## 3. 동작 원리 (How)

### 3-1. EDR의 기본 처리 흐름

```text
엔드포인트 활동 발생
        ↓
EDR Agent 이벤트 수집
        ↓
이벤트 정규화 및 저장
        ↓
탐지 엔진 분석
        ↓
위험도 평가 및 경보 생성
        ↓
보안 담당자 조사
        ↓
악성 여부 판단
        ↓
대응 조치 결정
        ↓
격리 / 차단 / 종료 / 추가 조사
        ↓
결과 기록 및 탐지 정책 개선
```

모든 EDR 제품이 위와 같은 순서로만 작동하는 것은 아니다.

실제 제품에서는 일부 탐지와 차단이 엔드포인트에서 즉시 수행되거나, 서버 분석과 자동 대응이 병렬적으로 진행될 수 있다.

### 3-2. 이벤트 수집

EDR에서 수집할 수 있는 대표적인 데이터는 다음과 같다.

| 이벤트 유형 | 수집 가능한 정보 | 분석 목적 |
|---|---|---|
| Process | 프로세스명, PID, 부모 PID, 명령줄 | 비정상적인 실행 관계 확인 |
| File | 파일 생성·수정·삭제, 해시 | 파일 변경 및 악성코드 조사 |
| Network | 연결 대상 IP, 포트, 프로세스 | 의심스러운 통신 확인 |
| Registry | 레지스트리 변경 | Windows 설정 및 지속성 관련 행위 조사 |
| Module | 로드된 DLL 또는 라이브러리 | 비정상적인 모듈 로드 조사 |
| User | 사용자 및 실행 권한 정보 | 행위 주체와 권한 확인 |
| Service | 서비스 생성 및 변경 | 서비스 기반 실행 및 지속성 조사 |

실제 수집 가능 여부와 세부 수준은 운영체제, 제품, 센서 설정 및 권한에 따라 다르다.

### 3-3. 프로세스 트리(Process Tree)

프로세스 트리는 프로세스 간 부모·자식 관계를 나타낸다.

학습용 예시:

```text
explorer.exe
    │
    └── cmd.exe
          │
          └── powershell.exe
```

이 구조만으로 악성 여부를 판단할 수는 없다.

하지만 실제 경보가 발생했다면 다음 정보를 추가로 확인할 수 있다.

- 부모 프로세스가 생성된 경위
- 명령줄 인자
- 실행 파일의 서명
- 실행한 사용자
- 파일 및 네트워크 후속 행위
- 조직에서 허용한 관리 작업 여부

### 3-4. 탐지 방식

**① 시그니처 및 IOC 기반 탐지**

알려진 악성 파일 해시, 네트워크 주소 등과 일치하는지 확인하는 방식이다.

장점:
- 알려진 위협을 비교적 명확하게 식별할 수 있다.

한계:
- 새로운 변종이나 변경된 지표를 놓칠 수 있다.

**② 행위 기반 탐지**

프로세스 실행 관계, 파일 변경, 네트워크 연결 등의 행위를 분석하는 방식이다.

장점:
- 단순 파일 해시만으로 식별하기 어려운 활동을 탐지하는 데 도움이 된다.

한계:
- 정상 관리 작업과 공격 행위를 구분하기 어려운 경우 오탐이 발생할 수 있다.

**③ 통계 및 머신러닝 기반 탐지**

과거 활동 패턴과 현재 이벤트를 비교하거나 학습된 모델로 이상 징후를 평가하는 방식이다.

장점:
- 고정된 규칙으로 설명하기 어려운 패턴을 분석할 수 있다.

한계:
- 데이터 품질, 환경 변화, 모델 편향, 설명 가능성 등의 문제가 존재할 수 있다.

실제 EDR 제품은 여러 탐지 방식을 함께 사용할 수 있다.

### 3-5. 오탐과 미탐

**False Positive — 오탐**

정상적인 행위를 악성으로 잘못 판단하는 경우다.

예를 들어 정상적인 IT 관리 스크립트를 악성 행위로 탐지하는 상황이다.

**False Negative — 미탐**

실제로 악성 행위가 발생했지만 탐지하지 못하는 경우다.

오탐을 무조건 줄이도록 탐지 기준을 완화하면 미탐이 증가할 수도 있으므로, 두 지표와 탐지 목적을 함께 고려해야 한다.

---

## 4. 사용 방법 (Usage)

### 4-1. 미니 EDR의 학습용 구조

EDR 동작을 이해하기 위한 간단한 프로젝트를 다음과 같이 구성할 수 있다.

```text
mini-edr/
├── collector/
│   └── event_collector.py
├── detector/
│   └── rule_engine.py
├── responder/
│   └── response_manager.py
├── storage/
│   └── event_store.py
├── tests/
│   └── test_rules.py
├── config/
│   └── rules.json
├── main.py
└── README.md
```

각 모듈의 역할은 다음과 같다.

| 모듈 | 역할 |
|---|---|
| Collector | 엔드포인트 이벤트 수집 |
| Detector | 수집된 이벤트의 탐지 규칙 평가 |
| Responder | 탐지 결과에 따른 대응 절차 관리 |
| Storage | 이벤트 및 경보 저장 |
| Tests | 탐지 및 대응 로직 검증 |

### 4-2. 이벤트 데이터 설계

학습용 프로세스 이벤트는 다음과 같이 표현할 수 있다.

```json
{
  "event_type": "process_start",
  "timestamp": "2026-11-26T10:00:00Z",
  "hostname": "LAB-PC-01",
  "process_name": "powershell.exe",
  "pid": 4321,
  "parent_process": "cmd.exe",
  "parent_pid": 1234,
  "command_line": "powershell.exe -File maintenance.ps1",
  "user": "lab-user"
}
```

이 데이터는 실제 시스템에서 수집한 로그가 아닌 가상 예시다.

실제 시스템에서는 프로세스가 짧은 시간 안에 종료되거나 PID가 재사용될 수 있으므로 PID만으로 프로세스를 식별하지 않아야 한다.

프로세스 시작 시각, 장치 식별자 등 추가 정보를 함께 활용하는 것이 좋다.

### 4-3. 간단한 탐지 규칙 예시

학습용 탐지 규칙:

```python
def detect_event(event: dict) -> dict:
    process = event.get("process_name", "").lower()
    parent = event.get("parent_process", "").lower()

    suspicious_relation = (
        process == "powershell.exe"
        and parent == "winword.exe"
    )

    if suspicious_relation:
        return {
            "detected": True,
            "severity": "medium",
            "reason": "Office process spawned PowerShell"
        }

    return {
        "detected": False,
        "severity": "none",
        "reason": "No rule matched"
    }
```

**코드 설명**

- 프로세스명과 부모 프로세스명을 확인한다.
- Word 프로세스가 PowerShell을 실행한 경우 규칙을 충족한 것으로 판단한다.
- 탐지 여부와 사유를 반환한다.

이 규칙은 공격 가능성을 조사하기 위한 단순한 학습 예시다.

실제 보안 환경에서는 부모 프로세스 관계 하나만으로 악성 여부를 판단할 수 없으며, 명령줄, 사용자, 후속 행위 등 추가 정보가 필요하다.

### 4-4. 가상 이벤트로 탐지 테스트

```python
from detector.rule_engine import detect_event

sample_event = {
    "process_name": "powershell.exe",
    "parent_process": "winword.exe"
}

result = detect_event(sample_event)

print(result)
```

규칙에 해당하는 가상 이벤트를 입력하면 다음과 같은 결과를 예상할 수 있다.

```json
{
  "detected": true,
  "severity": "medium",
  "reason": "Office process spawned PowerShell"
}
```

실제 파일을 실행하거나 악성코드를 사용하는 것이 아니라, 미리 작성한 이벤트 데이터를 이용해 탐지 로직을 테스트하는 방식이다.

### 4-5. 단위 테스트 작성

**tests/test_rules.py**

```python
from detector.rule_engine import detect_event


def test_suspicious_relation():
    event = {
        "process_name": "powershell.exe",
        "parent_process": "winword.exe"
    }

    result = detect_event(event)

    assert result["detected"] is True
    assert result["severity"] == "medium"


def test_normal_relation():
    event = {
        "process_name": "notepad.exe",
        "parent_process": "explorer.exe"
    }

    result = detect_event(event)

    assert result["detected"] is False
```

프로젝트 루트에서 다음 명령어로 테스트를 실행한다.

```bash
python -m pytest
```

### 4-6. 경보 생성

탐지된 이벤트는 분석에 필요한 정보를 포함한 경보로 정리할 수 있다.

```json
{
  "alert_id": "ALERT-0001",
  "hostname": "LAB-PC-01",
  "severity": "medium",
  "rule_id": "RULE-001",
  "reason": "Office process spawned PowerShell",
  "status": "new"
}
```

실제 운영 환경에서는 경보 중복 처리, 시간 정보, 관련 이벤트, 조사 상태 등의 추가 정보가 필요하다.

### 4-7. 대응 기능

EDR은 정책과 권한에 따라 다양한 대응 기능을 제공할 수 있다.

| 대응 방식 | 설명 | 고려사항 |
|---|---|---|
| Alert Only | 경보만 생성 | 담당자의 조사 필요 |
| Process Termination | 의심 프로세스 종료 | 정상 업무 중단 가능성 |
| File Quarantine | 파일 격리 | 정상 파일의 오탐 가능성 |
| Device Isolation | 단말 네트워크 연결 제한 | 업무 및 원격 관리 영향 |
| Manual Review | 담당자가 조사 후 결정 | 대응 지연 가능성 |

학습용 미니 EDR에서는 실제 프로세스 종료나 네트워크 차단을 구현하기 전에 대응 요청을 기록하는 시뮬레이션 방식으로 안전하게 검증할 수 있다.

---

## 5. 실제 프로젝트 적용 (Practice)

### 5-1. 미니 EDR 개발 목표

EDR의 전체 기능을 처음부터 구현하기보다 다음 순서로 개발할 수 있다.

**1단계 — 이벤트 수집**

- 프로세스 생성 정보 수집
- 프로세스명, PID, 부모 프로세스 정보 정리
- 이벤트 발생 시간 기록

**2단계 — 탐지**

- 규칙 기반 탐지 엔진 구현
- 정상 이벤트와 의심 이벤트 구분
- 탐지 사유 기록

**3단계 — 경보**

- 경보 ID 생성
- 위험도 분류
- 이벤트 및 경보 저장
- 중복 경보 처리

**4단계 — 대응**

- 대응 정책 설계
- 관리자 승인 절차
- 모의 프로세스 종료 및 격리 요청 기록
- 실제 조치 전 안전성 검증

**5단계 — 평가**

- 정상 데이터 테스트
- 의심 이벤트 테스트
- 오탐 및 미탐 확인
- 이벤트 누락 및 처리 성능 측정

### 5-2. 시스템 아키텍처 예시

```text
Windows Endpoint
        ↓
Event Collector
        ↓
Event Normalizer
        ↓
Detection Engine
        ↓
Alert Generator
        ↓
Event / Alert Storage
        ↓
Dashboard
        ↓
Security Analyst
        ↓
Response Policy
        ↓
Response Agent
```

위 구조는 학습용 설계이며 실제 EDR의 기능과 보안 요구사항을 모두 구현한 것은 아니다.

### 5-3. Windows 이벤트 수집 기술

Windows 환경에서 시스템 활동을 수집하는 데 활용할 수 있는 기술은 다음과 같다.

| 기술 | 주요 용도 |
|---|---|
| Windows Event Log | 운영체제 및 애플리케이션 이벤트 |
| Sysmon | 프로세스, 파일, 네트워크 등 다양한 시스템 이벤트 |
| ETW | Windows 이벤트 추적 프레임워크 |
| WMI | Windows 관리 정보 조회 및 일부 이벤트 처리 |

각 기술은 수집 가능한 정보, 권한, 설정 방법, 성능 부담이 다르다.

실제 수집 기능을 구현할 때는 운영체제 지원 범위와 이벤트 누락 가능성 등을 확인해야 한다.

### 5-4. MITRE ATT&CK 연계

MITRE ATT&CK은 공격자의 전술과 기술을 체계적으로 정리한 지식 기반이다.

EDR에서 탐지한 이벤트를 ATT&CK 기술과 연결하면 어떤 공격 행위를 탐지하려는 규칙인지 설명하는 데 도움이 된다.

예를 들어 PowerShell 실행 관련 행위는 상황에 따라 다음 기술과 연결될 수 있다.

- **T1059.001 — PowerShell:** PowerShell을 이용한 명령 또는 스크립트 실행

단순히 `powershell.exe`가 실행되었다는 사실만으로 해당 이벤트가 실제 공격이라고 단정할 수는 없다.

정확한 매핑을 위해서는 명령 내용, 실행 목적, 주변 이벤트 등 근거가 필요하다.

### 5-5. 탐지 성능 평가

가상 테스트 데이터에 정답 라벨이 존재한다면 다음 지표를 계산할 수 있다.

| 지표 | 의미 |
|---|---|
| TP | 실제 악성 이벤트를 악성으로 탐지 |
| FP | 정상 이벤트를 악성으로 잘못 탐지 |
| TN | 정상 이벤트를 정상으로 분류 |
| FN | 실제 악성 이벤트를 놓침 |
| Precision | 악성으로 탐지한 결과 중 실제 악성 비율 |
| Recall | 실제 악성 이벤트 중 탐지한 비율 |

**Precision(정밀도)**

\[
Precision=\frac{TP}{TP+FP}
\]

**Recall(재현율)**

\[
Recall=\frac{TP}{TP+FN}
\]

**False Positive Rate(오탐률)**

\[
FPR=\frac{FP}{FP+TN}
\]

실제 운영에서는 탐지 규칙마다 경보의 중요도와 피해 가능성이 달라지므로 단순 정확도뿐 아니라 운영 부담과 탐지 범위도 함께 평가해야 한다.

---

## 6. 주의사항 및 문제 해결 (Troubleshooting)

### 6-1. 이벤트 수집이 완전하지 않을 수 있다

EDR 센서는 권한, 운영체제 버전, 설정, 시스템 부하 등에 따라 일부 이벤트를 수집하지 못할 수 있다.

따라서 이벤트 누락 가능성과 수집 범위를 확인해야 한다.

### 6-2. 정상 행위도 악성으로 탐지될 수 있다

관리자가 사용하는 PowerShell 스크립트나 정상적인 자동화 도구도 탐지 조건에 해당할 수 있다.

단순히 특정 프로그램이 실행되었다는 이유만으로 악성으로 판단해서는 안 된다.

### 6-3. 자동 대응은 업무 중단을 유발할 수 있다

정상 프로세스를 종료하거나 네트워크를 격리하면 서비스 장애가 발생할 수 있다.

따라서 실제 자동 대응을 구현할 때는 다음 사항을 고려해야 한다.

- 위험도 기반 정책
- 관리자 승인 여부
- 중요 업무 시스템 예외 정책
- 대응 로그
- 복구 절차
- 오탐 발생 시 대응 방법

### 6-4. EDR이 모든 공격을 탐지할 수는 없다

EDR은 강력한 탐지·조사 수단이지만 모든 공격을 차단하는 것은 아니다.

센서의 가시성 밖에서 발생한 행위, 수집되지 않은 이벤트, 새로운 우회 기법 등은 탐지하기 어려울 수 있다.

따라서 EDR은 네트워크 보안, 접근 통제, 백업, 취약점 관리 등 다른 보안 통제와 함께 사용해야 한다.

### 6-5. 로그에 민감정보가 포함될 수 있다

명령줄 인자, 파일 경로, 사용자 정보 등에는 민감정보가 포함될 수 있다.

따라서 이벤트 수집 단계에서 다음 사항을 고려해야 한다.

- 필요한 데이터만 수집
- 접근 권한 제한
- 저장 데이터 보호
- 보존 기간 설정
- 민감정보 마스킹
- 안전한 로그 전송

### 6-6. 미니 EDR과 상용 EDR의 차이

학습용 프로젝트에서 이벤트 수집과 탐지 규칙을 구현했다고 해서 상용 EDR과 동일한 수준의 기능을 제공한다고 볼 수 없다.

상용 EDR은 일반적으로 대규모 단말 관리, 다양한 탐지 기법, 운영체제별 센서, 위협 조사, 안정적인 대응 기능, 관리 콘솔 등을 포함할 수 있다.

따라서 개인 프로젝트의 구현 범위와 한계를 명확하게 기록해야 한다.

### 6-7. 안전한 테스트 환경 사용

EDR을 학습할 때는 실제 업무용 PC나 운영 서버에 영향을 주지 않도록 주의해야 한다.

- 가상머신 사용
- 가상 이벤트 데이터 우선 활용
- 테스트 환경과 운영 환경 분리
- 네트워크 설정 확인
- 실험 전 스냅샷 확보
- 위험한 자동 조치의 기본 비활성화

---

## 7. 핵심 정리 (Summary)

- EDR은 엔드포인트에서 발생하는 이벤트를 수집·분석해 위협을 탐지하고 조사·대응을 지원하는 보안 기술이다.
- 주요 데이터는 프로세스, 파일, 네트워크, 사용자, 시스템 이벤트 등이다.
- EDR은 시그니처, 행위 기반 규칙, 통계 및 머신러닝 등 다양한 탐지 방식을 활용할 수 있다.
- 프로세스 트리는 실행 관계를 분석하는 데 중요한 정보다.
- 탐지된 이벤트는 경보로 관리되며 담당자가 추가 조사를 수행할 수 있다.
- 오탐과 미탐은 서로 다른 문제이며 탐지 정책과 운영 환경을 함께 고려해야 한다.
- 자동 대응은 피해를 줄일 수 있지만 정상 업무를 중단시킬 위험도 있다.
- MITRE ATT&CK을 활용해 탐지 규칙과 공격 기술을 연결할 수 있다.
- 미니 EDR 프로젝트에서는 이벤트 수집, 탐지, 경보, 대응 기능을 단계적으로 구현하는 것이 적절하다.
- 실제 상용 EDR과 학습용 구현의 기능 및 한계를 구분해야 한다.

---

## 8. 참고 자료 (References)

- [Microsoft Learn - Endpoint Detection and Response Overview](https://learn.microsoft.com/en-us/defender-endpoint/overview-endpoint-detection-response)
- [Microsoft Learn - Investigate Devices](https://learn.microsoft.com/en-us/defender-endpoint/investigate-machines)
- [Microsoft Learn - Respond to Device Alerts](https://learn.microsoft.com/en-us/defender-endpoint/respond-machine-alerts)
- [MITRE ATT&CK 공식 사이트](https://attack.mitre.org/)
- [MITRE ATT&CK - PowerShell T1059.001](https://attack.mitre.org/techniques/T1059/001/)
- [Microsoft Sysmon 공식 문서](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [MITRE - 11 Strategies of a World-Class Cybersecurity Operations Center](https://www.mitre.org/sites/default/files/2022-04/11-strategies-of-a-world-class-cybersecurity-operations-center.pdf)

---
