---
type: knowledge
created: 2026-11-18
author: agent
model: claude-opus-5-5
---

# Redis 장애 대응과 고가용성

## 쉬운 설명

책상 서랍(Redis)이 하나뿐이면 서랍이 고장 났을 때 모두가 창고로 달려가야 한다. 그래서 **똑같이 베껴 둔 서랍(레플리카)** 을 옆에 두고, **감시자(Sentinel)** 가 원래 서랍이 고장 나면 베낀 서랍을 새 주인으로 정한다. 다만 베끼는 데 아주 잠깐 시차가 있어서, 고장 직전에 넣은 물건 몇 개는 없어질 수 있다.

## 일반 설명

### 1. 장애 유형

| 장애 | 영향 | 1차 대응 |
|---|---|---|
| 프로세스 종료(크래시, OOM Killer) | 해당 노드 응답 없음, 영속성 꺼져 있으면 데이터 전부 소실 | 재시작 + RDB/AOF 로드, 또는 레플리카 승격 |
| 노드·AZ 장애 | 마스터라면 쓰기 불가 | Sentinel/Cluster 자동 장애 조치 |
| 네트워크 분리 | **스플릿 브레인** — 옛 마스터와 새 마스터가 동시에 쓰기 수신 | 과반수 합의 + `min-replicas-to-write` |
| 복제 지연·중단 | 장애 조치 시 유실 폭 증가, 레플리카 읽기에 옛 데이터 | 복제 백로그·대역폭 점검 |
| 디스크 문제(AOF 손상, 디스크 풀) | 재시작 실패, `MISCONF` 에러로 쓰기 거부 | `redis-check-aof --fix`, 디스크 확보 |
| 운영 실수(`FLUSHALL`, 잘못된 `DEL` 패턴) | 데이터 일괄 삭제 — **복제되어 레플리카에서도 사라짐** | 백업에서 복원, 위험 명령 차단 |
| Redis 전체 다운 | 캐시 의존 서비스가 DB로 몰려 연쇄 장애 | 클라이언트 폴백·서킷 브레이커 (5장) |

### 2. 영속성: 재시작 후 무엇이 남나

| 설정 | 유실 범위(RPO) | 재시작 시간 | 비고 |
|---|---|---|---|
| 영속성 없음 | 전부 | 즉시 | 순수 캐시 |
| RDB만 (`save 3600 1 300 100 60 10000`) | 마지막 스냅샷 이후 전부 (수 분) | 빠름 (바이너리 로드) | 백업 파일로 쓰기 좋음 |
| AOF `everysec` | 최대 약 1초 | RDB보다 느림 | |
| AOF `always` | 거의 없음 | 느림 | 쓰기 성능 크게 저하 |
| **RDB + AOF 혼합** | 약 1초 | 빠름 (RDB 프리앰블 + 이후 AOF) | |

