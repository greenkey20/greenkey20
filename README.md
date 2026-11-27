# Hi, I am Eunyoung 👋

6년간의 금융 실무 경험을 보유한, 4년차 **Java · Spring 백엔드 개발자**입니다.<br>
국채 트레이딩 시스템과 결제 시스템을 개발해 왔고, 문제를 풀고 데이터를 다루는 일을 좋아합니다. 직접 만들고 배포하며 배웁니다.

📄 **업무 경험과 프로젝트 상세는 [CV (Notion)](https://greenkey20.notion.site/eunyoung-kang)에서 볼 수 있습니다.**

## 💼 Experience

**금융 SI/솔루션 백엔드 개발 · 자본시장사업부 (2023.11.1 ~ 현재)**

- **Tradegene** ([국채전문유통시장 트레이딩 솔루션](http://www.tradegene.co.kr)) — `Java 17` `Spring Boot 3` `Spring Data JPA` `QueryDSL` `PostgreSQL` `Kafka` `Redis` `Grafana`
  - 은행 고객사 3곳(고객사별 일일 사용자 딜러 약 10명 내외)의 국채전문유통시장 솔루션 프로젝트에서 딜러용 거래 웹앱의 **백엔드 개발**을 담당
    - Hexagonal Architecture + CQRS 구조의 MSA에서 Kafka 이벤트와 FeignClient로 서비스 간 연계
    - **Risk Management, Portfolio, 알고리즘(시그널 이벤트 로그 · 룰 시그널)** 서비스와 조회(Query) 서비스를 담당하여 개발
   
  - **거래정보 생성·전송**: 전일 포지션과 당일 체결을 체결가 기준으로 매칭해 백오피스로 전송하는 프로세스를 개발하고(대사 대상 건수 2/3 수준으로 감소), 운영 반영 후 이슈 3건에 긴급 대응(로그 없는 중복 매칭은 소스 재분석·시뮬레이션으로 원인 규명)
    - 거래정보 전송·손익명세 화면을 기존 화면 코드 구조를 활용해 구현하고 서버 API와 연동
    - **운영 데이터 대조·성능 병목 분석**: 매도가능수량 조회 결과를 운영 데이터와 대조해 이상 원인 2가지를 규명·수정하고, 손익명세 조회 지연(응답 37초 → 인덱스 조치 후 13초대)은 구간별 실행 시간 계측으로 병목(특정 종목 약 73만 행 조회가 응답 시간의 약 87%)을 규명한 뒤 미정리 전일 포지션을 정리해 개발서버 기준 19초 → 40ms로 해소
    - 알고리즘 서버의 호가 스냅샷 30분 이상 처리 지연(개발서버)은 DB I/O 지연과 전일 포지션 정리 배치 미실행이 원인임을 진단
    - 운영 점검 시 업무 로그와 Grafana 대시보드로 시스템 상태 확인

  - 룰 기반 시그널 판단 로직 구현: 판정 결과·상태와 판정 근거(JSONB payload)를 시그널 이벤트 로그에 저장해 사후 추적 가능
  - KRX 호가 전문 수신 시 **호가 초 단위 스냅샷과 통계**를 생성해 Redis/DB에 저장
  - 사내 크립토거래시스템(Tradegene-crypto, 2025.4.10 ~ 2025.7.30)에서 Signal MSA를 맡아 실시간 이벤트로 거래 가능 여부 시그널을 발행하고(판정 근거를 JSONB로 저장하는 등록 패턴은 이후 프로젝트 2개의 기본 틀로 확장), 체결결과 수신부터 성과 적재·final ack·최종 등록까지 7단계 토픽 체인을 end-to-end로 검증해 ack 순서 오류 등 정합성 결함을 수정. 시그널 고도화 방안으로 복수 이벤트를 결합하는 Fusion 룰과 Window 기반 Event Buffer(원시 호가 전체 대신 spread·midPrice 등 요약 상태만 유지)를 설계
    - **Portfolio MSA**: 포트폴리오 성과·성과상세·포지션 내역 조회 API 및 화면 목업 구현
  - **협업**: 스프린트 종료 회의 발표 템플릿을 제작해 팀에 공유

- **CLS 결제 시스템 재구축** (2024.1.15 ~ 2025.4.9) — `C (ProFrame)` `Oracle` `JavaScript (XFrame)`
  - 장기 운영 중인 레거시 CLS 결제 시스템을 은행의 상품처리시스템 안으로 통합
  - 결제 전문(MT298·202·204·900·910) 송수신·결제 대사·지준 처리 업무와 연동 개발 담당
    - 은행 외환 결제 업무에서 접한 통화 표시 단위·MT 전문 구조 개념을 CLS 결제 데이터 정합성 파악과 모듈 작성에 적용
    - 결제 대상 통화 17개의 대사 상태를 전송 전에 검증하고, 담당 화면 약 20개를 XFrame/JavaScript로 구현해 서버 프로그램과 연동
    - 결제 내역 집계 조회를 단일 join 쿼리로 통합해 조회 시간을 20초대에서 3초로 단축하고, MT298·202·204의 MX 전환 작업 수행

**한국산업은행 · 행원/대리 (2011.12.30 ~ 2018.4.27)**

- 외환 및 외화채권 거래 결제, 국내외 기업 여신 마케팅·심사, 국제금융 기획·관리

## 🌐 Web 채널 개발 경험 (Spring MVC · MyBatis · JSP · AJAX)

### 🛒 [SOSOBUTSTRONG(위메샐)](https://github.com/greenkey20/SOSOBUTSTRONG): 판매자·구매자 거래 웹 서비스 (KH정보교육원 팀 프로젝트, 2022.3.2 ~ 2022.4.4)
`Java` `Spring MVC` `MyBatis` `Oracle` `JSP/JSTL` `jQuery(AJAX)` `Maven`

구매자와 판매자가 거래하는 웹 서비스를 팀으로 개발. **문의(Q&A), 판매자 정산, 공지사항** 기능 담당
- **1:1 문의/답변**: 구매자의 문의 등록·수정·삭제·검색과 판매자의 답변(첨부파일 포함) 구현, 답변 등록 시 JavaMail로 구매자에게 이메일 발송, 답변 평점은 AJAX로 비동기 처리
- **주문 연동 AJAX**: 문의 작성 시 구매자의 주문 목록을 페이징 정보와 함께 JSON으로 비동기 조회, 주문번호 확인과 판매자명 자동완성 검색 구현
- **판매자 정산**: 오늘의 신규 주문, 배송 상태별 건수, 정산 예정 금액을 집계하는 MyBatis/Oracle SQL 작성(수수료 5% 반영), 새로고침은 AJAX로 처리, 정산 상세 목록 페이징, Apache POI로 **엑셀 다운로드** 제공
- **공지사항**: 관리자 공지 등록·수정과 사용자 목록·상세 조회 구현

### 🗓️ [Alloc(알록)](https://github.com/greenkey20/knou-key-project): 활동 계획 계산기 (기획·개발·배포 1인, 2023.6.28 ~ 2023.8.6)
`Java 17` `Spring Boot 3.1` `Spring Data JPA` `Spring Security` `JSP/JSTL` `jQuery` `MySQL(AWS RDS)` `AWS EC2` `GitHub Actions` `S3` `CodeDeploy`

목표 기간과 분량을 입력하면 매 회 수행할 분량을 계산해 주고, 일정 저장·수행 트래킹·통계·게시판을 제공하는 웹 서비스. **방송대 컴퓨터과학과 총장배 소프트웨어 경진대회 은상(2023.8.26)**
- Spring Boot + JSP/JSTL + jQuery로 화면과 API를 모두 개발하고 Tomcat(WAR)으로 배포
- Spring Security 적용(아래 Stack Overflow 클론에서 학습한 구성을 응용)
- GitHub Actions로 빌드 후 S3에 올리고 CodeDeploy로 EC2에 배포하는 **CI/CD 파이프라인** 구성
- **OpenAI(ChatGPT) API 연동**: RestTemplate으로 Chat Completions API를 호출해, 구조화된 프롬프트에 따라 공부 계획을 생성하고 응답을 저장

## ⚙️ 백엔드 설계 · 운영

### 🪐 [Inner Orbit](https://github.com/greenkey20/inner-orbit): 감정·인사이트 로그 서비스 (백엔드 중심 개인 프로젝트)
`Java 21` `Spring Boot 3.5` `Spring Security` `JPA` `PostgreSQL` `Flyway` `Redis` `Docker Compose` `GitHub Actions` `React`

개발자의 일상·감각·통찰을 구조화해서 기록하고, AI로 패턴을 분석하는 멀티 유저 웹 서비스
- **목적**: 회사 프로젝트에서 직접 담당하지 못한 영역(배포 자동화 CI/CD, 스케줄링, DDL 관리)을 실험
- **헥사고날 아키텍처(Ports & Adapters)** 로 도메인(`auth`, `log`, `ai`, `weeklyreport`)과 외부 기술(JPA·OpenAI·Redis)을 분리
- **JWT 인증/인가**: Spring Security + jjwt, BCrypt 해시, 사용자별 데이터 완전 격리(`users` 테이블 + FK)
- **DB 마이그레이션 운영 규칙**: Flyway(V1~V10)로 스키마 변화를 관리. 커밋된 migration은 수정·삭제하지 않고 새 버전으로 고치는 원칙을 세워 운영 DB와 어긋나지 않게 관리
- **PostgreSQL JSONB**로 모드별(Daily/Sensory/Insight) 데이터 스키마를 분리하고 V5/V6 마이그레이션으로 이전
- **Redis**로 AI 질문 이력을 TTL 30일로 관리해 반복 방지, **`@Scheduled`** 주간 리포트 자동 생성(멱등성 보장)
- **Spring AI**로 OpenAI를 연동하고, 저장 전 분석은 Stateless API로 분리
- Docker Compose(PostgreSQL · Redis · 백엔드 · Nginx 프론트)로 환경 구성, GitHub Actions(build·test·deploy)로 main push 시 SSH 배포, Oracle Cloud 서버에서 운영

### 🎵 [song-lingo](https://github.com/greenkey20/song-lingo): 외국어 문장 발음·받아쓰기 연습 서비스 (기획부터 배포까지 1인 개발)
`Python` `Streamlit` `faster-whisper` `PostgreSQL` `Oracle Cloud` `Cloudflare Tunnel`

듣고 따라읽거나 받아쓰면 STT로 인식해 오류율(WER/CER)과 틀린 부분을 알려주는 음성 학습 앱. **https://songlingo.kr** 에서 실제 운영 중
- 로그인(scrypt 해시, 실패 5회 잠금), 로그인 유지 토큰(DB에는 해시만 저장), 초대 코드 가입, 사용자별 서버 저장
- 앱 시작 시 순서대로 적용되는 SQL 마이그레이션 (`migrations/*.sql`)
- Oracle Cloud VM + systemd + Cloudflare 터널(HTTPS) 배포 및 운영
- ICT 이노베이션 스퀘어 Voice-AI 부트캠프 개인 프로젝트로 36시간 안에 개발·발표하여 **최우수상 수상**

### 🤖 국채전문유통시장 접속 인프라 개선 문서 RAG (모두의 연구소 서비스 개발자를 위한 LLM 역량 강화 과정, 2026.2.3 ~ 2026.5.9, 1인 개발)
`Python` `LangChain` `RAG`

프롬프트 엔지니어링과 Advanced RAG 적용 구현 (과제 저장소는 비공개)

### 👥 코드스테이츠 백엔드 부트캠프 팀 프로젝트 (RESTful API, 2022.12 ~ 2023.1)
`Java 11` `Spring Boot 2` `Spring Data JPA` `Spring Security` `MySQL` `AWS`

- [Stack Overflow 클론](https://github.com/codestates-seb/seb41_pre_036/tree/dev) (백엔드 3인·프론트엔드 3인): 질문 CRUD API, 회원 가입(비밀번호 암호화·이메일 중복 검증)·로그인 구현, Spring Security(STATELESS 세션·CORS·권한별 접근 제어) 학습·적용. 부팀장(백엔드 팀장)으로 백엔드 파트의 커뮤니케이션과 프로젝트 관리 담당
- [66Challenge](https://github.com/codestates-seb/66Challenge/tree/devBack) (백엔드 3인·프론트엔드 4인): 회원 도메인(회원 가입, 로그인·로그아웃, 마이페이지)과 북마크 도메인 API 개발, Spring Security 인증(JWT) 구현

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
