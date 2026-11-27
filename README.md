# Hi, I am Eunyoung 👋

6년간의 금융 실무 경험을 보유한, 4년차 **Java · Spring 백엔드 개발자**입니다.<br>
국채 트레이딩 시스템과 결제 시스템을 개발해 왔고, 문제를 풀고 데이터를 다루는 일을 좋아합니다. 직접 만들고 배포하며 배웁니다.

**Core stack** ![Static Badge](https://img.shields.io/badge/Java-007396?style=flat&logo=Java&logoColor=white) ![Static Badge](https://img.shields.io/badge/Spring%20Boot-%236DB33F?style=flat&logo=Spring%20Boot&logoColor=white) ![Static Badge](https://img.shields.io/badge/Spring%20Data%20JPA-%236DB33F?style=flat&logo=Spring&logoColor=white) ![Static Badge](https://img.shields.io/badge/PostgreSQL-%234169E1?style=flat&logo=PostgreSQL&logoColor=white) ![Static Badge](https://img.shields.io/badge/Apache%20Kafka-%23231F20?style=flat&logo=Apache%20Kafka&logoColor=white) ![Static Badge](https://img.shields.io/badge/Redis-%23DC382D?style=flat&logo=Redis&logoColor=white) ![Static Badge](https://img.shields.io/badge/Docker-%232496ED?style=flat&logo=Docker&logoColor=white) ![Static Badge](https://img.shields.io/badge/GitHub%20Actions-%232088FF?style=flat&logo=GitHub%20Actions&logoColor=white)

📄 **업무 경험과 프로젝트 상세는 [CV (Notion)](https://greenkey20.notion.site/eunyoung-kang)에서 볼 수 있습니다.**

## 💼 Experience

**금융 SI/솔루션 백엔드 개발 · 자본시장사업부 (2023.11.1 ~ 현재)**

- **Tradegene** ([국채전문유통시장 트레이딩 솔루션](http://www.tradegene.co.kr)) — `Java 17` `Spring Boot 3` `Spring Data JPA` `QueryDSL` `PostgreSQL` `Kafka` `Redis` `Grafana`
  - 은행 고객사 3곳(고객사별 일일 사용자 딜러 약 10명 내외)의 딜러용 거래 웹앱 **백엔드 개발**: Hexagonal + CQRS 구조 MSA(Kafka · FeignClient)에서 **Risk Management, Portfolio, 알고리즘(시그널) 서비스**와 조회 서비스 담당, 스프린트 종료 회의 발표 템플릿을 제작해 팀에 공유
  - **거래정보 생성·전송**: 전일 포지션과 당일 체결을 체결가 기준으로 매칭해 백오피스로 전송하는 프로세스 개발(대사 대상 건수 2/3 수준으로 감소), 전송·손익명세 화면은 기존 화면 코드 구조를 활용해 구현
  - **운영 대응·성능**: 운영 반영 후 이슈 3건에 긴급 대응(로그 없는 중복 매칭은 소스 재분석·시뮬레이션으로 규명), 운영 데이터 대조로 매도가능수량 이상 원인 2가지 수정, 손익명세 조회 지연은 구간별 계측으로 병목을 규명해 원인 데이터(미정리 전일 포지션) 정리로 해소(수치는 CV 참조), 운영 점검에 업무 로그·Grafana 활용, 운영 환경 점검 체크리스트·쿼리 작성(CLS는 통화별 전문 금액 대조)
  - **시그널·호가**: 룰 기반 시그널 판정 결과와 근거(JSONB)를 이벤트 로그에 저장해 사후 추적 가능하게 구현, KRX 호가 수신 시 **호가 초 단위 스냅샷과 통계**를 Redis/DB에 저장
  - **사내 크립토거래시스템**(Tradegene-crypto, 2025.4.10 ~ 2025.7.30): Signal MSA로 실시간 이벤트 기반 시그널을 발행하고(근거 JSONB 저장 패턴은 이후 프로젝트 2개의 기본 틀로 확장), 7단계 토픽 체인을 end-to-end로 검증해 ack 순서 오류 등 정합성 결함 수정. 시그널 고도화로 Fusion 룰과 Window 기반 Event Buffer(원시 호가 전체 대신 spread·midPrice 등 요약 상태만 유지)를 설계
    - **Portfolio MSA**: 포트폴리오 성과·성과상세·포지션 내역 조회 API 및 화면 목업 구현

- **CLS 결제 시스템 재구축** (2024.1.15 ~ 2025.4.9) — `C (ProFrame)` `Oracle` `JavaScript (XFrame)`
  - 레거시 CLS 결제 시스템을 은행의 상품처리시스템 안으로 통합하고 결제 전문(MT298·202·204·900·910)·대사·지준 처리 연동 개발 담당(은행 외환 결제 업무 경험을 정합성 파악에 활용)
  - 통화 17개의 대사 상태 전송 전 검증, 담당 화면 약 20개 구현, 집계 조회를 단일 join 쿼리로 통합해 20초대에서 3초로 단축, MT298·202·204의 MX 전환 수행

**한국산업은행 · 행원/대리 (2011.12.30 ~ 2018.4.27)**

- 외환 및 외화채권 거래 결제, 국내외 기업 여신 마케팅·심사, 국제금융 기획·관리

## 🌐 Web 채널 개발 경험 (Spring · JSP · jQuery/AJAX)

### 🛒 [SOSOBUTSTRONG(위메샐)](https://github.com/greenkey20/SOSOBUTSTRONG): 판매자·구매자 거래 웹 서비스 (KH정보교육원 팀 프로젝트, 2022.3.2 ~ 2022.4.4)
`Java` `Spring MVC` `MyBatis` `Oracle` `JSP/JSTL` `jQuery(AJAX)` `Maven`

**문의(Q&A), 판매자 정산, 공지사항** 기능 담당
- **1:1 문의/답변**: 문의 등록·수정·삭제·검색, 판매자 답변(첨부파일·JavaMail 이메일), 평점·주문 연동 조회·자동완성은 AJAX로 비동기 처리
- **판매자 정산·공지사항**: 주문·배송 상태별 건수와 정산 예정 금액(수수료 5% 반영)을 집계하는 MyBatis/Oracle SQL, 정산 상세 페이징, Apache POI **엑셀 다운로드**, 관리자 공지 등록·수정과 사용자 조회

### 🗓️ [Alloc(알록)](https://github.com/greenkey20/knou-key-project): 활동 계획 계산기 (기획·개발·배포 1인, 2023.6.28 ~ 2023.8.6)
`Java 17` `Spring Boot 3.1` `Spring Data JPA` `Spring Security` `JSP/JSTL` `jQuery` `MySQL(AWS RDS)` `AWS EC2` `GitHub Actions` `S3` `CodeDeploy`

목표 기간과 분량으로 매 회 수행할 분량을 계산해 주고 일정 저장·트래킹·통계·게시판을 제공하는 웹 서비스. **방송대 컴퓨터과학과 총장배 소프트웨어 경진대회 은상(2023.8.26)**
- Spring Boot + JSP/JSTL + jQuery로 화면·API를 개발해 Tomcat(WAR)으로 배포, Spring Security 적용(Stack Overflow 클론 구성 응용)
- GitHub Actions → S3 → CodeDeploy → EC2 **CI/CD 파이프라인** 구성, **OpenAI(ChatGPT) API 연동**으로 공부 계획 생성·저장

## ⚙️ 백엔드 설계 · 운영

### 🪐 [Inner Orbit](https://github.com/greenkey20/inner-orbit): 감정·인사이트 로그 서비스 (백엔드 중심 개인 프로젝트)
`Java 21` `Spring Boot 3.5` `Spring Security` `JPA` `PostgreSQL` `Flyway` `Redis` `Docker Compose` `GitHub Actions` `React`

개발자의 일상·감각·통찰을 구조화해서 기록하고, AI로 패턴을 분석하는 멀티 유저 웹 서비스. 회사 프로젝트에서 직접 담당하지 못한 영역(배포 자동화 CI/CD, 스케줄링, DDL 관리)을 실험
- **헥사고날 아키텍처(Ports & Adapters)** 로 도메인(`auth`, `log`, `ai`, `weeklyreport`)과 외부 기술(JPA·OpenAI·Redis)을 분리, **JWT 인증/인가**와 사용자별 데이터 격리(`users` 테이블 + FK)
- **Flyway(V1~V10)** 스키마 관리(커밋된 migration은 수정하지 않고 새 버전으로 변경), **PostgreSQL JSONB**로 모드별 데이터 분리
- **Redis**(AI 질문 이력, TTL 30일), **`@Scheduled`** 주간 리포트 자동 생성(멱등성 보장)
- Docker Compose, GitHub Actions(build·test·deploy)로 main push 시 SSH 배포, Oracle Cloud 서버에서 운영

### 🎵 [song-lingo](https://github.com/greenkey20/song-lingo): 외국어 문장 발음·받아쓰기 연습 서비스 (기획부터 배포까지 1인 개발)
`Python` `Streamlit` `faster-whisper` `PostgreSQL` `Oracle Cloud` `Cloudflare Tunnel`

듣고 따라읽거나 받아쓰면 STT로 인식해 오류율(WER/CER)과 틀린 부분을 알려주는 음성 학습 앱. **https://songlingo.kr** 에서 실제 운영 중
- 로그인(scrypt 해시, 실패 5회 잠금)·로그인 유지 토큰·초대 코드 가입, 순서대로 적용되는 SQL 마이그레이션(`migrations/*.sql`), Oracle Cloud VM + systemd + Cloudflare 터널(HTTPS) 배포·운영
- ICT 이노베이션 스퀘어 Voice-AI 부트캠프 개인 프로젝트로 36시간 안에 개발·발표하여 **최우수상 수상**

### 🤖 국채전문유통시장 접속 인프라 개선 문서 RAG (모두의 연구소 서비스 개발자를 위한 LLM 역량 강화 과정, 2026.2.3 ~ 2026.5.9, 1인 개발)
`Python` `LangChain` `RAG`

프롬프트 엔지니어링과 Advanced RAG 적용 구현 (과제 저장소는 비공개)

### 👥 코드스테이츠 백엔드 부트캠프 팀 프로젝트 (RESTful API, 2022.12 ~ 2023.1)
`Java 11` `Spring Boot 2` `Spring Data JPA` `Spring Security` `MySQL` `AWS`

- [Stack Overflow 클론](https://github.com/codestates-seb/seb41_pre_036/tree/dev) (백엔드 3인·프론트엔드 3인): 질문 CRUD API, 회원 가입(비밀번호 암호화·이메일 중복 검증)·로그인, Spring Security(STATELESS 세션·CORS·권한별 접근 제어) 학습·적용. 부팀장(백엔드 팀장)으로 백엔드 커뮤니케이션과 프로젝트 관리 담당
- [66Challenge](https://github.com/codestates-seb/66Challenge/tree/devBack) (백엔드 3인·프론트엔드 4인): 회원·북마크 도메인 API 개발, Spring Security 인증(JWT) 구현

## 🍀 My development tools
 - Language: ![Static Badge](https://img.shields.io/badge/Java-007396?style=flat&logo=Java&logoColor=white)
![Static Badge](https://img.shields.io/badge/C-%2300599C?style=flat&logo=C&logoColor=white)
![Static Badge](https://img.shields.io/badge/Python-3776AB?style=flat&logo=Python&logoColor=white)
 - Framework:
![Static Badge](https://img.shields.io/badge/Spring%20Boot-%236DB33F?style=flat&logo=Spring%20Boot&logoColor=white)
![Static Badge](https://img.shields.io/badge/Spring-%236DB33F?style=flat&logo=Spring&logoColor=white)
![Static Badge](https://img.shields.io/badge/Spring%20Security-%236DB33F?style=flat&logo=Spring%20Security&logoColor=white)
![Static Badge](https://img.shields.io/badge/MyBatis-%23000000?style=flat&logoColor=white)
 - Database: 
![Static Badge](https://img.shields.io/badge/PostgreSQL-%234169E1?style=flat&logo=PostgreSQL&logoColor=white)
![Static Badge](https://img.shields.io/badge/MySQL-%234479A1?style=flat&logo=MySQL&logoColor=white)
![Static Badge](https://img.shields.io/badge/Oracle-%23F80000?style=flat&logo=Oracle&logoColor=white)
![Static Badge](https://img.shields.io/badge/Redis-%23DC382D?style=flat&logo=Redis&logoColor=white)
![Static Badge](https://img.shields.io/badge/Apache%20Kafka-%23231F20?style=flat&logo=Apache%20Kafka&logoColor=white)
![Static Badge](https://img.shields.io/badge/Flyway-%23CC0200?style=flat&logo=Flyway&logoColor=white)
 - Infra:
![Static Badge](https://img.shields.io/badge/Docker-%232496ED?style=flat&logo=Docker&logoColor=white)
![Static Badge](https://img.shields.io/badge/Amazon%20AWS-%23232F3E?style=flat&logo=Amazon%20AWS&logoColor=white)
![Static Badge](https://img.shields.io/badge/Amazon%20EC2-%23FF9900?style=flat&logo=Amazon%20EC2&logoColor=white)
![Static Badge](https://img.shields.io/badge/Amazon%20RDS-%23527FFF?style=flat&logo=Amazon%20RDS&logoColor=white)
![Static Badge](https://img.shields.io/badge/Amazon%20S3-%23569A31?style=flat&logo=Amazon%20S3&logoColor=white)
![Static Badge](https://img.shields.io/badge/GitHub%20Actions-%232088FF?style=flat&logo=GitHub%20Actions&logoColor=white)
![Static Badge](https://img.shields.io/badge/Apache%20Tomcat-%23F8DC75?style=flat&logo=Apache%20Tomcat&logoColor=black)
![Static Badge](https://img.shields.io/badge/Nginx-%23009639?style=flat&logo=Nginx&logoColor=white)
![Static Badge](https://img.shields.io/badge/Linux-%23FCC624?style=flat&logo=Linux&logoColor=black)
![Static Badge](https://img.shields.io/badge/Grafana-%23F46800?style=flat&logo=Grafana&logoColor=white)
 - Development Environment:
![Static Badge](https://img.shields.io/badge/IntelliJ%20IDEA-%23000000?style=flat&logo=IntelliJ%20IDEA&logoColor=white)
![Static Badge](https://img.shields.io/badge/Eclipse%20IDE-%232C2255?style=flat&logo=Eclipse%20IDE&logoColor=white)
![Static Badge](https://img.shields.io/badge/Gradle-%2302303A?style=flat&logo=Gradle&logoColor=white)
![Static Badge](https://img.shields.io/badge/Maven-%23C71A36?style=flat&logo=Apache%20Maven&logoColor=white)
![Static Badge](https://img.shields.io/badge/Git-%23F05032?style=flat&logo=Git&logoColor=white)
![Static Badge](https://img.shields.io/badge/Subversion-%23809CC9?style=flat&logo=Subversion&logoColor=white)
![Static Badge](https://img.shields.io/badge/GitHub-%23181717?style=flat&logo=GitHub&logoColor=white)
 - Frontend:
![Static Badge](https://img.shields.io/badge/HTML5-%23E34F26?style=flat&logo=HTML5&logoColor=white)
![Static Badge](https://img.shields.io/badge/CSS3-%231572B6?style=flat&logo=CSS3&logoColor=white)
![Static Badge](https://img.shields.io/badge/Bootstrap-%237952B3?style=flat&logo=Bootstrap&logoColor=white)
![Static Badge](https://img.shields.io/badge/JavaScript-%23F7DF1E?style=flat&logo=JavaScript&logoColor=black)
![Static Badge](https://img.shields.io/badge/React-%2361DAFB?style=flat&logo=React&logoColor=black)
![Static Badge](https://img.shields.io/badge/jQuery-%230769AD?style=flat&logo=jQuery&logoColor=white)
![Static Badge](https://img.shields.io/badge/JSP-007396?style=flat&logo=JSP&logoColor=white)

## 🏆 수상 · 자격 · 학력

- **수상**: ICT 이노베이션 스퀘어 Voice-AI 부트캠프 개인 프로젝트 최우수상(2026.11), 방송대 컴퓨터과학과 총장배 소프트웨어 경진대회 은상(2023.8.26)
- **IT**: 정보처리기사(2023.6.9), SQL개발자(2023.4.14), ADsP(2025.6.13)
- **금융**: 재무위험관리사(국내 FRM, 2024.8.29), 전산회계 1급(2025.2.27), 파생상품투자상담사(2011.7.22) · 외환관리사(2011.8.19) · 펀드투자상담사(2011.9.16)
- **어학**: 영어 TOEIC 985(2021.8.22), 프랑스어 DELF B2(2019.1.15)
- **학력**: 한국방송통신대학교 컴퓨터과학과 이학사(2023.8.23), 고려대학교 국제대학원 국제학석사(2012.2.24), 고려대학교 사범대학 영어교육과 문학사(2008.2.25)
- **교육과정**: 수도권 ICT 이노베이션 스퀘어 인공지능 고급(음성)(2026.9.14 ~ 2026.11.12), 모두의 연구소 서비스 개발자를 위한 LLM 역량 강화 과정(2026.2.3 ~ 2026.5.9), 코드스테이츠 백엔드 부트캠프 41기(2022.8.19 ~ 2023.2.10), KH정보교육원 응용SW 개발자 양성과정(2021.10.4 ~ 2022.4.4)

## 📗 Also on GitHub
 - <a href="https://github.com/greenkey20/algorithm" target="_blank">algorithm</a>: 알고리즘 문제 풀이
 - <a href="https://github.com/greenkey20/spring-workspace" target="_blank">spring-workspace</a>: Spring MVC·AJAX 학습 코드

## ✉️ How to reach me
 - Email: greenkey20dev@gmail.com
 - CV: <a href="https://greenkey20.notion.site/eunyoung-kang" target="_blank">Notion page</a>

[![Solved.ac프로필](https://mazassumnida.wtf/api/v2/generate_badge?boj=greenkey20)](https://solved.ac/greenkey20)
