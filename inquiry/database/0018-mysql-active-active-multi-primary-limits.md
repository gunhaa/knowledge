---
type: inquiry
created: 2026-12-06
author: agent
model: claude-opus-5-5
---

# MySQL Active-Active(멀티 primary)는 무엇이 다르고, 왜 기본값이 아닌가

## 쉬운 설명

Active-Active는 **공책 여러 권에 여러 사람이 동시에 쓰고, 나중에 맞춰 보는 방식**이다. 한 권이 없어져도 바로 다른 공책에 쓰면 되지만, 두 사람이 같은 줄을 고쳤으면 맞춰 볼 때 한쪽 글씨를 지워야 한다. 그래서 같은 줄을 자주 고치는 일에는 맞지 않는다.

## 일반 설명

### 1. 구조

```mermaid
flowchart LR
    app["애플리케이션"] --> n1["노드 1"] & n2["노드 2"] & n3["노드 3"]
    n1 <-- "커밋 전 충돌 검사<br/>(과반 합의·인증)" --> n2
    n2 <--> n3
    n1 <--> n3
    n2 -. "같은 행을 먼저 커밋한 쪽이 이김<br/>진 쪽은 커밋 시 롤백" .-> app
```

MySQL에서는 Group Replication 멀티 primary 모드와 Galera(Percona XtraDB Cluster, MariaDB Galera)가 이 구조다.

- 노드 하나가 죽어도 **승격 단계가 없다**. 다른 노드로 보내면 된다. 과반이 남아야 하는 것은 같다.
- **쓰기 처리량은 늘지 않는다.** 모든 노드가 모든 쓰기를 적용하기 때문이다. 쓰기 확장이 목적이면 샤딩(Vitess, TiDB)을 본다.

### 2. 장애가 없어도 생기는 제약

| 제약 | 결과 |
|---|---|
| **락이 노드 간에 공유되지 않는다** | 노드 A의 `FOR UPDATE`가 노드 B의 같은 행 수정을 막지 못한다. 둘 다 진행하다가 커밋할 때 인증(certification)에서 한쪽이 실패 |
| **인증이 gap lock을 고려하지 않는다** | gap lock 정보는 InnoDB 밖으로 나가지 않는다 → REPEATABLE READ의 팬텀 방지가 노드를 넘어서는 보장되지 않는다 |
| `SELECT ... FOR UPDATE`가 데드락을 낼 수 있다 | 매뉴얼에 명시된 제약 |
| SERIALIZABLE 불가, 연쇄 외래 키 불일치 위험 | 멀티 primary 모드의 제약 목록 |
| 같은 객체의 DDL과 DML을 다른 노드에서 동시에 실행할 수 없음 | DDL은 한 노드로 모은다 |

### 3. Group Replication 자체의 제약 (단일 primary 포함)

| 항목 | 값 |
|---|---|
| 최대 멤버 수 | 9대 |
| 테이블 | 모든 테이블에 PK 필수 |
| 트랜잭션 크기 | 한도(기본 약 143MiB)를 넘으면 롤백 |

### 4. 그래도 쓴다면

- `group_replication_enforce_update_everywhere_checks=ON`
- 같은 행을 쓰는 작업은 한 노드로 라우팅한다.
- 커밋 실패를 재시도하고, 롤백되는 쪽이 이미 실행한 외부 작업은 멱등키로 막는다.
- 노드 사이 상호 배제가 필요하면 DB 락 대신 유니크 키·버전 조건부 쓰기로 커밋할 때 충돌을 잡는다.

MySQL 공식 문서의 기본값과 InnoDB Cluster의 기본 구성은 모두 **단일 primary**다.

## 관련 문서

- [고가용성 개요 — Active-Standby vs Active-Active](../../knowledge/distributed-systems/0002-high-availability/02-overview.md#3-구조-active-standby-vs-active-active)
- [MySQL 트레이드오프 — 고가용성 구성](../../knowledge/database/0001-mysql/03-tradeoffs.md#33-고가용성-구성)
- [MySQL 락 — Group Replication multi-primary](../../knowledge/database/0004-mysql-lock/05-failure-modes.md#5-group-replication-multi-primary)

## 참고 자료

- [Group Replication Limitations — MySQL 9.7 Reference Manual](https://dev.mysql.com/doc/refman/9.7/en/group-replication-limitations.html)
- [Multi-Primary Mode — MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/group-replication-multi-primary-mode.html)
- [Tolerating Network Partitioning — MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/group-replication-network-partitioning.html)
