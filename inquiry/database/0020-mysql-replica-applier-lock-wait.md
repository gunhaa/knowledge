---
type: inquiry
created: 2026-12-06
author: agent
model: claude-opus-5-5
---

# MySQL replica의 복제 적용(applier)도 락을 기다리나

## 쉬운 설명

replica는 primary가 쓴 내용을 **그대로 따라 쓰는 사람**이다. 그런데 누가 replica의 공책 한 줄을 붙잡고 있으면, 따라 쓰는 사람도 그 줄에서 멈춰 기다린다. 그 사이 primary는 계속 앞서 나가서 replica가 점점 뒤처진다.

## 일반 설명

### 1. applier도 행 락을 건다

replica의 SQL 적용 스레드(applier)는 primary에서 온 변경을 일반 트랜잭션처럼 실행한다. 그래서 replica에서 사용자가 `SELECT ... FOR UPDATE`나 긴 트랜잭션을 실행하면, applier가 그 행에서 락을 기다리고 **복제 지연**이 생긴다.

- 대응: replica는 읽기 전용(`super_read_only=ON`)으로 두고 잠금 읽기를 하지 않는다.

### 2. 멀티스레드 applier의 락 대기

| 설정 | 동작 |
|---|---|
| `replica_parallel_workers` | 여러 작업자가 병렬로 적용한다. 작업자끼리 락 대기·데드락이 날 수 있다 |
| `replica_transaction_retries` (기본 10) | 락 대기·데드락으로 실패한 적용을 이만큼 자동 재시도. 그래도 실패하면 SQL 스레드가 멈춘다(`Replica_SQL_Running: No`) |
| `replica_preserve_commit_order` (8.0.27+ 기본 ON) | primary와 같은 커밋 순서를 지키느라 작업자가 서로 기다린다. 이 대기와 행 락 대기가 엇갈리면 InnoDB가 감지해 한쪽을 재시도시킨다 |

### 3. 왜 HA에 중요한가

복제 지연이 커지면 장애 조치 때 유실 범위와 승격 시간이 함께 늘어난다. replica의 락 대기는 복제 지연의 원인 중 하나다 → [고가용성 흔한 함정 — 복제 지연](../../knowledge/distributed-systems/0002-high-availability/04-pitfalls.md#7-복제-지연을-무시하고-replica에서-읽음-실수).

## 관련 문서

- [MySQL 락 — 복제에서의 락](../../knowledge/database/0004-mysql-lock/05-failure-modes.md#4-복제에서의-락)
- [MySQL 장애 대응 — 장애 때 생기는 문제](../../knowledge/database/0001-mysql/05-failure-modes.md#3-장애-때-생기는-문제)

## 참고 자료

- [MySQL 8.4 Reference Manual — Replication Replica Options](https://dev.mysql.com/doc/refman/8.4/en/replication-options-replica.html)
