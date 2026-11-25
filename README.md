<div align="center">
  <img width="160" height="160" alt="M-SPACE 열쇠 캐릭터" src="images/m-space-logo.png" />
  <h1>M-SPACE 예약 시스템 (초기 프로토타입)</h1>
  <p><strong>IT융합대학 M-SPACE실(스터디룸)의 이용 현황 조회와 온라인 예약을 전산화하는 서비스의 첫 프로토타입입니다.</strong></p>
  <p>팀 결성 전에 혼자 만든 저장소이고, 이후 <a href="https://gitlab.com/ai-go-do">AI-go-do 팀</a>의 작업(오디)과 합쳐졌습니다.<br/>
  회원·인증 백엔드와 설문용 프론트 데모까지 만들었습니다.</p>
  <p>개발 기간 : 2026.10.12 ~ 2026.10.13 (커밋 기록 기준, v0.1.0 ~ v0.3.1)</p>
</div>

## 📖 개요

학과실의 키 대여·반납 기록과 방 예약을 종이 서류 대신 시스템에 남기는 것을 목표로 했습니다. 요구사항은 [`요구사항.md`](요구사항.md)에 있습니다.

- 학생: 현황판 조회, 예약 신청, 자기 예약 조회·취소
- 관리자: 키 지급·반납 처리, 예약 관리, 운영 정책 관리
- 방은 5개이고 1회 최대 이용 시간은 2시간입니다(`V2__max_duration_2h.sql`).
- 학생증·신분증 이미지는 수집하지 않습니다.

## 화면

설문용 데모를 로컬에서 띄워 캡처했습니다(가짜 데이터).

| 홈(방별 빈 시간) | 방 화면(날짜, 시작 시각) | 예약 완료와 노쇼 안내 |
|---|---|---|
| <img alt="홈" src="images/screen-home.png" /> | <img alt="방 화면" src="images/screen-room.png" /> | <img alt="예약 완료" src="images/screen-booked.png" /> |

## ✨ 주요 기능

| 영역 | 내용 | 상태 |
|---|---|---|
| 회원·인증 | 가입, 로그인(JWT), 내 정보 수정, 비밀번호 변경, 임시 비밀번호 로그인 시 변경 강제 | 완료 (`v0.2.0`) |
| 관리자 회원 관리 | 회원 검색, 비밀번호 초기화, 계정 비활성화, 조치 기록 | 완료 (`v0.2.0`) |
| DB 스키마 | 예약 시간 겹침 금지(EXCLUDE 제약), 상태 CHECK, 키 이력 수정·삭제 금지, 방 5개와 운영 정책 초기 데이터 | 완료 (`v0.1.0`) |
| 설문용 프론트 데모 | 현황판, 예약, 내 예약, 개방 기간 이용 시작, 관리자 키 지급을 브라우저 안의 가짜 서버로 체험 | 완료 (`v0.2.0`) |
| 숙박 앱형 예약 화면 | 방 카드, 방 화면(날짜·시작 시각·이용 시간·인원), 하단 예약 바, 노쇼 원칙 안내, 하단 고정 메뉴, 설문 연결 | 완료 (`v0.3.0`) |
| 현황판·예약·키·노쇼·관리자 백엔드, 배포 | API 명세와 상태 설계 문서까지 작성 | 설문 결과를 반영해 진행 예정 |

## 🎯 설문용 데모

백엔드 없이 화면만으로 동작하는 체험판입니다. 데이터는 방문자 브라우저에만 저장합니다.

- 데모 주소 : https://m-space-rho.vercel.app
- Vercel 운영 배포는 `main`입니다. `develop` 병합은 미리보기 주소로만 배포합니다.
- 로그인 화면의 "데모 학생으로 바로 시작하기"로 가입 없이 체험합니다.
- 설문 문항은 [`docs/설문-문항.md`](docs/설문-문항.md), 구글폼 자동 생성은 [`scripts/create-survey-form.gs`](scripts/create-survey-form.gs)(Apps Script)입니다.

