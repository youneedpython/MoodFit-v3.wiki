# Architecture

## Application

```text
Browser ── React (Vite) ──▶ /api ──▶ Spring Boot ──▶ MySQL
                                        │
                                        ├─▶ Google / Kakao (OAuth 로그인)
                                        └─▶ Amazon Bedrock (AI 코멘트 / 주간 리포트)
Browser ──▶ Open-Meteo / BigDataCloud (날씨 / 지역 이름), YouTube (재생)
```

| 층 | 구성 | 맡은 일 |
|---|---|---|
| Frontend | React 19, TypeScript, Vite, React Router | 화면, 입력 검증, 날씨 조회(Browser에서 직접) |
| Backend | Spring Boot 4.1, Java 21 | 인증, 규칙 계산, 저장, AI 호출 |
| Database | MySQL 8.4, Flyway(V1 ~ V7) | 사용자, Session, 기록, 추천, AI 문장, 평가 |

### 설계에서 정한 것

- **API 계약을 한 곳에 둡니다.** `contracts/` 폴더의 JSON 예시를 Backend 응답 Test와 Frontend Type 검사가 함께 봅니다. 한쪽만 바꾸면 Test가 실패합니다.
- **날씨는 Browser가 직접 조회합니다.** 좌표가 MoodFit 서버를 거치지 않습니다. 서버는 기온과 날씨 상태, 지역 이름만 받습니다.
- **Session은 DB에 저장합니다**(Spring Session JDBC). Task가 두 개라 메모리 Session을 쓸 수 없고, 별도 Cache 서버를 두지 않기 위해서입니다.
- **외부 Chart Library를 쓰지 않습니다.** 그래프는 SVG와 CSS로 직접 그립니다.
- **한 저장소에 Front와 Back을 함께 둡니다.** 기능 하나가 양쪽을 같이 바꾸는 경우가 대부분이고, API 계약 Test가 이 구조에 기대고 있습니다.

### 주요 API

| API | 설명 |
|---|---|
| `GET /api/auth/me` | 로그인 상태, 사용할 수 있는 로그인 방법 |
| `POST /api/check-ins` | Check-in 저장, 분석과 추천 결과 반환 |
| `GET /api/check-ins/latest`, `/history` | 최신 기록, 최근 N일 기록 |
| `GET` · `POST /api/check-ins/{id}/insight` | AI 코멘트 조회 / 생성 |
| `GET` · `POST /api/reports/weekly` | 주간 리포트 조회 / 생성 |
| `GET` · `PUT /api/recommendations/feedback` | 추천 평가 조회 / 저장 |
| `GET /api/recommendations/today` | 날씨만으로 추천(저장하지 않음) |
| `DELETE /api/auth/account` | 계정과 기록 삭제 |

모든 기록 API는 로그인을 요구하고, 변경 요청은 CSRF 값을 확인합니다. 자세한 형식은 [API 명세](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/05-API_SPEC.md)에 있습니다.

## AWS

![AWS Architecture](https://raw.githubusercontent.com/youneedpython/MoodFit-v3/main/docs/images/readme/aws-architecture.png)

Region은 서울(ap-northeast-2)이고, 모든 Resource는 CloudFormation Template 8개로 관리합니다.

| Stack | 내용 |
|---|---|
| network | VPC, Subnet 3계층(Public / App / DB) × 2개 가용 영역, NAT Gateway |
| ecr | Container Image 저장소(Tag를 덮어쓸 수 없음) |
| data | RDS MySQL Multi-AZ, 접속 정보는 Secrets Manager |
| certificate | HTTPS 인증서(ACM) |
| frontend | 비공개 S3 + CloudFront |
| iam | GitHub OIDC 배포 Role, Task 실행 / Application Role |
| app | ALB, ECS Fargate Service(Task 2개) |
| budget | 비용 알림 |

### 요청이 지나가는 길

1. Route 53이 Domain을 CloudFront로 안내합니다.
2. CloudFront가 HTTPS를 처리합니다.
3. 화면(React Build)은 비공개 S3에서 제공합니다. S3는 CloudFront만 읽을 수 있습니다.
4. `/api` 요청만 Application Load Balancer로 넘깁니다.
5. ALB가 두 가용 영역의 Fargate Task로 나눕니다.
6. Task가 Private Subnet의 RDS에 저장하고 조회합니다.

### 설계에서 정한 것

- **DB는 외부에서 직접 접근할 수 없습니다.** Private Subnet에만 있고 Application Task의 보안 그룹에서만 접속할 수 있습니다.
- **ALB는 CloudFront를 거친 요청만 받습니다.** CloudFront가 붙이는 검증 Header가 없으면 거부합니다. ALB 주소를 알아도 직접 호출할 수 없습니다.
- **값은 저장소에 없습니다.** DB 접속 정보와 OAuth 값은 Secrets Manager에 두고 Task가 시작할 때 주입합니다.
- **배포가 실패하면 자동으로 되돌립니다.** ECS Deployment Circuit Breaker가 새 Task가 건강하지 않으면 이전 Version으로 돌아갑니다.
- **AI는 다른 AWS 계정의 Role을 빌려 호출합니다.** Application Role이 STS로 임시 자격 증명을 받아 Bedrock을 부릅니다. 장기 Key가 없습니다.

### 환경

| 환경 | 주소 | 상태 |
|---|---|---|
| Local | `localhost:5173` | 개발 PC |
| Staging | `staging.moodfit.8949db.kr` | 2026-10-05 정리. 운영할 때는 `main`에 Merge하면 자동 배포 |
| Production | `moodfit.8949db.kr` | 2026-10-05 생성, `v3.5.0` 승인 배포, 같은 날 정리 |

Staging은 Production과 같은 구성(Multi-AZ, Task 2개)으로 만들었습니다. 그래서 비용도 Production 수준으로 듭니다. 포트폴리오 프로젝트라 영상 촬영 뒤 두 환경을 모두 정리했습니다. **지금은 두 주소가 열리지 않습니다.** Template과 Runbook이 남아 있어 다시 만들 수 있습니다([정리 기록과 다시 만드는 방법](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/29-CLEANUP-AND-REDEPLOY.md)).

Production은 Staging과 같은 Template으로 별도 VPC에 만들었습니다. Container Image 저장소(ECR)만 Staging과 함께 씁니다. Staging에서 검증한 Image를 그대로 올리기 위해서입니다.

더 자세한 내용: [Production 배포 Runbook](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/28-PRODUCTION-DEPLOYMENT-RUNBOOK.md), [AWS Architecture 문서](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/13-AWS-ARCHITECTURE.md), [배포 Runbook](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/18-STAGING-DEPLOYMENT-RUNBOOK.md)
