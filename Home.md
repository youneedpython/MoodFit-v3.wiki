# MoodFit v3

**신체 리듬과 날씨로 오늘의 컨디션을 읽고, 어울리는 음식과 음악을 추천하는 웰니스 웹 서비스**입니다.

이 Wiki는 "무엇을 만들었는가"보다 **"어떻게 만들었고 왜 그렇게 정했는가"**를 설명합니다. 화면과 기능 소개는 [저장소 README](https://github.com/youneedpython/MoodFit-v3#readme)에 있습니다.

![MoodFit Dashboard](https://raw.githubusercontent.com/youneedpython/MoodFit-v3/main/docs/images/readme/dashboard.png)

## 한눈에 보기

| | |
|---|---|
| 서비스 | 오늘의 상태(수면, 스트레스, 에너지, 심박수, 호흡수)와 날씨를 입력하면 Wellness Score와 기분을 계산하고 음식 5개, 음악 5곡을 추천 |
| Frontend | React 19, TypeScript, Vite |
| Backend | Java 21, Spring Boot 4.1, Spring Security(OAuth2), Spring Session JDBC, Flyway |
| Database | MySQL 8.4 |
| AI | Amazon Bedrock의 Claude(코멘트와 주간 리포트 문장 생성). 판정은 규칙이 합니다 |
| Infrastructure | AWS(ECS Fargate, RDS Multi-AZ, CloudFront, S3, ALB), CloudFormation |
| CI / CD | GitHub Actions, OIDC(저장된 Access Key 없음) |
| 개발 방식 | AI Agent 두 개(실행 Codex, 검토 Claude)와 사람의 승인을 엮은 Harness |

## 이 프로젝트에서 보여 주려는 것

1. **AI Agent에게 일을 맡기되 통제하는 방법.** Agent가 코드를 쓰지만 무엇을, 어떤 범위에서, 어떤 기준으로 만들지는 문서와 규칙으로 정하고, 중요한 결정과 Merge는 사람이 합니다. → [[Harness 개발 방식]]
2. **실제로 배포하고 운영해 본 구조.** 로컬에서만 도는 프로젝트가 아니라 AWS에 올려 자동 배포까지 돌렸고, 그 과정에서 만난 문제를 기록했습니다. → [[Architecture]], [[배포와 CI CD]], [[문제 해결 기록]]
3. **정직한 제품 규칙.** 건강과 관련된 수치를 다루므로, 측정하지 않은 값을 지어내지 않고 AI가 판정에 끼어들지 않게 했습니다. → [[분석과 추천 규칙]]

## 숫자로 본 진행

| 항목 | 값 |
|---|---|
| Task | 70개(TASK-001 ~ 070) |
| Merge된 Pull Request | 60개 이상 |
| 기록한 결정(Decision) | 48개 |
| Release | v3.0.0 ~ v3.5.0 |
| 자동 Test | Frontend 281건, Backend Test Class 35개(H2와 실제 MySQL Container) |
| DB Migration | V1 ~ V7 |

## 사용 영상

[Release v3.5.0](https://github.com/youneedpython/MoodFit-v3/releases/tag/v3.5.0)에 PC와 모바일 사용 영상이 첨부되어 있습니다.

## 문서 안내

| 문서 | 내용 |
|---|---|
| [[서비스 소개]] | 화면별 기능과 사용자 흐름 |
| [[분석과 추천 규칙]] | Score, 기분, 신체 긴장도, 추천을 계산하는 규칙 |
| [[Architecture]] | Application 구조와 AWS 구성 |
| [[배포와 CI CD]] | 자동 검증과 자동 배포 |
| [[Harness 개발 방식]] | Agent 역할, Task 흐름, Gate |
| [[문제 해결 기록]] | 실제로 만난 문제와 해결 과정 |
| [[주요 결정]] | 선택지와 그렇게 고른 이유 |
| [[보안과 개인정보]] | 인증, 값 관리, 수집하지 않는 것 |
| [[Local 실행]] | 내 PC에서 돌려 보기 |
| [[Roadmap과 한계]] | 하지 않은 것과 알려진 한계 |

> MoodFit의 분석 기준은 교육용 Product Heuristic이며, 의학적 진단이나 치료 목적이 아닙니다.
