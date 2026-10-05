# 배포와 CI / CD

`main`에 Merge하면 사람이 손대지 않아도 Staging까지 배포됩니다. 저장된 AWS Access Key는 없습니다.

```text
Pull Request ──▶ CI(Test / Build) ──▶ 사람이 Squash Merge ──▶ CI(main) ──▶ 자동 배포 ──▶ Smoke Test
```

## CI

| 단계 | 내용 |
|---|---|
| `changes` | 바뀐 파일의 경로를 보고 어떤 Job을 돌릴지 정합니다 |
| `frontend` | 설치 → Test(Vitest) → Type 검사 → Build |
| `backend` | Test(JUnit, 실제 MySQL Container 포함) → Build |

### 필요한 Job만 돌립니다

| 바뀐 경로 | frontend | backend |
|---|---|---|
| `frontend/**` | 실행 | - |
| `backend/**` | - | 실행 |
| `contracts/**`, `.github/**`, `scripts/**` | 실행 | 실행 |
| `docs/**`, Root의 `*.md` | - | - |
| 그 밖의 경로 | 실행 | 실행 |

판단할 수 없으면 둘 다 실행합니다(안전한 기본값). 파일을 다른 폴더로 옮긴 경우에는 원래 경로도 함께 봅니다. 이 틈은 AI Reviewer가 검토에서 찾아냈습니다.

### Merge 규칙

`main`에는 Ruleset이 걸려 있습니다.

- Squash Merge만 허용
- `frontend`와 `backend` 검사 통과 필수(건너뛴 검사는 통과로 처리)
- PR이 최신 `main`을 반영해야 함

## 자동 배포

CI가 `main`에서 성공하면 배포 Workflow가 시작합니다.

1. **분류**: 문서만 바뀐 Commit이면 배포를 건너뜁니다.
2. **인증**: GitHub OIDC로 배포 전용 Role의 임시 자격 증명을 받습니다.
3. **Image**: Backend를 Test하고 Container Image를 만들어 ECR에 올립니다. Tag는 Commit SHA이고 덮어쓸 수 없습니다.
4. **ECS 교체**: 새 Task Definition을 등록하고 Service를 갱신합니다.
5. **대기**: 새 Task 2개가 건강해질 때까지 기다립니다. 이전 Version으로 되돌아가면 실패로 처리합니다.
6. **화면**: React Build를 S3에 올리고 CloudFront Cache를 지웁니다.
7. **Smoke Test**: 실제 주소로 로그인, Check-in, 조회를 해 봅니다.

### 저장된 Key가 없습니다

GitHub Actions는 OIDC Token을 AWS에 보여 주고 임시 자격 증명을 받습니다. AWS 쪽 Role은 "이 저장소의 `staging` 환경에서 온 요청"만 받도록 제한되어 있습니다. GitHub Secret에 AWS Key를 넣지 않으므로 유출될 Key가 없습니다.

### 실패하면

- 새 Task가 건강하지 않으면 ECS가 이전 Version으로 되돌립니다(Deployment Circuit Breaker).
- 배포 Workflow는 그 경우를 실패로 표시합니다. 화면 Upload는 하지 않습니다.
- DB Migration(Flyway)은 Application이 시작할 때 적용됩니다. 지금까지의 Migration은 모두 Table이나 Column을 더하는 변경이라 이전 Version과 함께 돌 수 있습니다.

## Production 배포

Production은 자동으로 나가지 않습니다.

```text
사람이 deploy-production을 Release Tag(예: v3.5.0)로 실행
  → plan: Tag가 main에 있는지 확인, 그 Tag에 해당하는 Image Commit 찾기
  → GitHub Environment "production" 승인 대기 (사람)
  → Staging에서 검증한 Image를 Digest로 지정해 교체 (다시 Build하지 않음)
  → 교체 확인(최대 10분) → 화면 Upload → Cache 비우기 → Smoke Test
```

| 항목 | Staging | Production |
|---|---|---|
| 시작 | `main` Merge 뒤 자동 | 사람이 Tag를 넣어 실행 |
| 승인 | 없음 | Environment 승인 필수, 관리자 우회 꺼짐 |
| Image | 새로 Build | Staging의 것을 그대로 |
| Rollback | 이전 Commit 재배포 | 이전 Tag로 다시 실행하고 다시 승인 |

첫 배포는 2026-10-05에 `v3.5.0`으로 했고 Smoke Test까지 통과했습니다. 그 뒤 두 환경을 정리하면서 배포 Workflow 두 개는 꺼 두었습니다.

## 검증의 층

| 층 | 무엇을 확인하나 | 언제 |
|---|---|---|
| Frontend Test | 화면 동작, 입력 검증, 날짜 표시(시간대 고정) | PR, Local |
| Backend Test | 규칙의 경계값, API 검증, 사용자 분리, 로그인 / 삭제 | PR, Local |
| DB 연동 Test | 실제 MySQL Container에서 Schema, Migration, 저장 / 조회 | PR, Local |
| API 계약 Test | Backend 응답과 Frontend Type이 `contracts/`와 같은지 | PR, Local |
| Container Smoke Test | 배포용 Image를 띄워 로그인, Check-in, DB 장애 시 동작 | Local(Task 검증) |
| Staging Smoke Test | 배포된 실제 주소에서 로그인과 주요 API | 배포 직후 |

Local에서는 `scripts/verify.sh` 하나로 CI와 같은 순서를 돌립니다.

## Release

- Version은 `v3.MINOR.PATCH`입니다. 기능이 더해지면 MINOR를 올립니다.
- Tag는 `main`에서 CI가 성공한 Commit에만 붙이고, 한번 올린 Tag는 옮기거나 지우지 않습니다.
- Release Note는 `docs/releases/`에 쓰고 [GitHub Releases](https://github.com/youneedpython/MoodFit-v3/releases)에 같은 내용을 올립니다.

| Version | 내용 |
|---|---|
| v3.0.0 | 핵심 기능(Check-in, Dashboard, History) |
| v3.1.0 | AWS Staging 환경과 자동 배포 |
| v3.2.0 | 추천 5개와 음악 재생, 날씨 자동 조회, 로고 |
| v3.3.0 | 소셜 로그인, AI 코멘트, 개인별 평소 값, 추천 평가 |
| v3.4.0 | 홈 화면 설치, 모바일 그래프 |
| v3.5.0 | 오늘 기록 여부에 따른 Dashboard, 오늘 날씨 추천 |

더 자세한 내용: [Staging CD 문서](https://github.com/youneedpython/MoodFit-v3/blob/main/docs/21-STAGING-CD.md)