```bash
cd frontend && npm run dev:demo    # 로컬에서 보기
cd frontend && npm run build:demo  # Vercel 배포용 빌드 (frontend/vercel.json)
```

## 💻 Tech Stacks

| 구분 | 기술 스택 |
|---|---|
| **Frontend** | ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=flat&logo=vite&logoColor=white) ![React Router](https://img.shields.io/badge/React_Router_8-CA4245?style=flat&logo=reactrouter&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_4-06B6D4?style=flat&logo=tailwindcss&logoColor=white) ![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat&logo=axios&logoColor=white) |
| **Backend** | ![Java](https://img.shields.io/badge/Java_21-007396?style=flat&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security_7-6DB33F?style=flat&logo=springsecurity&logoColor=white) ![JWT](https://img.shields.io/badge/jjwt_0.12-000000?style=flat&logo=jsonwebtokens&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat&logo=gradle&logoColor=white) |
| **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-4169E1?style=flat&logo=postgresql&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat&logo=flyway&logoColor=white) |
| **테스트** | ![JUnit5](https://img.shields.io/badge/JUnit5-25A162?style=flat&logo=junit5&logoColor=white) ![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=flat&logo=docker&logoColor=white) ![Chrome](https://img.shields.io/badge/e2e_Headless_Chrome-4285F4?style=flat&logo=googlechrome&logoColor=white) |
| **Infrastructure** | ![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel_(데모)-000000?style=flat&logo=vercel&logoColor=white) |

## 🗂 디렉터리 구조

```
backend/   Spring Boot API (com.mspace.{auth,user,room,reservation,key,policy,admin,global})
frontend/  React 화면 (src/{api,auth,components,hooks,pages,utils})
e2e/       화면 점검 (설치 없이 Chrome DevTools Protocol 사용)
docs/      설계 문서
scripts/   설문 구글폼 생성 스크립트
```

## 🚀 실행 방법

필요한 것은 JDK 21, Node 24, Docker, Chrome(화면 점검용)입니다.

```bash
cp .env.example .env        # DB_PASSWORD, JWT_SECRET(32바이트 이상)을 바꿉니다. .env는 커밋하지 않습니다
docker compose up -d        # PostgreSQL 컨테이너 (호스트 포트 5433)
cd backend && ./gradlew bootRun            # API (첫 실행 때 Flyway가 스키마와 방 5개, 운영 정책을 넣습니다)
cd frontend && npm install && npm run dev  # 화면 (/api 요청은 백엔드로 프록시)
```

- 포트가 겹치면 `SERVER_PORT=8081 ./gradlew bootRun`, `API_TARGET=http://localhost:8081 npm run dev -- --port 5175`처럼 바꿉니다.

검증 명령은 다음과 같습니다.

```bash
cd backend && ./gradlew test                 # Docker 필요 (Testcontainers)
cd frontend && npm run lint && npm run build
node e2e/run-all.mjs                         # BASE=http://localhost:5174처럼 대상 주소를 바꿀 수 있습니다
```

- 백엔드 통합 테스트는 PostgreSQL 컨테이너에서 돕니다. `v0.2.0` CHANGELOG 기준 70건입니다.

## 🌿 브랜치와 버전

- Git Flow: `main`(릴리즈), `develop`(통합), `feature/*`, `fix/*`, `release/*`, `hotfix/*`. 규칙은 `CLAUDE.md` 12장입니다.
- 커밋은 Conventional Commits, 버전은 SemVer 태그(`v0.1.0`)입니다.
- 저장소: https://gitlab.com/nayoungjun0327/M-SPACE (기본 브랜치 `develop`, 릴리즈는 `main`의 태그)

## 📋 문서

- [요구사항](요구사항.md) : 기능 ID와 우선순위
- [ERD](docs/ERD.md) · [예약 상태 설계](docs/예약-상태-설계.md) · [API 명세서](docs/API명세서.md)
- [설문 문항](docs/설문-문항.md)
- [트러블슈팅](docs/트러블슈팅.md) : 막혔던 문제와 해결 방법 12건
- [CHANGELOG](CHANGELOG.md) · [개발 규칙](CLAUDE.md)
