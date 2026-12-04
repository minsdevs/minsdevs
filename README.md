# 채민석

백엔드 위주로 개발하는 컴퓨터공학 학생입니다.
좌석 중복 판매, 포인트 이중 적립, 웹훅 유실처럼 요청이 한꺼번에 몰릴 때 생기는 문제를 직접 재현해 보고, 테스트와 부하 측정으로 고쳐졌는지 확인하는 프로젝트를 주로 했습니다.
지금은 인턴십 자리를 찾고 있습니다.

포트폴리오: [minsdevs.github.io](https://minsdevs.github.io)

## 프로젝트

**[SeatLock](https://github.com/minsdevs/seatlock)** · 공연 좌석 예매 API  
1,000명이 좌석 10개에 동시에 몰리는 부하 테스트에서 초과판매 없이 정확히 10건만 성공합니다. 비관적 락, 낙관적 락, Redis 분산락, 조건부 UPDATE를 모두 구현해 k6로 비교했습니다.  
<sub>Java 17 · Spring Boot 3 · PostgreSQL · Redis · k6</sub>

**[PointLedger](https://github.com/minsdevs/pointledger)** · 포인트 적립·사용·만료·정산 시스템  
잔액을 직접 고치지 않고 모든 변화를 원장에 한 줄씩 쌓는 구조입니다. 동시 사용, 재시도로 생기는 이중 적립, 대량 만료 배치, 원장과 잔액을 맞춰 보는 대사까지 다뤘습니다.  
<sub>Java 17 · Spring Boot · Spring Batch · PostgreSQL</sub>

**[HookRelay](https://github.com/minsdevs/hookrelay)** · 웹훅 배달 플랫폼  
DB에 저장된 이벤트는 Redis가 죽었다 살아나도 빠짐없이 배달되도록 Transactional Outbox로 설계했습니다. 재시도 간격 분산, 장애 난 endpoint 격리, SSRF 방어를 넣었습니다.  
<sub>TypeScript · NestJS · PostgreSQL · Redis(BullMQ) · Prometheus</sub>

**[진주동행버스](https://github.com/minsdevs/jinju-companion-bus)** · 시내버스 탑승 안내와 차량 평가 앱 (팀 프로젝트)  
정류장 선택부터 하차 알림까지 안내하고, 내린 뒤 탄 차량을 평가하게 해서 난폭운전 차량이 드러나게 했습니다. 진주시 실시간 버스 데이터로 실제 버스를 타면서 시연했습니다.  
<sub>React Native(Expo) · Spring Boot · PostgreSQL</sub>

**[Code Intelligence](https://github.com/minsdevs/code-intelligence)** · 저장소 분석 데스크톱 앱  
GitHub 저장소를 정적 분석해 구조, 호출 흐름, 의존성, 커밋 이력을 보여 주고, AI 설명에는 근거가 된 소스 위치를 붙입니다.  
<sub>Spring Boot · React · Electron · PostgreSQL(pgvector)</sub>

**[Axis](https://github.com/minsdevs/Axis)** · 전자제품 구매 결정 도구 · [사이트](https://axis-app-beta.vercel.app)  
"아이폰 16 vs 갤럭시 S25"처럼 입력하면 스펙을 비교해 결론을 내고, 가격을 추적해 살 때를 알려 줍니다. 베타로 운영하고 있습니다.  
<sub>Next.js · Supabase · Groq</sub>

## 주로 쓰는 기술

Java, TypeScript, Python  
Spring Boot, NestJS, React, Next.js  
PostgreSQL, Redis, Docker, GitHub Actions