용도별로 어떤 설정을 고를지는 [트레이드오프 — 영속성 모드](./03-tradeoffs.md#31-영속성-모드--무엇을-잃어도-되나로-고른다)에 있다.

- 7.0+는 **Multi-part AOF**(base 파일 + 증분 파일 + manifest)로 재작성 중 안정성이 개선됐다.
- RDB 저장 실패 시 기본적으로 쓰기를 거부한다(`stop-writes-on-bgsave-error yes`) → `MISCONF` 에러. 디스크·권한·메모리(fork 실패)를 먼저 확인한다.

### 3. 복제 · Sentinel · Cluster: 세 구성의 관계

공통 개념(외부 감시자 대 내장 투표, 비동기 복제, 쿼럼)은 [고가용성 개요](../../distributed-systems/0002-high-availability/02-overview.md)에 있다. 셋은 따로 있는 기술이 아니라 **겹쳐 쌓인 구성**이다. 복제 위에 자동 장애 조치를 얹으면 Sentinel, 거기에 샤딩을 더하고 장애 조치를 노드 안에 내장하면 Cluster다.

| 구성 | 복제 | 자동 장애 조치 | 샤딩 |
|---|---|---|---|
| 복제만 (Master–Replica) | O | X (사람이 `REPLICAOF NO ONE`으로 승격) | X |
| **Sentinel** | O | O (**외부** Sentinel 프로세스가 감시·투표) | X |
| **Cluster** | O (샤드마다) | O (**내장**, 마스터들이 투표) | O (16384 슬롯) |

**세 구성 모두에 해당하는 것**

- 복제는 **비동기**다. 마스터는 자기 메모리에 반영하자마자 클라이언트에 OK를 보내고, 레플리카에는 나중에 전파한다. 그래서 장애 조치 때 **응답한 쓰기가 사라질 수 있다**(4장).
- 장애 조치의 투표는 **새 마스터를 고르는 데만** 쓴다. 쓰기마다 과반 확인을 받는 Raft 같은 합의가 아니다 → [Redis 복제와 Raft의 차이](../../../inquiry/distributed-systems/0010-redis-replication-vs-raft-and-write-durability.md).
- 투표가 성립하려면 과반이 살아 있어야 한다. Sentinel은 **3대 이상·홀수·서로 다른 장애 도메인**, Cluster는 **마스터 3 + 레플리카 3** 이상.
- 복제 백로그(`repl-backlog-size`, 기본 1MB)가 작으면 잠깐만 끊겨도 전체 동기화(`fork()` + RDB 전송)가 반복된다. 쓰기량 × 예상 단절 시간 이상으로 키운다.

**Sentinel에서 볼 것**

- `quorum`은 "다운 판정"에만 쓰이고, 실제 장애 조치는 **전체 Sentinel의 과반** 승인이 필요하다.
- 승격 대상은 우선순위 → 복제 오프셋이 가장 앞선 레플리카 순으로 고른다.
- 클라이언트는 마스터 주소를 하드코딩하지 않고 Sentinel에 묻는다(`SENTINEL get-master-addr-by-name`). Lettuce·Jedis·Redisson 모두 지원한다.

**Cluster에서 볼 것**

- 프록시가 없다. **클라이언트가** 키의 슬롯(`CRC16(key) % 16384`)을 계산해 맡은 노드로 바로 보내고, 슬롯 표가 낡았으면 노드가 `MOVED`로 안내한다.
- 한 샤드의 마스터와 레플리카가 **모두** 죽으면 그 슬롯이 사라진다. 기본값(`cluster-require-full-coverage yes`)이면 **클러스터 전체가 요청을 거부**하고, `no`면 살아 있는 슬롯만 서비스한다.
- 마스터와 너무 오래 끊겼던 레플리카는 승격 자격이 없다(`cluster-replica-validity-factor`). 레플리카를 잃은 마스터에는 다른 샤드의 남는 레플리카가 옮겨 온다(**replica migration**).
- 계획된 전환은 레플리카에서 `CLUSTER FAILOVER`(동기화를 마친 뒤 전환해 유실 없음).

Sentinel과 Cluster 중 무엇을 고를지는 [트레이드오프 — 배포 형태](./03-tradeoffs.md#33-배포-형태--크기와-쓰기량으로-고른다)에 있다.

### 4. 데이터 유실과 스플릿 브레인

**비동기 복제의 유실 창**

```
Client ──SET x 1──▶ Master ──OK──▶ Client
                      │ (전파 전 마스터 사망)
                      ✗
Replica 승격 → x 없음
```

**스플릿 브레인**

```
네트워크 분리
[옛 Master + Client A]   |   [Replica + Sentinel 과반 + Client B]
  계속 쓰기 받음          |    Replica를 새 Master로 승격
→ 분리 해소 후 옛 Master가 레플리카로 강등되며 그동안 받은 쓰기 전부 폐기
```

| 대책 | 효과 | 대가 |
|---|---|---|
| `min-replicas-to-write 1` + `min-replicas-max-lag 10` | 레플리카와 연결이 끊긴 고립 마스터가 **쓰기 거부** → 유실 폭을 최대 lag 초로 제한 | 레플리카가 모두 죽으면 마스터도 쓰기 불가 |
| `WAIT numreplicas timeout` | 이 쓰기가 N개 레플리카에 도달할 때까지 대기 | 지연 증가. 그래도 **강한 일관성 보장은 아님**(장애 조치가 덜 최신 레플리카를 고를 수 있음) |
| `WAITAOF numlocal numreplicas timeout` (7.2+) | 로컬·레플리카 AOF에 fsync됐는지까지 확인 | 지연 더 증가 |
| 원장은 RDBMS에 | Redis 유실을 허용 가능한 파생 데이터로 한정 | 설계 비용 |

위 대책으로도 유실을 0으로 만들 수는 없다. 유실이 전혀 없어야 할 때의 선택지(MemoryDB 같은 내구성 있는 호환 서비스, 원장을 RDBMS에 두기)는 [트레이드오프 — 영속성 모드](./03-tradeoffs.md#31-영속성-모드--무엇을-잃어도-되나로-고른다)에서 다룬다. 쿼럼·펜싱 같은 제품 공통의 스플릿 브레인 방지 원리는 [고가용성 구성 방식 — replica vs cluster](../../../inquiry/distributed-systems/0009-high-availability-replication-vs-cluster-and-patterns.md)에 있다.

### 5. 클라이언트 측 장애 대응

Redis 자체의 HA만큼 중요한 것이 **애플리케이션이 Redis 장애를 어떻게 견디는가**다. 패턴의 원리는 [Resilience 세트](../../distributed-systems/0003-resilience/02-overview.md)에 있고, 여기서는 Redis에 적용할 때 볼 것만 둔다.

| 항목 | 권장 |
|---|---|
| 타임아웃 | 연결·명령 타임아웃을 짧게(수십~수백 ms). 기본값(수 초~무제한)이면 Redis 지연이 앱 스레드 고갈로 번진다 |
| 재연결·토폴로지 갱신 | Lettuce: `ClusterTopologyRefreshOptions`의 주기적·적응형 갱신 활성화. 장애 조치 후 옛 마스터에 계속 붙는 문제 방지 |
| 서킷 브레이커 | Redis 실패율이 높으면 일정 시간 Redis 호출을 건너뛰고 DB로 직행(Resilience4j 등) |
| 폴백 | 캐시 미스로 처리하고 DB 조회. 단, **DB가 그 트래픽을 감당할 수 있는지** 부하 테스트로 확인 |
| 캐시 워밍 | 장애 조치·재시작 후 빈 캐시로 인한 stampede 대비 — 핵심 키 미리 적재, 요청 합치기 |
| 멱등성 | 타임아웃 후 재시도하면 `INCR` 같은 명령이 두 번 적용될 수 있다. 재시도 가능한 연산만 재시도 |

### 6. 백업과 재해 복구(DR)

- **백업**: `BGSAVE`로 만든 RDB 파일을 주기적으로 오브젝트 스토리지(S3 등)에 복사. 레플리카에서 떠서 마스터 부하를 피한다.
- **복원 훈련**: RDB를 새 인스턴스에 로드해 키 수·샘플 값을 검증.
- **리전 간 DR**:
  - 자체 구성: 다른 리전에 레플리카(지연·대역폭 고려), 또는 주기적 RDB 전송
  - AWS ElastiCache **Global Datastore**: 리전 간 비동기 복제, 보조 리전 승격
  - Redis Enterprise / Redis Cloud **Active-Active**: CRDT 기반 다중 리전 동시 쓰기
- **RTO/RPO 정리**:

| 구성 | RPO(유실) | RTO(복구 시간) |
|---|---|---|
| 단일 노드 + RDB | 수 분 | 재시작·로드 시간 |
| 단일 노드 + AOF | ~1초 | 재시작·로드 시간 |
| Sentinel / Cluster | 복제 지연만큼 (보통 1초 미만) | 감지 시간 + 승격 (보통 수~수십 초) |
| MemoryDB | 거의 0 | 수 초~수십 초 |

### 7. 매니지드 서비스의 HA

| 서비스 | HA 방식 |
|---|---|
| AWS ElastiCache (Valkey/Redis OSS) | Multi-AZ 자동 장애 조치(클러스터 모드면 자동 활성), `ReplicationLag` 지표로 유실 폭 감시 |
| AWS MemoryDB | 다중 AZ 트랜잭션 로그 → 내구성 있는 기본 저장소로 사용 가능 |
| Google Memorystore | 표준 티어 자동 장애 조치, 클러스터 모드 |
| Azure Cache for Redis / Azure Managed Redis | 존 중복, 지역 복제 |

매니지드여도 **장애 조치 중 수~수십 초의 연결 끊김은 발생**한다. 5장의 클라이언트 대응은 여전히 필요하다.

### 8. 장애 훈련

| 시나리오 | 방법 |
|---|---|
| 마스터 다운 | 마스터 프로세스 종료, 또는 `DEBUG SLEEP 30`으로 응답 정지 흉내 |
| 계획된 전환 | `SENTINEL FAILOVER mymaster`, 레플리카에서 `CLUSTER FAILOVER` |
| 매니지드 | ElastiCache `TestFailover` API |
| 확인할 것 | 앱 에러율·지연이 언제 회복되는지, 유실된 쓰기, DB 부하 급증 여부 |

## 관련 문서

- [Redis의 역사](./01-history.md)
- [Redis 개요와 기본 사용법](./02-overview.md)
- [Redis 트레이드오프와 선택 기준](./03-tradeoffs.md)
- [Redis 운영 시 흔한 함정과 해결 방법](./04-pitfalls.md)
- [고가용성 구성 방식 — replica vs cluster, 쿼럼, DR 전략](../../../inquiry/distributed-systems/0009-high-availability-replication-vs-cluster-and-patterns.md)

## 참고 자료

- [Redis Docs — High availability with Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
- [Redis Docs — Redis cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Redis Docs — Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
- [Redis Docs — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
- [Amazon ElastiCache Well-Architected Lens — Reliability Pillar](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/ReliabilityPillar.html)
- [Minimizing downtime with Multi-AZ — Amazon ElastiCache](https://docs.aws.amazon.com/de_de/AmazonElastiCache/latest/dg/multi-az.html)
- [How to Handle Split-Brain Scenarios in Redis — OneUptime](https://oneuptime.com/blog/post/2026-03-31-redis-handle-split-brain-scenarios/view)
- [How to Handle Redis Network Partitions — OneUptime](https://oneuptime.com/blog/post/2026-03-31-redis-how-to-handle-redis-network-partitions/view)
- [Redis Cluster vs Redis Sentinel: When to Use Which — OneUptime](https://oneuptime.com/blog/post/2026-03-31-redis-redis-cluster-vs-redis-sentinel-when-to-use-which/markdown)
- [Network Partitioning and Consistency Trade-offs — Stanza](https://www.stanza.dev/courses/redis-clustering/cross-region-deployments/redis-clustering-network-partitioning)
- [Redis 클러스터 아키텍처와 고가용성 운영 가이드 — youngju.dev](https://www.youngju.dev/blog/database/2026-03-12-redis-cluster-sentinel-high-availability-memory-optimization.en)
