# Harness 개발 방식

MoodFit v3의 코드는 대부분 AI Agent가 썼습니다. 그렇다고 Agent에게 "알아서 만들어 줘"라고 하지 않았습니다. **무엇을, 어떤 범위에서, 어떤 기준으로 만들지를 문서와 규칙으로 정하고, 자동으로 검증하고, 사람이 승인하는 틀**을 먼저 만들었습니다. 이 틀을 Harness라고 부릅니다.

```text
명세 ──▶ 규칙 ──▶ 계획 ──▶ 사람의 승인 ──▶ Task ──▶ 구현 ──▶ 검증 ──▶ 검토 ──▶ 기록
```

## 역할

| 역할 | 누가 | 하는 일 | 못 하는 일 |
|---|---|---|---|
| 실행 | Codex | Task에 허용된 경로 안에서 코드와 문서를 고침 | 범위 밖 수정, 임의로 Task 시작, 결정 |
| 검토 | Claude | 읽기 전용으로 변경과 검증 결과를 검토하고 판정 | 코드 수정, 승인 대행 |
| 조율 | Orchestrator(Script) | 실행 → 검사 → 검증 → 검토 순서를 정해진 대로 진행 | 권한 확대, 승인 건너뛰기 |
| 승인 | 사람 | Task 실행 지시, 결정, Merge | - |

실행과 검토를 **서로 다른 Agent**가 맡습니다. 쓴 쪽이 스스로 검토하지 않습니다. AI의 "통과" 판정은 사람의 승인을 대신하지 않습니다.

## Task 하나가 지나가는 길

```text
Task 문서 + Contract
      │
      ▼
 ① Preflight ── 도구 Version, 로그인, 작업 공간 확인
      ▼
 ② 실행 ─────── Codex가 격리된 작업 복사본에서 구현
      ▼
 ③ Guard ────── 허용 경로 밖을 고쳤는가? 비밀 값이 들어갔는가?
      ▼
 ④ Verify ───── Test, Build, Smoke Test (Agent Sandbox 밖에서 실행)
      ▼
 ⑤ Review ───── Claude가 읽기 전용으로 검토 → PASS / CHANGES_REQUIRED / BLOCKED
      ▼
 ⑥ Git ──────── Commit, Push, Draft PR
      ▼
   사람이 화면과 PR을 확인하고 Squash Merge ──▶ 자동 배포
```

- 검토가 "수정 필요"면 지적 사항을 실행 Agent에게 돌려보내 다시 고칩니다(최대 3회).
- 어느 단계든 실패하면 **멈춥니다.** 자동으로 넘어가지 않습니다.

## Task Contract

Task마다 기계가 읽는 Contract(`harness/tasks/TASK-0NN.json`)가 있습니다.

```json
{
  "id": "TASK-066",
  "allowed_paths": ["frontend/src/", "docs/07-TASKS.md", "prompts/"],
  "forbidden_paths": ["backend/", "infra/", ".github/", "frontend/package.json"],
  "verify": [
    { "command": ["bash", "scripts/verify.sh"] },
    { "command": ["git", "diff", "--check"] }
  ],
  "max_review_cycles": 3
}
```

Agent가 허용 경로 밖의 파일을 하나라도 고치면 Guard 단계에서 멈춥니다. "화면만 고치는 Task"가 Backend나 배포 설정을 건드릴 수 없습니다.

## Gate: 사람이 결정하는 것

| Gate | 대상 | 예 |
|---|---|---|
| Gate A | 기술 Version | Spring Boot, Node.js Version |
| Gate B | 제품 규칙 | Score 계산, 긴장도 기준, 체험 계정에 평가 허용 |
| Gate C | Dependency, 검증 도구, CI / CD 동작 | 새 Library, CI가 일부 Job을 건너뛰게 하기 |
| 비용 / 파괴 | AWS Resource 생성과 삭제 | Stack 생성, 정리 |

