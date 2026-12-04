<div align="center">

# mins

Backend-focused CS student in South Korea

[![Portfolio](https://img.shields.io/badge/Portfolio-minsdevs.github.io-1f6feb?style=for-the-badge&logo=githubpages&logoColor=white)](https://minsdevs.github.io)
![Open to internships](https://img.shields.io/badge/Open_to-Backend_internships-2ea043?style=for-the-badge)

</div>

I mostly build backend systems where a small mistake shows up as real damage: a seat sold twice, points credited twice, a webhook that never arrives. I like to reproduce the failure in a test first, fix it, and then check the fix under load before calling it done.

I'm currently looking for a backend internship.

## Featured work

<table>
<tr>
<td width="50%" valign="top">

### [SeatLock](https://github.com/minsdevs/seatlock)
**Concert seat booking API**

In a k6 run with 1,000 virtual users going after 10 seats, exactly 10 bookings succeed and nothing is oversold. I implemented four locking strategies (pessimistic, optimistic, Redis lock, conditional UPDATE) and benchmarked them against each other.

![Java](https://img.shields.io/badge/Java_17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?logo=k6&logoColor=white)

</td>
<td width="50%" valign="top">

### [PointLedger](https://github.com/minsdevs/pointledger)
**Point wallet and settlement system**

Balances are never edited in place. Every change is an append-only ledger row, and a daily reconciliation job checks that ledger and balance still agree. Handles concurrent spending, idempotent retries and restartable expiry batches, with 67 integration tests on real PostgreSQL.

![Java](https://img.shields.io/badge/Java_17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![Spring Batch](https://img.shields.io/badge/Spring_Batch-6DB33F?logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [HookRelay](https://github.com/minsdevs/hookrelay)
**Webhook delivery platform**

At-least-once delivery built on a transactional outbox, so events survive a Redis outage. Retries back off with full jitter, a circuit breaker keeps one dead endpoint from slowing down other tenants, and target URLs are checked for SSRF and DNS rebinding.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_·_BullMQ-DC382D?logo=redis&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)

</td>
<td width="50%" valign="top">

### [Jinju Companion Bus](https://github.com/minsdevs/jinju-companion-bus)
**City bus app with ride guidance and vehicle ratings** · team project

Pick a stop and a bus, get alerts two stops before yours, then rate the exact vehicle you rode so reckless drivers show up in the data. Demoed on a real bus using Jinju's live transit feed.

![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Code Intelligence](https://github.com/minsdevs/code-intelligence)
**Desktop app for reading large codebases**

Statically analyzes a repository's structure, call flows, dependencies and history, and attaches source references to every AI explanation so you can check the claim yourself.

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Electron](https://img.shields.io/badge/Electron-47848F?logo=electron&logoColor=white)
![pgvector](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)

</td>
<td width="50%" valign="top">

### [Axis](https://github.com/minsdevs/Axis)
**Buying decisions for electronics**

Type something like "iPhone 16 vs Galaxy S25" and get a side-by-side comparison with a clear verdict. It also tracks prices and tells you when it's a good time to buy. Running as a public beta.

[![Live](https://img.shields.io/badge/Live-axis--app--beta.vercel.app-000000?logo=vercel&logoColor=white)](https://axis-app-beta.vercel.app)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)

</td>
</tr>
</table>

## Toolbox

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

<sub>More projects and write-ups at [minsdevs.github.io](https://minsdevs.github.io).</sub>
