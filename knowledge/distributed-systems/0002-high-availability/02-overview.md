---
type: knowledge
created: 2026-12-06
author: agent
model: claude-opus-5-5
---

# 고가용성 개요와 공통 구조

## 쉬운 설명

고가용성은 **예비 선수가 있는 팀**이다. 같은 작전을 아는 선수를 벤치에 두고(복제), 누가 쓰러졌는지 지켜보다가(감지), 감독이 교체를 결정하고(장애 조치), 관중과 동료에게 "이제 이 선수에게 공을 줘라"라고 알린다(라우팅). 네 단계 중 하나라도 빠지면 예비 선수가 있어도 경기는 멈춘다.

## 일반 설명

### 1. 고가용성이 푸는 문제

고가용성(HA)은 구성 요소 하나가 죽어도 **서비스가 계속되게** 하는 설계다. 핵심은 **단일 장애점**(SPOF)을 없애는 것이다. 느려짐·과부하·부분 장애까지 포함한 상위 개념은 [Resilience](../0003-resilience/02-overview.md)이고, HA는 그중 이중화를 맡는다.

가용성은 보통 "몇 개의 9"로 말한다.

| 가용성 | 1년에 허용되는 중단 | 한 달에 허용되는 중단 |
|---|---|---|
| 99% | 약 3.65일 | 약 7.3시간 |
| 99.9% | 약 8.8시간 | 약 43분 |
| 99.99% | 약 53분 | 약 4.3분 |
| 99.999% | 약 5.3분 | 약 26초 |

99.99% 이상은 사람이 알아채고 대응하는 속도로는 맞출 수 없다. 장애 조치가 **자동**이어야 한다.

### 2. 네 가지 요소

HA 구성은 제품이 달라도 네 요소의 조합이다.

```mermaid
flowchart LR
    r["① 중복<br/>데이터·프로세스를 여러 벌"] --> d["② 감지<br/>누가 죽었나"]
    d --> f["③ 장애 조치<br/>누가 대신하나"]
    f --> t["④ 라우팅<br/>클라이언트를 새 주인에게"]
```

| 요소 | 방법 예 |
|---|---|
| ① 중복 | 복제, 공유 스토리지, 상태 없는 다중 인스턴스 |
| ② 감지 | 헬스 체크, 하트비트, 시간 제한 |
| ③ 장애 조치 | 수동 승격, 외부 감시자, 내장 합의 |
| ④ 라우팅 | VIP, DNS, 프록시, 클러스터를 아는 클라이언트 |

"복제를 해 뒀다"는 ①만 갖춘 상태다. 자동 장애 조치까지 되려면 ②~④가 함께 있어야 한다. 제품마다 이 네 요소를 어디까지 묶어 제공하는지가 다르다 → [Replica와 Cluster inquiry](../../../inquiry/distributed-systems/0009-high-availability-replication-vs-cluster-and-patterns.md).

### 3. 구조: Active-Standby vs Active-Active

가장 먼저 정하는 축은 **쓰기를 몇 곳에서 받나**다.

```mermaid
flowchart LR
    subgraph AS["Active-Standby"]
        a1["애플리케이션"] --> p["primary<br/>(쓰기)"]
        p -- 복제 --> s["standby<br/>(대기)"]
    end
    subgraph AA["Active-Active"]
        a2["애플리케이션"] --> n1["노드 1<br/>(쓰기)"] & n2["노드 2<br/>(쓰기)"]
        n1 <-- 충돌 검사·복제 --> n2
    end
```

| 구조 | 동작 | 장애 때 |
|---|---|---|
| **Active-Standby** (단일 리더) | 쓰기는 primary 한 곳. standby는 복제를 받으며 대기(읽기는 받을 수 있음) | standby를 **승격**하고 라우팅을 바꾼다. 그동안 쓰기가 멈춘다 |
| **Active-Active** (다중 리더) | 여러 노드가 동시에 쓰기를 받고, 서로의 쓰기를 맞춘다 | 승격 단계가 없다. 다른 노드로 보내면 된다 |

