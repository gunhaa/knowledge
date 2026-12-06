---
type: knowledge
created: 2026-12-06
author: agent
model: claude-opus-5-5
---

# 고가용성의 역사

## 쉬운 설명

가게에 계산대가 하나뿐이면, 계산원이 아플 때 가게 문을 닫아야 한다. 그래서 계산원을 한 명 더 두고 "한 명이 쓰러지면 다른 사람이 이어받는다"는 약속을 만들었다. 고가용성의 역사는 이 약속을 **누가 언제 이어받을지** 헷갈리지 않게 정하고, 이어받는 사이에 **장부가 빠지지 않게** 하는 방법을 찾아 온 과정이다.

## 일반 설명

### 1. 등장 배경 (1970년대): 멈추면 안 되는 시스템

- 1970년대 은행·통신·항공 예약 시스템은 컴퓨터가 멈추면 곧바로 돈과 신뢰를 잃었다. 고장 난 부품을 고치는 동안에도 서비스가 계속되어야 했다.
- 1976년 **Tandem NonStop**은 모든 부품을 두 벌로 두고, 한쪽이 고장 나면 다른 쪽이 이어받는 상용 시스템을 내놓았다.
- 같은 해 **Alsberg와 Day**는 **primary-backup** 원칙을 정리했다. 서버 하나를 미리 primary로 정하고 나머지는 backup으로 두어, primary가 죽으면 backup이 이어받는다. 오늘날 Active-Standby 구성의 원형이다.

### 2. 주요 변천

| 시기 | 사건 | 풀려던 문제 |
|---|---|---|
| 1976 | Tandem NonStop, Alsberg·Day의 primary-backup | 부품 하나의 고장이 서비스 전체를 멈춤 |
| 1985 | **FLP 불가능성** 증명 (Fischer·Lynch·Paterson) | 비동기 네트워크에서는 "죽었는지 느린지"를 확실히 구분할 수 없다 → 장애 감지는 늘 추정이다 |
| 1988~89 | Viewstamped Replication, **Paxos** | 여러 노드가 "누가 primary인가"에 안전하게 합의하는 방법 |
| 1990년대 | 공유 스토리지 Active-Passive 클러스터 (Linux-HA 등) | 데이터는 공유 디스크 한 벌, 서버만 이중화 |
| 2000~02 | Brewer의 **CAP** 추측과 Gilbert·Lynch의 증명 | 네트워크가 나뉘면 일관성과 가용성을 동시에 가질 수 없다 |
| 2007 | Amazon **Dynamo** | 리더 없이 여러 노드가 쓰기를 받는 가용성 우선 설계 |
| 2008 | AWS **가용 영역**(AZ) | 데이터센터 하나의 장애에서 격리된 위치를 누구나 쓸 수 있게 됨 |
| 2010년 전후 | 매니지드 DB의 Multi-AZ | 감지·승격·전환을 클라우드 업체가 맡음 |
| 2012 | Abadi의 **PACELC** | 장애가 없을 때도 지연과 일관성을 맞바꾼다는 점을 CAP에 더함 |
| 2013~ | **Jepsen** 테스트 | 많은 분산 DB가 네트워크 분리 때 광고한 보장을 지키지 못함을 드러냄 |
| 2014 | **Raft** | Paxos보다 이해하기 쉬운 합의 알고리즘. 이후 etcd·Kafka KRaft·CockroachDB 등이 채택 |

흐름을 한 줄로 줄이면: **부품 이중화** → **"누가 이어받나"의 합의** → **위치 분산(AZ)과 위탁(매니지드)** → **실제로 동작하는지 검증(Jepsen)**. 일부러 장애를 내어 검증하는 카오스 실험의 흐름은 [Resilience의 역사](../0003-resilience/01-history.md)에 있다.

### 3. 현재 상태 (2026년 12월)

- **합의 기반 내장 장애 조치가 기본이 되었다.** MySQL InnoDB Cluster, MongoDB Replica Set, Kafka KRaft, etcd처럼 감지·선출·복제를 한 프로토콜로 묶은 구성이 많다.
- **클라우드에서는 "매니지드 + AZ 분산"이 출발점이다.** 직접 구성하는 경우는 비용·통제·이식성 때문에 고르는 선택이 되었다.
- **장애 반경을 줄이는 쪽으로 넓어졌다.** 시스템 전체를 이중화하는 것을 넘어, 셀(cell) 단위로 나눠 장애가 번지는 범위를 제한한다.
- **검증이 설계의 일부가 되었다.** 장애 조치 훈련을 정기적으로 하지 않은 HA 구성은 동작한다고 가정할 수 없다 → [흔한 함정 — 장애 조치를 해 본 적이 없음](./04-pitfalls.md#1-장애-조치를-해-본-적이-없음-실수).

## 관련 문서

- [고가용성 개요와 공통 구조](./02-overview.md)
- [고가용성 트레이드오프와 선택 기준](./03-tradeoffs.md)
- [고가용성 운영 시 흔한 함정과 해결 방법](./04-pitfalls.md)
- [고가용성 장애 유형과 대응](./05-failure-modes.md)
- [고가용성: Replica와 Cluster는 무엇을 정의하나, 그리고 다른 방법들](../../../inquiry/distributed-systems/0009-high-availability-replication-vs-cluster-and-patterns.md)

## 참고 자료

- [Alsberg, Day — A Principle for Resilient Sharing of Distributed Resources (ICSE 1976)](https://bibtex.github.io/ICSE-1976-AlsbergD.html)
- [Fischer, Lynch, Paterson — Impossibility of Distributed Consensus with One Faulty Process (1985)](https://dl.acm.org/doi/10.1145/3149.214121)
- [Lamport — The Part-Time Parliament (Paxos)](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf)
- [Gilbert, Lynch — Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services (2002)](https://dl.acm.org/doi/10.1145/564585.564601)
- [DeCandia 등 — Dynamo: Amazon's Highly Available Key-value Store (2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [AWS — Announcing Elastic IP Addresses and Availability Zones for Amazon EC2 (2008)](https://aws.amazon.com/about-aws/whats-new/2008/03/26/announcing-elastic-ip-addresses-and-availability-zones-for-amazon-ec2)
- [Netflix Tech Blog — The Netflix Simian Army (2011)](https://techblog.netflix.com/2011/07/netflix-simian-army.html)
- [Abadi — Consistency Tradeoffs in Modern Distributed Database System Design (2012)](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf)
- [Ongaro, Ousterhout — In Search of an Understandable Consensus Algorithm (Raft, 2014)](https://raft.github.io/raft.pdf)
- [Jepsen](https://jepsen.io/)
