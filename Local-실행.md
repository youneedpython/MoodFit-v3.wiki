# Local 실행

내 PC에서 MoodFit을 돌려 보는 방법입니다. OAuth나 AWS 설정 없이도 체험 계정으로 모든 화면을 볼 수 있습니다.

## 준비

| 도구 | Version | 용도 |
|---|---|---|
| Node.js | 24.21.0(`.nvmrc`) | Frontend |
| Java | 21 | Backend |
| MySQL | 8.x | Backend를 직접 실행할 때 |
| Docker | 선택 | DB 연동 Test, Container Smoke Test |

## 1. Database와 환경변수

```bash
# 전용 DB 만들기 (최초 1회)
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS moodfit_v3 CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;"
```

`.env.example`을 복사해 `.env.local`을 만들고 DB 주소, 사용자, 암호를 적습니다. 이 파일은 Git에 올라가지 않습니다.

## 2. Backend

```bash
# Git Bash 기준. 새 터미널마다 환경변수를 불러옵니다.
set -a; source .env.local; set +a

cd backend && ./gradlew bootRun
```

`http://localhost:8080`에서 뜹니다. Table은 Flyway가 자동으로 만듭니다.

## 3. Frontend

```bash
cd frontend
npm ci
npm run dev
```

`http://localhost:5173`을 엽니다. `/api` 요청은 Backend로 넘어갑니다.

## Local에서 되는 것과 안 되는 것

| 기능 | Local | 필요한 설정 |
|---|---|---|
| 체험 계정으로 Check-in, Dashboard, History | 됨 | 없음 |
| 날씨 자동 조회 | 됨 | Browser의 위치 권한 |
| 추천 평가, 음악 재생 | 됨 | 없음 |
| Google / Kakao 로그인 | 기본은 안 보임 | OAuth Client 값([로그인 안내](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/22-AUTH.md)) |
| AI 코멘트, 주간 리포트 | 기본은 꺼짐 | Amazon Bedrock 권한([LLM 환경 안내](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/24-LLM-INFRA.md)) |

OAuth 값이 없으면 로그인 화면에 "로그인 없이 둘러보기"만 보입니다.

## 검증

CI와 같은 순서(설치 → Test → Build)를 한 번에 돌립니다.

```bash
sh scripts/verify.sh                                           # Git Bash / macOS / Linux
powershell -ExecutionPolicy Bypass -File .\scripts\verify.ps1  # Windows PowerShell
```

- Backend Test는 기본으로 H2(메모리 DB)를 써서 MySQL 없이도 돕니다.
- Docker가 켜져 있으면 실제 MySQL Container로 DB 연동 Test도 돕니다. 꺼져 있으면 건너뛰고 그 사실을 출력합니다.

배포용 Container를 띄워 보려면 Backend를 Build한 뒤 아래를 실행합니다.

```bash
bash scripts/container-smoke.sh
```

## 폴더 구조

```text
MoodFit-v3/
├── frontend/              React + TypeScript + Vite
│   └── src/features/      auth / checkin / dashboard / history / insight / install / privacy
├── backend/               Spring Boot
│   └── src/main/java/com/moodfit/
│       ├── service/       규칙, 평소 값, Check-in 처리
│       ├── auth/          로그인, 계정 삭제
│       └── insight/       AI 코멘트, 주간 리포트
├── contracts/             API 계약 예시 (양쪽 Test가 함께 봄)
├── infra/cloudformation/  AWS Stack Template
├── harness/tasks/         Task Contract
├── scripts/               검증, Orchestrator, 배포 / Smoke Test
├── docs/                  명세, 계획, Task, 작업 기록, 결정
├── prompts/               Agent에게 준 지시
└── .github/workflows/     CI, 자동 배포
```

## 자주 만나는 문제

| 증상 | 원인과 해결 |
|---|---|
| Backend Test가 "lock" 오류로 멈춤 | 이전 Gradle Daemon이 남아 있습니다. `./gradlew --stop` |
| DB 연동 Test가 모두 건너뜀 | Docker가 꺼져 있습니다 |
| 날씨가 "직접 입력"으로만 나옴 | Browser의 위치 권한이 거부되어 있습니다 |
| Test가 매우 느림 | 편집기의 Java 확장이 `.harness/` 아래 작업 복사본까지 분석하고 있을 수 있습니다. 그 폴더를 분석에서 빼거나 확장을 끕니다 |
