---
type: inquiry
created: 2026-12-06
author: agent
model: claude-opus-5-5
---

# Redis 락이 장애 조치 때 사라지는 것을 줄이는 방법: WAIT와 Redlock

## 쉬운 설명

Redis는 락을 적은 뒤 복사본에 **나중에** 옮겨 적는다. 그 사이에 원본이 사라지면 락도 사라진다. 이를 줄이는 방법은 두 가지다. 복사본에 옮겨 적었는지 **확인하고 넘어가거나**(WAIT), 서로 모르는 공책 다섯 권 중 **세 권 이상에 적거나**(Redlock). 둘 다 비용이 커서 실무에서는 잘 고르지 않는다.

## 일반 설명

### 1. `WAIT`: 복제를 확인하고 진행

```
SET lock:order:42 <token> NX PX 30000
WAIT 1 100      # replica 1대가 받을 때까지 최대 100ms 대기
```

- replica가 락 키를 받았는지 확인한 뒤 진행하므로, 장애 조치 때 락이 사라질 확률이 줄어든다.
- **0이 되지는 않는다.** `WAIT`는 replica가 받았음을 확인할 뿐, 그 replica가 승격된다는 보장도, 디스크에 기록했다는 보장도 없다.
- 획득마다 지연이 늘어난다.

### 2. Redlock: 독립 마스터 N개의 과반

**서로 복제하지 않는 독립 마스터 N개**(보통 5)를 쓴다.

1. 현재 시각을 잰다.
2. N개 모두에 같은 키·토큰으로 `SET NX PX ttl`을 보낸다. 각 요청은 TTL보다 훨씬 짧은 시간 제한으로.
3. **과반(N/2+1)** 에서 성공했고, 걸린 시간이 TTL보다 짧으면 획득. 남은 유효 시간 = TTL − 걸린 시간 − 시계 오차 보정.
4. 실패하면 **모든 노드**에서 해제한다(성공 응답을 못 받은 노드에도).

복제가 없으므로 마스터 1~2대가 죽어도 과반이 남는다. 대신 노드가 재시작할 때 **TTL 이상 늦게 재가입**하거나 매 쓰기마다 fsync해야 안전하다는 전제가 붙는다.

### 3. 실무에서 잘 고르지 않는 이유

| 방법 | 남는 문제 | 대가 |
|---|---|---|
| `WAIT` | 유실 확률을 줄일 뿐 0이 아님 | 획득 지연 |
| Redlock | 보유자가 멈춘 사이 TTL이 끝나는 문제는 그대로. fencing token을 주지 않음. 시간 가정에 기댐 (Kleppmann의 비판) | 운영할 Redis가 5배 |

- 효율용 락이면 단일 Redis나 Sentinel로 충분하다.
- 정확성용 락이면 Redis를 몇 대 두든 보유자 멈춤 문제는 남는다. 정확성은 보호 대상의 fencing·DB 제약이 맡고, 락 서비스가 정확해야 하면 etcd·ZooKeeper를 검토한다 → [락 트레이드오프 — 효율용인가, 정확성용인가](../../knowledge/cs/0001-lock/03-tradeoffs.md#3-효율용인가-정확성용인가).

## 관련 문서

- [Redis 락의 역사 — Redlock 논쟁의 요지](../../knowledge/database/0005-redis-lock/01-history.md#3-redlock-논쟁의-요지)
- [Redis 락 개요 — Redlock](../../knowledge/database/0005-redis-lock/02-overview.md#6-redlock)
- [Redis 락 트레이드오프 — 배포 형태](../../knowledge/database/0005-redis-lock/03-tradeoffs.md#43-배포-형태--장애-조치-때-락을-잃어도-되나)
- [Redis 복제는 Raft가 아니다](../distributed-systems/0010-redis-replication-vs-raft-and-write-durability.md)

## 참고 자료

- [Distributed Locks with Redis — Redis Docs](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)
- [WAIT — Redis Docs](https://redis.io/docs/latest/commands/wait/)
- [The Redlock Algorithm — redis.antirez.com](https://redis.antirez.com/fundamental/redlock.html)
- [Martin Kleppmann — How to do distributed locking (2016)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [antirez — Is Redlock safe? (2016)](https://www.antirez.com/news/101)