Active-Active의 대가는 **충돌**이다. 두 노드가 같은 데이터를 동시에 고치면 한쪽을 버리거나 합쳐야 한다. 언제 고르는지는 [트레이드오프](./03-tradeoffs.md#51-구조-기본은-active-standby).

리더를 아예 두지 않고 N개 중 W개에 쓰고 R개에서 읽는 **리더 없는**(leaderless) 방식도 있다(Dynamo, Cassandra). 이 세트에서는 Active-Active의 한 갈래로 본다.

### 4. 복제 동기화: 언제 "성공"이라고 답하나

복제 방식은 **쓰기 성공을 언제 클라이언트에 알리나**로 나뉜다. 이것이 장애 때 잃을 수 있는 데이터의 양(RPO)을 정한다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant P as primary
    participant R as replica
    C->>P: 쓰기
    Note over P: 로컬 기록
    P-->>C: ① 비동기: 여기서 응답
    P->>R: 복제 전송
    R-->>P: 받음
    P-->>C: ② 반동기: 여기서 응답
    Note over R: 적용
    R-->>P: 적용함
    P-->>C: ③ 동기: 여기서 응답
```

| 방식 | 응답 시점 | 장애 조치 때 유실 | 지연 비용 |
|---|---|---|---|
| **비동기** | primary가 로컬에 기록한 직후 | 아직 복제되지 않은 만큼 잃는다 | 없음 |
| **반동기** | replica 하나 이상이 **받았다고** 알린 뒤 | 거의 없음. 단, 시간 안에 응답이 없으면 비동기로 강등하는 구현이 많다 | 왕복 1회 |
| **동기** | 지정한 replica가 모두 **적용한** 뒤 | 없음 | 가장 느린 replica에 묶임 |
| **과반 합의** (Raft·Paxos) | 리더를 포함한 **과반**이 기록한 뒤 | 과반이 살아 있으면 없음 | 왕복 1회. 소수의 느린 노드에는 덜 민감 |

### 5. 장애 조치 주체: 누가 승격을 결정하나

| 주체 | 동작 | 예 |
|---|---|---|
| **사람** | 운영자가 확인하고 승격 명령 | 수동 승격 절차 |
| **외부 감시자** | 별도 프로세스가 primary를 지켜보다 승격 | Redis Sentinel, PostgreSQL Patroni, MySQL용 관리 도구 |
| **내장 합의** | 노드끼리 투표해서 새 리더를 뽑음 | etcd, Kafka KRaft, MySQL InnoDB Cluster, MongoDB Replica Set |
| **매니지드** | 클라우드 업체가 감지·승격·전환 | RDS, Aurora, ElastiCache, Cloud SQL |

외부 감시자는 기존 복제 위에 HA를 덧붙이는 방식이라 감시자 자체도 3대 이상으로 이중화해야 한다. 내장 합의는 감지·선출·복제가 한 프로토콜이라 스플릿 브레인이 구조적으로 없다. 두 방식의 차이는 [트레이드오프 — 분리 때 무엇을 지키나](./03-tradeoffs.md#4-네트워크-분리-때-무엇을-지키나).

### 6. 쿼럼과 펜싱: 리더가 둘이 되지 않게

장애 조치의 가장 큰 위험은 옛 primary가 살아 있는데 새 primary가 뽑혀 **둘이 동시에 쓰기를 받는 것**(스플릿 브레인)이다. 두 장치로 막는다.

| 장치 | 원리 |
|---|---|
| **쿼럼** (quorum) | 전체의 **과반**을 확보한 쪽만 리더가 될 수 있다. 네트워크가 둘로 나뉘어도 과반은 한쪽에만 있다. 그래서 노드 수는 3·5 같은 **홀수**로 둔다 |
| **펜싱** (fencing) | 옛 리더를 확실히 차단한다. 전원 차단(STONITH), 스토리지 접근 차단, 또는 리더가 바뀔 때마다 증가하는 번호(term·epoch)로 옛 리더의 쓰기를 거부 |

번호로 옛 쓰기를 거부하는 원리는 락의 fencing token과 같다 → [락 개요 — Fencing token](../../cs/0001-lock/02-overview.md#8-fencing-token).

### 7. 배치: 어떤 범위의 장애까지 견디나

복제본을 어디에 두느냐가 견딜 수 있는 장애의 크기를 정한다.

| 범위 | 견디는 장애 | 대표 배치 |
|---|---|---|
| 노드 | 서버·프로세스 하나 | 같은 데이터센터에 여러 대 |
| **가용 영역(AZ)** | 데이터센터 하나 (전원, 냉각, 네트워크) | 복제본과 쿼럼 멤버를 **AZ에 나눠** 둠 |
| 리전 | 지역 전체 | 다른 리전에 비동기 복제. 재해 복구(DR) |

### 8. 제품별 대응

| 공통 구조 | MySQL | Redis | Kafka | Kubernetes |
|---|---|---|---|---|
| Active-Standby + 외부 감시자 | 반동기 복제 + 관리 도구 | Replica + Sentinel | — | — |
| Active-Standby + 내장 합의 | InnoDB Cluster (단일 primary) | — (Cluster의 투표는 합의가 아님) | KRaft 컨트롤러, 파티션 리더 | etcd |
| Active-Active | Group Replication 멀티 primary, Galera | Redis Enterprise Active-Active | — | — |
| 매니지드 | RDS, Aurora | ElastiCache, MemoryDB | MSK, Confluent Cloud | EKS, GKE의 컨트롤 플레인 |

제품별 장애 조치 동작은 각 세트에 있다 → [MySQL](../../database/0001-mysql/05-failure-modes.md#2-고가용성-구조와-장애-조치), [Redis](../../database/0002-redis/05-failure-modes.md#3-복제--sentinel--cluster-세-구성의-관계), [Kafka](../0001-kafka/05-failure-modes.md#2-브로커-장애와-리더-선출), [Kubernetes](../../infra/0001-kubernetes/05-failure-modes.md#2-etcd-쿼럼-상실과-용량-초과).

## 관련 문서

- [고가용성의 역사](./01-history.md)
- [고가용성 트레이드오프와 선택 기준](./03-tradeoffs.md)
- [고가용성 운영 시 흔한 함정과 해결 방법](./04-pitfalls.md)
- [고가용성 장애 유형과 대응](./05-failure-modes.md)
- [Redis 복제는 Raft가 아니다: 쓰기 응답 시점으로 본 Redis·DB·etcd](../../../inquiry/distributed-systems/0010-redis-replication-vs-raft-and-write-durability.md)

## 참고 자료

- [Kleppmann — Designing Data-Intensive Applications, 5장 Replication](https://dataintensive.net/)
- [Availability patterns — System Design Primer](https://github.com/donnemartin/system-design-primer#availability-patterns)
- [AWS — Regions and Availability Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)
- [Ongaro, Ousterhout — In Search of an Understandable Consensus Algorithm (Raft)](https://raft.github.io/raft.pdf)
- [ClusterLabs — Fencing (STONITH)](https://clusterlabs.org/pacemaker/doc/2.1/Pacemaker_Explained/html/fencing.html)
