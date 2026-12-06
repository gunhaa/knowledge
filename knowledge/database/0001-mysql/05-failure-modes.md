---
type: knowledge
created: 2026-11-18
verified: 2026-11-30
author: agent
model: claude-opus-5-5
---

# MySQL 장애 대응과 고가용성

## 쉬운 설명

MySQL은 **원본 한 대에만 쓰고 나머지는 베껴 쓰는** 구조라서, 원본이 멈추면 베낀 쪽을 새 원본으로 세우기 전까지 쓰기가 멈춘다. 베끼는 데 시차가 있으면 그 사이 쓴 내용을 잃고, 연결이 끊긴 틈에 원본이 둘이 되면 서로 다른 내용을 쓴다. 실수로 지운 것은 베낀 쪽에서도 똑같이 지워진다.

## 일반 설명

### 1. 장애 유형

| 장애 | 장애 지점 | 영향 | 대응 |
|---|---|---|---|
| 서버 크래시·재시작 | mysqld, 호스트 | 재시작까지 중단. 커밋된 데이터는 redo log·binlog가 커밋마다 디스크에 기록되는 기본 설정(`innodb_flush_log_at_trx_commit=1`, `sync_binlog=1`)이면 남는다 | 재시작 시 크래시 복구(redo 재적용)가 자동으로 돈다. 두 설정을 낮췄다면 최대 약 1초 유실을 받아들인 것 |
| primary 장애 | primary 노드 | **쓰기 중단** | 장애 조치로 standby 승격 → [2절](#2-고가용성-구조와-장애-조치) |
| 네트워크 분리 | 노드 사이 네트워크 | 구성에 따라 **스플릿 브레인** 또는 **쓰기 중단** | [3절](#3-장애-때-생기는-문제) |
| 복제 지연·중단 | replica의 적용 스레드 | replica 읽기에 옛 데이터, 장애 조치 때 유실·지연 증가 | [3절](#3-장애-때-생기는-문제) |
| 운영 실수 (`DROP TABLE`, 조건 빠진 `DELETE`) | 사람 | **replica에도 그대로 복제**되어 같이 사라짐 | 백업 + 시점 복구 → [4절](#4-복제로-못-막는-장애-운영-실수) |
| AZ·리전 장애 | 데이터센터 | 그 안의 노드 전체 중단 | 노드를 AZ에 나눠 두기, 리전 간 복제 → [2절](#2-고가용성-구조와-장애-조치) |

### 2. 고가용성 구조와 장애 조치

구조·복제 동기화·장애 조치 주체의 공통 개념은 [고가용성 개요](../../distributed-systems/0002-high-availability/02-overview.md)에 있다. 여기서는 MySQL에서 장애 조치가 어떻게 진행되는지만 본다.

#### Active-Standby: 쓰기는 한 대, 나머지는 대기

```mermaid
flowchart LR
    app["애플리케이션"] --> r["라우터·프록시·DNS<br/>(MySQL Router, 클러스터 엔드포인트)"]
    r -- "읽기·쓰기" --> p["primary"]
    r -. "읽기 (선택)" .-> s1["standby 1"]
    p -- "binlog 복제<br/>또는 과반 합의" --> s1
    p -- "binlog 복제<br/>또는 과반 합의" --> s2["standby 2"]
    p -. "장애" .-x r
    s1 -. "승격 → 새 primary" .-> r
```

장애 조치 순서: **장애 감지 → 승격할 standby 선택 → 아직 적용 안 한 변경 적용 → 라우팅 전환 → 클라이언트 재연결**. 구성마다 이 단계를 누가 하느냐가 다르다.

| 구성 | 장애 조치 주체 | 장애 때 동작 |
|---|---|---|
| 비동기·반동기 replica | 사람 또는 외부 관리 도구 | 감지·승격·라우팅 전환을 따로 해야 한다. 전송되지 않은 트랜잭션은 잃는다 |
| **InnoDB Cluster** | 그룹 자체 (과반 합의) | 남은 과반이 새 primary를 뽑고 MySQL Router가 연결을 옮긴다. 과반이 안 남으면 쓰기가 멈춘다 |
| 매니지드 (RDS, Aurora) | 클라우드 업체 | 수십 초~2분 안팎. 형태별 차이 → [MySQL Active-Standby의 세부 선택](../../../inquiry/database/0019-mysql-ha-failover-and-managed-options.md#2-aws-매니지드-형태) |

#### Active-Active

Group Replication 멀티 primary와 Galera가 이 구조다. 노드 하나가 죽어도 승격 단계는 없지만, 장애가 없을 때도 같은 행을 다른 노드에서 고친 트랜잭션이 커밋 때 롤백되고, `FOR UPDATE` 락은 노드 안에서만 유효하다. 제약 목록은 [MySQL Active-Active의 제약](../../../inquiry/database/0018-mysql-active-active-multi-primary-limits.md), 락 관점은 [MySQL 락 — Group Replication multi-primary](../0004-mysql-lock/05-failure-modes.md#5-group-replication-multi-primary).

### 3. 장애 때 생기는 문제

커밋 유실, 스플릿 브레인, 과반 상실, 장애 조치 지연의 원리는 [고가용성 장애 유형](../../distributed-systems/0002-high-availability/05-failure-modes.md)에 있다. 여기서는 MySQL에서 볼 것만 정리한다.

| 문제 | MySQL에서 | 대응 |
|---|---|---|
| **반동기 강등** | replica ACK가 `rpl_semi_sync_source_timeout`(기본 10초) 안에 안 오면 비동기로 강등 → 그 뒤 장애 조치 때 커밋 유실 | 강등을 지표로 감시. ACK를 줄 replica를 2대 이상 |
| **스플릿 브레인** | 외부 관리 도구 구성에서 고립된 옛 primary가 쓰기를 계속 받음 | 옛 primary 차단(`super_read_only`, 네트워크 차단), 또는 InnoDB Cluster |
| **과반 상실** | InnoDB Cluster 소수 쪽 트랜잭션이 막힌 채 대기 | 노드를 서로 다른 AZ에. 강제 복구(`forceQuorumUsingPartitionOf()`)는 다른 쪽이 정말 멈췄는지 확인한 뒤의 최후 수단 |
| **복제 지연** | 대량 트랜잭션, PK 없는 테이블, replica 성능, replica의 락 대기([applier inquiry](../../../inquiry/database/0020-mysql-replica-applier-lock-wait.md)) | 원인을 고치고, 쓰기 직후 읽기는 primary로 |
| **복제 중단** | 중복 키·누락 행 같은 불일치로 적용 스레드가 멈춤 → 그 replica는 승격 후보에서 빠짐 | 무작정 건너뛰지 말고 원인 확인. 불확실하면 Clone으로 replica 재구축 |

### 4. 복제로 못 막는 장애: 운영 실수

복제는 실수까지 그대로 옮기므로 **백업을 대신하지 못한다.**

| 수단 | 막아 주는 것 | 한계 |
|---|---|---|
| 정기 백업 (논리·물리·스냅샷) | 데이터 전체 상실 | 백업 시점 이후 변경은 없음 |
| 백업 + binlog 재생 (**시점 복구, PITR**) | 사고 직전 시각까지 복원 | binlog 보관 기간이 백업 주기보다 길어야 한다. 복원에 시간이 걸린다(RTO) |
| 지연 복제 replica (예: 1시간 늦게 적용) | 지연 시간 안의 실수는 그 replica에서 바로 꺼냄 | 지연 시간을 넘긴 실수는 못 막음. 승격 후보로는 쓰지 않는다 |

백업은 **복원해 본 적이 있어야** 백업이다. 복원 시간이 곧 이 장애의 RTO다.

## 관련 문서

- [MySQL의 역사](./01-history.md)
- [MySQL 개요와 기본 사용법](./02-overview.md)
- [MySQL 트레이드오프 — 무엇을 얻고 무엇을 포기했나, 언제 고르나](./03-tradeoffs.md)
- [MySQL 운영 시 흔한 함정과 해결 방법](./04-pitfalls.md)
- [MySQL 락 장애 유형과 대응](../0004-mysql-lock/05-failure-modes.md)
- [락 장애 유형과 대응](../../cs/0001-lock/05-failure-modes.md)
- [고가용성: Replica와 Cluster는 무엇을 정의하나, 그리고 다른 방법들](../../../inquiry/distributed-systems/0009-high-availability-replication-vs-cluster-and-patterns.md)

## 참고 자료

- [MySQL 8.4 Reference Manual — Replication](https://dev.mysql.com/doc/refman/8.4/en/replication.html)
- [MySQL 8.4 Reference Manual — Semisynchronous Replication](https://dev.mysql.com/doc/refman/8.4/en/replication-semisync.html)
- [MySQL 8.4 Reference Manual — Group Replication Limitations](https://dev.mysql.com/doc/refman/8.4/en/group-replication-limitations.html)
- [MySQL 8.4 Reference Manual — Multi-Primary Mode](https://dev.mysql.com/doc/refman/8.4/en/group-replication-multi-primary-mode.html)
- [MySQL 8.4 Reference Manual — Tolerating Network Partitioning](https://dev.mysql.com/doc/refman/8.4/en/group-replication-network-partitioning.html)
- [MySQL Shell — InnoDB Cluster](https://dev.mysql.com/doc/mysql-shell/8.4/en/mysql-innodb-cluster.html)
- [MySQL Shell — InnoDB ClusterSet](https://dev.mysql.com/doc/mysql-shell/8.4/en/innodb-clusterset.html)
- [Amazon RDS Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Amazon RDS — Multi-AZ DB cluster deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html)
- [AWS Database Blog — Amazon RDS Multi-AZ with two readable standbys: under the hood](https://aws.amazon.com/blogs/database/amazon-rds-multi-az-with-two-readable-standbys-under-the-hood)
- [Amazon Aurora — High availability](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)
