---
type: inquiry
created: 2026-12-06
verified: 2026-12-06
author: agent
model: claude-opus-5-5
---

# MySQL Active-Standby의 세부 선택: 장애 조치 도구, 매니지드 형태, 리전 간 복제

## 한 줄 결론

MySQL Active-Standby를 자체 운영한다면 장애 조치는 **InnoDB Cluster**(내장 합의) 또는 **반동기 + 외부 관리 도구**다. AWS 매니지드라면 **RDS Multi-AZ**(인스턴스·클러스터)와 **Aurora** 중에서 고른다. 리전 장애 대비는 별도의 비동기 복제(ClusterSet, Aurora Global Database)를 더한다.

## 일반 설명

공통 개념(장애 조치 주체, 배치)은 [고가용성 개요](../../knowledge/distributed-systems/0002-high-availability/02-overview.md#5-장애-조치-주체-누가-승격을-결정하나)에 있다. 여기서는 MySQL의 구체적인 선택지만 다룬다.

### 1. 자체 운영: 장애 조치 방식

| 방식 | 구성 | 특징 |
|---|---|---|
| 수동 | InnoDB ReplicaSet (MySQL Shell로 관리하는 비동기 복제) | 승격 명령을 사람이 실행. RTO가 사람의 대응 시간 |
| 외부 관리 도구 | 비동기·반동기 복제 + Orchestrator, MHA 등 | 2대로도 자동 장애 조치. 도구 자체를 이중화해야 하고, 오판하면 스플릿 브레인 → 옛 primary 차단(`super_read_only`, 네트워크 차단) 필요 |
| 내장 합의 | InnoDB Cluster (Group Replication 단일 primary + MySQL Router) | 3대 이상. 스플릿 브레인이 구조적으로 없고 장애 조치는 수 초~수십 초. 과반을 잃으면 쓰기 중단 |

**Orchestrator 현황**: upstream 저장소(openark/orchestrator)는 2025년 2월에 보관(archive) 처리됐다. Percona는 자사 Kubernetes Operator용 포크를 유지하지만 외부 기능 요청은 받지 않는다. 2026년 4월에는 ProxySQL이 프로젝트를 이어받는다고 발표했다. 새로 구성한다면 InnoDB Cluster나 매니지드를 먼저 검토한다.

### 2. AWS 매니지드 형태

| 형태 | 복제 | 특징 | 장애 조치 |
|---|---|---|---|
| RDS Multi-AZ DB 인스턴스 | 다른 AZ에 동기 복제 | standby 비용을 내지만 **standby는 읽기 불가** | DNS 전환, 보통 1~2분 |
| RDS Multi-AZ DB 클러스터 | 반동기, reader 2대 | 3대 비용, reader는 읽기 가능 | reader가 밀린 변경을 다 적용한 뒤 승격. 보통 35초 안팎이지만 **복제 지연이 크면 길어진다** |
| Aurora MySQL | 3개 AZ에 6벌 쓰는 공유 스토리지 | 레플리카는 읽기 가능. 스토리지를 공유해 복제 지연에 덜 묶인다. I/O·레플리카 비용과 AWS 종속 | 우선순위 높은 레플리카를 승격, 수십 초 |

매니지드여도 장애 조치 중 연결은 끊긴다. 클라이언트 재연결·재시도는 여전히 필요하다.

### 3. 리전 간 복제

| 구성 | 특징 |
|---|---|
| InnoDB ClusterSet | InnoDB Cluster 여러 개를 리전 간 비동기 복제로 묶음. 보조 리전 승격은 보통 사람이 결정 |
| Aurora Global Database | 리전 간 스토리지 수준 비동기 복제 |

리전 사이는 비동기라서 리전 장애 때 복제 지연만큼 유실될 수 있다.

## 관련 문서

- [고가용성 트레이드오프와 선택 기준](../../knowledge/distributed-systems/0002-high-availability/03-tradeoffs.md)
- [MySQL 트레이드오프 — 고가용성 구성](../../knowledge/database/0001-mysql/03-tradeoffs.md#33-고가용성-구성)
- [MySQL 장애 대응 — 고가용성 구조와 장애 조치](../../knowledge/database/0001-mysql/05-failure-modes.md#2-고가용성-구조와-장애-조치)
- [MySQL Active-Active(멀티 primary)의 제약](./0018-mysql-active-active-multi-primary-limits.md)

## 참고 자료

- [MySQL Shell — InnoDB Cluster](https://dev.mysql.com/doc/mysql-shell/8.4/en/mysql-innodb-cluster.html)
- [MySQL Shell — InnoDB ClusterSet](https://dev.mysql.com/doc/mysql-shell/8.4/en/innodb-clusterset.html)
- [openark/orchestrator (archived)](https://github.com/openark/orchestrator)
- [Percona — Orchestrator's Next Chapter](https://www.percona.com/blog/orchestrators-next-chapter-what-it-means-for-percona-customers/)
- [ProxySQL — Announcing ProxySQL takes over Orchestrator (2026-04)](https://proxysql.com/blog/announcing-proxysql-takes-over-orchestrator)
- [Amazon RDS Multi-AZ deployments — AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Multi-AZ DB cluster deployments — AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html)
- [Amazon RDS Multi-AZ with two readable standbys: under the hood — AWS Database Blog](https://aws.amazon.com/blogs/database/amazon-rds-multi-az-with-two-readable-standbys-under-the-hood)
- [Amazon Aurora — High availability](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)
- [AWS — How to choose the best disaster recovery option for your Aurora MySQL cluster](https://aws.amazon.com/blogs/database/how-to-choose-the-best-disaster-recovery-option-for-your-amazon-aurora-mysql-cluster)
