---
type: knowledge
created: 2026-12-06
author: agent
model: claude-opus-5-5
---

# Resilience의 역사

## 쉬운 설명

예전에는 "고장 나지 않는 기계"를 만들려고 했다. 그런데 부품이 수천 개가 되자 어딘가는 늘 고장 나 있었다. 그래서 질문이 바뀌었다. **고장은 반드시 난다. 그때 얼마나 덜 아프고, 얼마나 빨리 낫게 할까?** Resilience는 이 바뀐 질문에서 생겼다.

## 일반 설명

### 1. 등장 배경: "멈춤"보다 "느려짐"이 문제가 되었다

- **용어의 출처**: 1973년 생태학자 Holling이 생태계가 충격을 받고도 기능을 유지하는 능력을 resilience라고 불렀다. 2000년대에는 안전 공학에서 resilience engineering(Hollnagel 등)으로 이어졌다.
- **소프트웨어로 온 계기**: 2000년대 웹 서비스가 서비스 여러 개로 쪼개지면서, 장애의 흔한 모습이 "서버가 죽었다"에서 **"의존하는 서비스 하나가 느려져 호출하는 쪽의 스레드가 모두 묶였다"**로 바뀌었다. 이중화(HA)만으로는 이 장애를 막지 못한다. 느린 서버는 죽은 서버가 아니라서 장애 조치가 일어나지 않기 때문이다.

### 2. 주요 변천

| 시기 | 사건 | 풀려던 문제 |
|---|---|---|
| 2007 | Nygard, **『Release It!』** | 운영 장애 사례에서 타임아웃·**서킷 브레이커**·**벌크헤드** 같은 패턴에 이름을 붙임. 이후 용어의 기준이 됨 |
| 2011 | Netflix **Chaos Monkey** | 운영 환경에서 인스턴스를 일부러 죽여, 장애를 견디는 설계를 강제함 |
| 2012 | Netflix **Hystrix** 공개 | 서킷 브레이커·벌크헤드·폴백을 라이브러리로 제공. 마이크로서비스의 표준 구성이 됨 |
| 2013 | Dean·Barroso, **"The Tail at Scale"** | 요청 하나가 수십 개 서버를 거치면 가장 느린 하나가 전체 지연을 정함 → 꼬리 지연을 줄이는 기법(헤지 요청 등) |
| 2015 | Brooker, **"Exponential Backoff and Jitter"** (AWS) | 백오프만으로는 재시도가 같은 시각에 몰림. 무작위 지연(지터)을 더해야 분산됨 |
| 2016 | **Google SRE Book** | 연쇄 장애, 부하 차단, 재시도 예산, 데드라인 전파를 운영 원칙으로 정리 |
| 2016~17 | **Envoy**, **Istio** (서비스 메시) | 타임아웃·재시도·서킷 브레이커를 애플리케이션 코드 밖의 프록시로 옮김 |
| 2017 | Huang 외, **"Gray Failure"** | 감시 장치는 정상이라고 하는데 사용자는 장애를 겪는 부분 장애에 이름을 붙임 |
| 2018 | Hystrix 유지 보수 모드 | Java 생태계는 **Resilience4j**로 옮김 |
| 2021~22 | Bronson 외, **"Metastable Failures"** (HotOS 2021, OSDI 2022) | 원인이 사라져도 재시도 같은 증폭 장치 때문에 스스로 회복하지 못하는 장애를 정리. AWS 대형 장애 15건 중 최소 4건이 이 유형 |

흐름을 한 줄로 줄이면: **부품 이중화(HA)** → **의존성 장애를 가두는 패턴(서킷 브레이커·벌크헤드)** → **과부하와 재시도를 다스리는 원칙(지터·부하 차단)** → **패턴을 인프라로 옮기고(서비스 메시) 일부러 장애를 내어 검증(카오스)**.

### 3. 현재 상태 (2026년 12월)

- **구현 위치가 셋으로 나뉜다.** 애플리케이션 라이브러리(Resilience4j, .NET Polly), 서비스 메시·게이트웨이(Envoy, Istio, Kong), 클라우드 SDK의 내장 재시도(AWS SDK의 재시도 모드와 재시도 토큰). 고르는 기준은 [트레이드오프 — 구현 위치](./03-tradeoffs.md#4-구현-위치-라이브러리-vs-서비스-메시게이트웨이).
- **"재시도는 위험하다"가 상식이 되었다.** 재시도를 늘리는 것보다 재시도를 **제한**하는 것(상한, 재시도 예산, 한 층에서만)이 설계의 중심이다 → [장애 유형 — 재시도 폭풍](./05-failure-modes.md#3-재시도-폭풍과-준안정-장애).
- **장애 반경을 줄이는 구조가 늘었다.** 셀 기반 아키텍처, 단계적 배포처럼 장애가 닿는 범위 자체를 제한한다.
- **카오스 실험이 관리형 서비스가 되었다.** AWS FIS, Azure Chaos Studio, Chaos Mesh처럼 장애 주입을 도구로 제공한다.

## 관련 문서

- [Resilience 개요와 기본 패턴](./02-overview.md)
- [Resilience 트레이드오프와 선택 기준](./03-tradeoffs.md)
- [Resilience 적용 시 흔한 함정과 해결 방법](./04-pitfalls.md)
- [Resilience 장애 유형과 대응](./05-failure-modes.md)
- [고가용성의 역사](../0002-high-availability/01-history.md)

## 참고 자료

- [Michael Nygard — Release It! (2nd ed.)](https://pragprog.com/titles/mnee2/release-it-second-edition/)
- [Netflix Tech Blog — The Netflix Simian Army (2011)](https://netflixtechblog.com/the-netflix-simian-army-16e57fbab116)
- [Netflix/Hystrix — README (maintenance mode)](https://github.com/Netflix/Hystrix)
- [Dean, Barroso — The Tail at Scale (CACM 2013)](https://research.google/pubs/the-tail-at-scale/)
- [AWS Architecture Blog — Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Google SRE Book — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [Bronson et al. — Metastable Failures in Distributed Systems (HotOS 2021)](https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf)
- [Huang et al. — Metastable Failures in the Wild (OSDI 2022)](https://www.usenix.org/conference/osdi22/presentation/huang-lexiang)