승인된 결정은 번호(`DEC-xxx`)를 붙여 기록하고, 이후 작업의 기준이 됩니다. → [[주요 결정]]

## 이 방식이 실제로 막아 준 것

**모순된 지시를 추측으로 구현하지 않았습니다.**
"오늘 날씨 추천" Task의 문서가 "Check-in과 같은 항목이 나와야 한다"와 "추천 규칙을 바꾸지 않는다"를 함께 요구했습니다. 실행 Agent는 구현 전에 두 조건이 양립할 수 없음을 계산으로 보이고 멈췄습니다. 규칙상 "요구사항이 충돌하면 멈추고 사람의 결정을 기다린다"이기 때문입니다. 문서를 고친 뒤 다시 진행했습니다.

**검토가 검증이 놓친 틈을 잡았습니다.**
CI가 바뀐 경로에 따라 Job을 건너뛰게 만드는 Task에서, 모든 검증은 통과했습니다. 검토 Agent가 "파일을 다른 폴더로 옮기면 원래 경로가 목록에서 빠져 필요한 Test를 건너뛴다"를 지적했고, 고친 뒤에 통과했습니다.

**범위 밖 변경을 막았습니다.**
화면 간격을 고치는 Task에서 AI 코멘트의 위치가 함께 바뀐 일이 있었습니다. 그 뒤로 Task 문서에 "바꾸지 않는 것"을 명시하고, 화면별로 Task를 나눠 한 Task가 건드리는 범위를 좁혔습니다.

**비밀 값이 저장소에 들어가지 않습니다.**
Guard가 변경된 파일에서 비밀 값처럼 보이는 줄을 찾으면 멈춥니다. 잘못 걸린 경우에는 사람이 승인한 문자열만 예외로 둡니다.

## 한계와 배운 점

- **Agent의 Sandbox에서는 Test를 못 돌립니다.** 실행 Agent는 격리된 환경이라 Gradle, npm Test, Docker를 쓰지 못합니다. 그래서 검증은 항상 Sandbox 밖에서 Orchestrator가 합니다. Agent가 "Test를 통과했다"고 주장해도 믿지 않습니다.
- **화면은 사람이 봐야 합니다.** Test와 검토가 모두 통과해도 화면이 의도와 다른 경우가 여러 번 있었습니다. 그래서 화면 Task는 390 / 768 / 1280px 캡처를 찍어 확인하는 단계를 둡니다.
- **문서 형식도 흐트러집니다.** Agent는 직전 Task의 모양을 따라 적다 보니 문서 형식이 조금씩 달라졌습니다. 공통 규칙에 형식을 명시해 바로잡았습니다.
- **병렬 작업은 문서에서 충돌합니다.** 여러 Task가 같은 목록 문서를 고쳐서 Merge할 때마다 충돌이 났습니다.

## 기록

| 문서 | 내용 |
|---|---|
| [`docs/07-TASKS.md`](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/07-TASKS.md) | Task 목록과 상태 |
| [`docs/tasks/`](https://github.com/youneedpython/MoodFit-v3/tree/main/docs/tasks) | Task별 지시와 설계 |
| [`docs/08-WORK_LOG.md`](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/08-WORK_LOG.md) | 무엇을 했고 무엇이 막혔는지 |
| [`docs/09-DECISIONS.md`](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/09-DECISIONS.md) | 승인된 결정 |
| [`prompts/`](https://github.com/youneedpython/MoodFit-v3/tree/main/prompts) | Agent에게 준 실제 지시 |
| [`AGENTS.md`](https://github.com/youneedpython/MoodFit-v3/blob/main/AGENTS.md) | Agent가 지켜야 할 규칙 |

## 버전별 개발 방식

| 버전 | 방식 |
|---|---|
| v1 | 자연어 요청으로 만든 화면 Prototype |
| v2 | Markdown 명세를 주고 만든 Full-stack + CI |
| v3 | Harness: 계획, Task, 검증, 검토, 기록을 갖춘 개발 |
