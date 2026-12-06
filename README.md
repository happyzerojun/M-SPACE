<p align="center"><img width="160" height="160" alt="M-SPACE 열쇠 캐릭터" src="images/m-space-logo.png" /></p>

# M-SPACE 예약 시스템

[![CI](https://github.com/happyzerojun/M-SPACE/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/happyzerojun/M-SPACE/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java_21-007396?logo=openjdk&logoColor=white)
![Spring Boot 4.1](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?logo=springboot&logoColor=white)
![Spring Security 7](https://img.shields.io/badge/Spring_Security_7-6DB33F?logo=springsecurity&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?logo=flyway&logoColor=white)
![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL_17-4169E1?logo=postgresql&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Vite 8](https://img.shields.io/badge/Vite_8-646CFF?logo=vite&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?logo=docker&logoColor=white)

IT융합대학 M-SPACE실(스터디룸)의 실시간 이용 현황 조회·온라인 예약과 학과실의 키 대여·반납 기록을 전산화하는 서비스예요.

- 요구사항: [`요구사항.md`](요구사항.md)
- 설계: [`docs/ERD.md`](docs/ERD.md) · [`docs/예약-상태-설계.md`](docs/예약-상태-설계.md) · [`docs/API명세서.md`](docs/API명세서.md)
- 운영: [`docs/배포-가이드.md`](docs/배포-가이드.md) (서버 담당) · [`docs/운영-매뉴얼.md`](docs/운영-매뉴얼.md) (학과실 조교)
- 개발 규칙: [`CLAUDE.md`](CLAUDE.md)

## 화면

설문용 데모를 로컬에서 띄워 캡처했습니다(가짜 데이터).

| 홈(방별 빈 시간) | 방 화면(날짜, 시작 시각) | 예약 완료와 노쇼 안내 |
|---|---|---|
| <img alt="홈" src="images/screen-home.png" /> | <img alt="방 화면" src="images/screen-room.png" /> | <img alt="예약 완료" src="images/screen-booked.png" /> |

**▶ 내레이션 시연 영상 (73초, 목소리·배경음 포함)** 현황판 → 학번 로그인 → 내일 예약 → 관리자 화면에서 학생증 확인 후 키 지급 → 이용 중 (가짜 학번·가짜 데이터)

https://github.com/user-attachments/assets/22f0f482-815e-49e3-b211-cf58f6c63fce

<sub>재생이 안 되면 [영상 파일](docs/demo/narrated.mp4)을 열어 주세요.</sub>

<details><summary>GIF로 보기</summary>

![시연 GIF](docs/demo/demo.gif)

</details>

## 기술 스택

| 영역 | 기술 |
|---|---|
| 백엔드 | Java 21, Spring Boot 4.1, Spring Security 7, Hibernate 7, Jackson 3, Flyway, jjwt 0.12 |
| 프론트엔드 | React 19, Vite 8, react-router 8, axios, Tailwind 4, oxlint |
| DB | PostgreSQL 17 (`btree_gist`) |
| 테스트 | JUnit 5 + MockMvc + Testcontainers(PostgreSQL), 화면은 `e2e/`(헤드리스 Chrome) |

## 설문용 데모

백엔드 없이 화면만으로 동작하는 체험판이에요 (데이터는 방문자 브라우저에만 저장).

**데모 주소: https://m-space-rho.vercel.app** (Vercel 운영 배포 = `main`. 릴리즈해서 `main`에 합쳐야 바뀌어요. `develop` 병합은 미리보기 주소로만 배포돼요)

```bash
cd frontend && npm run dev:demo    # 로컬에서 보기
cd frontend && npm run build:demo  # Vercel 배포용 빌드 (frontend/vercel.json)
```

- 학생: 로그인 화면의 "데모 학생으로 바로 시작하기" (회원가입 없이 체험, 가짜 계정 `20991111`)
- 관리자 화면 체험 계정: 학번 `20990000` / 비밀번호 `demo1234` (가짜 계정). **학생 대상 설문이라 화면에는 안내하지 않아요.** 학과실에 보여 줄 때만 써요
- 설문 문항: [`docs/설문-문항.md`](docs/설문-문항.md), 구글폼 자동 생성: [`scripts/create-survey-form.gs`](scripts/create-survey-form.gs) (Apps Script), 설문 주소는 `frontend/.env.demo`의 `VITE_SURVEY_URL`

## 로컬 실행

필요한 것: JDK 21, Node 24, Docker, Chrome(화면 점검용)

```bash
cp .env.example .env        # DB_PASSWORD, JWT_SECRET(32바이트 이상)을 바꿔요. .env는 커밋하지 않아요
docker compose up -d        # mspace-postgres (호스트 포트 5433)
cd backend && ./gradlew bootRun          # API :8080 (첫 실행 때 Flyway가 스키마와 방 5개·운영 정책을 넣어요)
cd frontend && npm install && npm run dev  # 화면 :5173 (/api → 8080 프록시)
```

포트가 겹치면 `SERVER_PORT=8081 ./gradlew bootRun`, `API_TARGET=http://localhost:8081 npm run dev -- --port 5175`처럼 바꿔서 띄워요. 띄우기 전에 `lsof -nP -iTCP:<포트> -sTCP:LISTEN`으로 비어 있는지 확인해요.

## 운영 배포

화면 + API를 Docker 이미지 하나로 만들고, PostgreSQL·HTTPS 프록시(Caddy)와 함께 띄워요. 자세한 절차·보안 점검표·백업·개인정보 파기는 [`docs/배포-가이드.md`](docs/배포-가이드.md).

```bash
cp deploy/.env.prod.example deploy/.env    # DOMAIN, DB_PASSWORD, JWT_SECRET, 첫 관리자 값 채우기
cd deploy && docker compose -f docker-compose.prod.yml up -d --build
```

## 검증

```bash
cd backend && ./gradlew test                 # Docker 필요 (Testcontainers)
cd frontend && npm run lint && npm run build
node e2e/run-all.mjs                         # BASE=http://localhost:5174 처럼 대상 주소를 바꿀 수 있어요
```

PR(`develop`·`main` 대상)과 병합마다 GitHub Actions(`.github/workflows/ci.yml`)가 백엔드 테스트, 프론트 lint·빌드, 배포 이미지 빌드·스모크 테스트를 돌려요. 백엔드 테스트 건수는 PR의 Checks 화면 annotation에 남아요.

## 브랜치·버전

- Git Flow: `main`(릴리즈) · `develop`(통합) · `feature/*` · `fix/*` · `release/*` · `hotfix/*`. 자세한 규칙은 `CLAUDE.md` 12장
- 커밋은 Conventional Commits, 버전은 SemVer 태그(`v0.1.0`), 변경 내역은 [`CHANGELOG.md`](CHANGELOG.md)
- 저장소: https://github.com/happyzerojun/M-SPACE (기본 브랜치 `develop`, 릴리즈는 `main`의 태그)
- 막혔던 문제와 해결 방법: [`docs/트러블슈팅.md`](docs/트러블슈팅.md)

## 폴더

```
backend/   Spring Boot API (com.mspace.{auth,user,room,reservation,key,policy,admin,global})
frontend/  React 화면 (src/{api,auth,components,hooks,pages,utils})
e2e/       화면 점검 (설치 없이 Chrome DevTools Protocol 사용)
docs/      설계 문서
```

## 진행 상황

| 단계 | 내용 | 상태 |
|---|---|---|
| 0 | 프로젝트 뼈대, 공통 기반(에러·JWT·보안·KST), V1 스키마, 테스트·e2e 기반, Git Flow·버전 관리 | 완료 (`v0.1.0`) |
| 1 | 회원·인증 (가입·로그인·내 정보·관리자 회원 관리) | 완료 (`v0.2.0`) |
| 데모 | 설문용 프론트 데모: 현황판·예약·내 예약·개방 기간 이용 시작·관리자 키 지급 (가짜 서버) | 완료 (`v0.2.0`) |
| 데모 2 | 숙박 앱형 예약 화면(방 카드 → 방 화면 → 하단 예약 바), 예약 완료 노쇼 원칙 안내, 아래 고정 메뉴, 설문 연결, 최대 2시간 | 완료 (`v0.3.0`) |
| 2~4 | 현황판·방·규칙 API, 예약 신청·조회·취소·개방 기간 체크인, 키 지급·반납, 관리자 오늘 화면·검색·취소, 노쇼·이용 제한 스케줄러, 이용 제한 해제 화면 | 완료 (`v0.4.0`) |
| 개인정보 | 가입 시 수집·이용 동의, 처리방침 화면, 파기 절차 | 완료 (`v0.4.0`) |
| 배포 | 이미지 하나(화면+API), Caddy HTTPS, 백업, 초기 관리자, 로그인 요청 수 제한 | 완료 (`v0.4.0`, 서버는 학교 협의 중 D-8) |
| 5 | 관리 화면의 운영 설정(방·운영 시간·특별 운영 기간), 관리자 지정 화면 | 예정 |
