---
type: knowledge
created: 2026-11-23
author: agent
model: claude-opus-5-5
---

# 락의 역사

## 쉬운 설명

컴퓨터가 한 번에 한 가지 일만 할 때는 다툴 일이 없었다. 한 컴퓨터가 여러 일을 번갈아 하게 되자, 두 일이 같은 공책에 동시에 써서 글자가 뒤섞이는 문제가 생겼다. 그래서 "공책은 한 번에 한 명만 쓴다"는 약속이 생겼고, 이것이 락이다. 그 뒤의 역사는 이 약속을 **더 싸게** 지키고, 약속을 쥔 사람이 **사라져도** 일이 멈추지 않게 하는 방법을 찾아 온 과정이다.

## 일반 설명

### 1. 등장 배경 (1960년대): 한 기계 안의 동시 실행

- 1960년대에 멀티프로그래밍과 시분할 운영체제가 나오면서, 여러 실행 흐름이 메모리와 장치를 함께 쓰게 됐다.
- 두 흐름이 같은 데이터를 **읽고 → 고치고 → 쓰는** 사이에 서로 끼어들면 결과가 틀어진다. 이것을 **경쟁 조건**(race condition)이라고 한다.
- **Dijkstra(1965)** 는 이 문제를 **상호 배제**(mutual exclusion)로 정식화했다. "임계 구역에는 한 번에 하나만 들어간다"는 조건에, "들어가려는 쪽이 영원히 기다리지 않는다"는 조건을 더했다. 같은 해에 **세마포어**(P/V 연산)도 내놓았다.
- 비슷한 시기 하드웨어에는 test-and-set 같은 **원자 명령**이 들어갔다. 이후 모든 락은 이런 명령 위에 만들어진다.

### 2. 주요 변천

| 시기 | 사건 | 풀려던 문제 |
|---|---|---|
| 1965 | Dijkstra: 상호 배제 문제, 세마포어 | 공유 자원의 동시 수정 |
| 1971 | Coffman 등: 데드락 **4조건** | 서로 기다리다 영원히 멈춤 → [장애 유형](./05-failure-modes.md#2-데드락) |
| 1973~74 | Brinch Hansen·Hoare: **모니터** | 세마포어는 P/V 짝을 빠뜨리기 쉽다 → 락과 조건 대기를 언어 구조로 묶음 |
| 1974 | Lamport: 빵집(bakery) 알고리즘 | 하드웨어 원자 명령 없이도 상호 배제가 가능함을 보임 |
| 1975~76 | Gray 등: 락 **단위**(granularity) | 크게 잠그면 느리고, 잘게 잠그면 관리 비용이 든다 |
| 1981 | Kung·Robinson: **낙관적 동시성 제어** | 충돌이 드물면 미리 잠그는 비용 자체가 낭비 |
| 1989 | Gray·Cheriton: **lease** | 락을 쥔 쪽이 죽으면 락이 영원히 남는다 → 시간 제한 보유 |
| 1991 | Herlihy: wait-free 동기화 / Mellor-Crummey·Scott: **MCS 락** | 락 보유자가 멈추면 모두 멈춤 / 스핀 락이 코어 수에 비례해 느려짐 |
| 1997 | Mars Pathfinder **우선순위 역전** | 낮은 우선순위 작업이 쥔 락 때문에 높은 우선순위 작업이 멈춤 → [장애 유형](./05-failure-modes.md#4-우선순위-역전) |
| 2002 | Linux **futex**, RCU | 경합 없는 락까지 시스템 콜을 부르는 비용 / 읽기가 대부분인 데이터의 락 비용 |
| 2006 | Google **Chubby** | 여러 서버 사이의 상호 배제. lease와 sequencer(fencing token) |
| 2013~21 | Intel TSX 등장과 퇴장 | 하드웨어 트랜잭션으로 락을 생략하려 했으나, 결함과 보안 문제로 2021년부터 기본 비활성화 |
| 2015 | Linux **qspinlock** (4.2) | MCS 방식 대기열로 많은 코어에서도 공정하고 빠른 스핀 락 |
| 2016 | Kleppmann의 분산 락 분석 | lease만으로는 "멈췄다 깨어난 보유자"를 막지 못한다 → fencing token이 필요 |

흐름을 세 갈래로 줄이면 이렇다.

| 갈래 | 질문 | 답의 변화 |
|---|---|---|
| 정확성 | 동시에 둘이 들어가지 않게 하려면? | 소프트웨어 알고리즘 → 하드웨어 원자 명령 |
| 비용 | 락을 더 싸게 하려면? | 늘 잠금 → 경합이 있을 때만 커널에 감(futex) → 아예 안 잠금(낙관적, lock-free, RCU) |
| 해제 | 보유자가 사라지면? | 함께 사라짐(같은 프로세스 안) → 시간 제한(lease) → 오래된 보유자 거부(fencing) |

### 3. 현재 상태 (2026년 12월)

- **바닥은 원자 명령이다.** OS 커널 락, 언어 런타임 락, DB 내부 락, 분산 락 모두 결국 하나의 원자 연산 위에 선다 → [개요 — 원자 연산](./02-overview.md#3-바닥에는-원자-연산이-있다).
- **경합이 없으면 거의 공짜다.** 대부분의 락은 "먼저 CAS로 시도하고, 실패할 때만 잠깐 돌다가 잠든다"는 혼합 방식을 쓴다.
- **락을 덜 쓰는 쪽으로 간다.** 불변 데이터, 단일 작성자, 원자 연산, 낙관적 검사, RCU 같은 방법을 락보다 먼저 검토한다 → [트레이드오프 — 대안 비교](./03-tradeoffs.md#4-대안-비교).
- **하드웨어 트랜잭션 메모리는 주류가 되지 못했다.** 락을 대신할 범용 수단은 아직 없다.

## 관련 문서

- [락 개요와 공통 구조](./02-overview.md)
- [락 트레이드오프와 선택 기준](./03-tradeoffs.md)
- [락 사용 시 흔한 함정과 해결 방법](./04-pitfalls.md)
- [락 장애 유형과 대응](./05-failure-modes.md)
- 구현별 역사: [Java 락](../../java/0002-java-lock/01-history.md), [MySQL 락](../../database/0004-mysql-lock/01-history.md), [Redis 락](../../database/0005-redis-lock/01-history.md)

## 참고 자료

- [Dijkstra — Solution of a Problem in Concurrent Programming Control (1965)](https://dl.acm.org/doi/10.1145/365559.365617)
- [Coffman, Elphick, Shoshani — System Deadlocks (1971)](https://dl.acm.org/doi/10.1145/356586.356588)
- [Hoare — Monitors: An Operating System Structuring Concept (1974)](https://dl.acm.org/doi/10.1145/355620.361161)
- [Gray, Cheriton — Leases (1989)](https://dl.acm.org/doi/10.1145/74851.74870)
- [Mellor-Crummey, Scott — Algorithms for Scalable Synchronization (1991)](https://dl.acm.org/doi/10.1145/103727.103729)
- [Franke, Russell, Kirkwood — Fuss, Futexes and Furwocks (OLS 2002)](https://kernel.org/doc/ols/2002/ols2002-pages-479-495.pdf)
- [Phoronix — Queue Spinlocks Coming For Linux 4.2](https://www.phoronix.com/news/Queue-Spinlocks-Linux-4.2)
- [Intel — TSX 기본 비활성화 안내](https://www.intel.com/content/www/us/en/support/articles/000059422.html)
- [Burrows — The Chubby lock service (2006)](https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/)
- [Kleppmann — How to do distributed locking (2016)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
