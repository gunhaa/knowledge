---
type: knowledge
created: 2026-11-18
author: agent
model: claude-opus-5-5
---

# MySQL 개요와 기본 사용법

## 쉬운 설명

MySQL은 **칸이 딱 정해진 큰 장부(표)** 를 관리하는 사서다. 장부에 적는 규칙(스키마)이 엄격해서 엉뚱한 값은 거절하고, 여러 사람이 동시에 고쳐도 장부가 꼬이지 않게 순서를 정리해 준다. 책갈피(인덱스)를 잘 꽂아 두면 수백만 줄 중에서도 금방 찾는다.

## 일반 설명

### 1. MySQL이란

- 1995년 공개된 **오픈소스 관계형 DB(RDBMS)**. 현재 Oracle 소유. Community Edition은 **GPLv2**, 상용 Enterprise Edition 별도. 역사는 [history.md](./01-history.md) 참고.
- AWS RDS/Aurora MySQL, Google Cloud SQL, Azure Database for MySQL 등 매니지드 서비스로 가장 널리 쓰이는 OLTP DB 중 하나.
- **지금 쓸 버전**: 신규는 **8.4 LTS 또는 9.7 LTS**. 8.0은 2026년 4월 EOL이므로 업그레이드 대상. LTS·Innovation 트랙 선택은 [트레이드오프 — 릴리스 트랙](./03-tradeoffs.md#34-릴리스-트랙--lts가-기본).
  - 8.4부터 `mysql_native_password`가 기본 비활성 → 구형 드라이버 접속 실패 주의.
  - 복제 용어가 master/slave → **source/replica**로 바뀜(`SHOW REPLICA STATUS`).
- **문자셋은 `utf8mb4`**(8.0부터 기본). 옛 `utf8`(= `utf8mb3`)은 3바이트까지라 이모지·일부 한자를 저장하지 못한다.

### 2. MySQL이 해결하는 문제

| 문제 | MySQL의 해법 |
|---|---|
| 짧은 읽기·쓰기가 대량으로 몰리는 웹 OLTP | PK 클러스터드 인덱스로 PK 조회가 한 번에 끝나고, 연결당 스레드로 연결이 가볍다 |
| 여러 사용자가 동시에 수정 | InnoDB의 **트랜잭션(ACID)**, MVCC, 행 단위 락 |
| 서버가 죽어도 커밋한 데이터 보존 | redo log(WAL)·doublewrite buffer로 크래시 복구 |
| 읽기 분산, 장애 대비, 다른 시스템으로 변경 전달 | **binlog** 하나로 복제·시점 복구·CDC → [장애 대응과 고가용성](./05-failure-modes.md) |

### 3. 아키텍처: 서버 계층과 InnoDB

MySQL은 **SQL을 해석·실행하는 서버 계층**과 **데이터를 저장하는 스토리지 엔진**이 나뉜 구조다. 엔진은 플러그인이라 바꿔 끼울 수 있지만, 사실상 표준은 **InnoDB**(5.5부터 기본)다.

```mermaid
flowchart TB
    c["클라이언트"] --> conn
    subgraph server["서버 계층 — 무엇을 어떻게 실행할까"]
        conn["연결·인증·권한<br/>(연결당 스레드)"] --> parser["파서"] --> opt["옵티마이저<br/>(실행 계획)"] --> exec["실행기"]
        mdl["메타데이터 락<br/>(DDL ↔ DML)"]
        binlog[("binlog<br/>복제 · 시점 복구 · CDC")]
    end
    exec -- "핸들러 API<br/>(행 단위로 요청)" --> bp
    subgraph innodb["InnoDB — 데이터를 어떻게 안전하게 저장할까"]
        bp["버퍼 풀<br/>(16KB 페이지 캐시)"] --> idx["클러스터드·보조 인덱스<br/>(B+Tree)"]
        trx["트랜잭션 · MVCC<br/>행·gap 락"]
        redo[("redo log · undo log<br/>doublewrite")]
    end
    exec -. "커밋" .-> binlog
    trx -. "커밋" .-> redo
    binlog -. "2PC로 순서 맞춤" .- redo
    idx --> disk[("디스크<br/>테이블스페이스 파일")]
```

| | 서버 계층 (고수준) | InnoDB (저수준) |
|---|---|---|
| 맡는 질문 | 무엇을, 어떤 순서로 실행할까 | 데이터를 어떻게 빠르고 안전하게 저장할까 |
| 연결 | 연결·인증·권한, **연결당 스레드** | — |
| SQL 처리 | 파싱, **옵티마이저**(실행 계획), 실행. 조인·정렬·그룹은 여기서 | 옵티마이저가 쓰는 **통계**(행 수, 인덱스 분포)를 샘플링해 넘김 |
| 저장 구조 | — | **클러스터드 인덱스**: 테이블 = PK 순서의 B+Tree, 보조 인덱스는 PK 값을 가리킴 → PK는 짧고 순차적인 값(AUTO_INCREMENT, UUIDv7)이 유리. 8.0부터 테이블 정의(데이터 딕셔너리)도 InnoDB 테이블에 둔다 |
| 메모리 | — | **버퍼 풀**: 16KB 페이지 캐시. 전용 서버면 메모리의 50~75% |
| 동시성 | **메타데이터 락**: 테이블 구조를 바꾸는 DDL과 그 테이블을 쓰는 쿼리 사이 | 트랜잭션, **MVCC**(undo로 옛 버전 제공), **행·gap 락** → [MVCC 동작 원리](../../../inquiry/database/0017-mysql-innodb-mvcc-mechanism.md) |
| 로그 | **binlog**: 커밋된 변경의 논리 로그 → 복제, 시점 복구, CDC(Debezium) | **redo log**: 변경을 먼저 순차 기록(WAL) → 크래시 후 재적용. **undo log**: 롤백과 옛 버전. **doublewrite**: 쓰다 끊긴 페이지 방지 |
| 장애 | 복제·장애 조치는 binlog 위에서 → 엔진과 무관하게 동작 | 크래시 복구는 redo·undo로 InnoDB가 |

**두 계층이 만나는 곳**

- **핸들러 API**: 실행기가 엔진에 "다음 행"을 하나씩 요청한다. 대신 인덱스 컬럼만으로 판단할 수 있는 WHERE 조건은 엔진에 내려보내 행 전체를 읽기 전에 걸러 낸다(Index Condition Pushdown, EXPLAIN의 `Using index condition`). InnoDB에서는 보조 인덱스에만 해당한다.
- **커밋**: 로그가 binlog(서버)와 redo log(InnoDB) 둘이라, 한쪽에만 남는 일이 없도록 서버가 조정자가 되어 **2PC**로 맞춘다(InnoDB에 prepare → binlog 기록 → InnoDB commit). 크래시 뒤에는 binlog에 기록된 트랜잭션만 커밋을 마무리한다. 이 구조의 대가는 [트레이드오프 1절](./03-tradeoffs.md#1-핵심-설계-선택-얻은-것과-포기한-것).
- **락이 두 종류**: `ALTER TABLE`이 뒤따르는 쿼리를 막는 건 서버의 메타데이터 락([흔한 함정 5절](./04-pitfalls.md#5-스키마-변경-ddl)), 행끼리 기다리는 건 InnoDB의 행 락이다([MySQL 락 세트](../0004-mysql-lock/02-overview.md)).

### 4. 트랜잭션과 격리 수준

| 격리 수준 | Dirty Read | Non-repeatable Read | Phantom | MySQL 동작 |
|---|---|---|---|---|
| READ UNCOMMITTED | 발생 | 발생 | 발생 | 거의 안 씀 |
| READ COMMITTED | ✗ | 발생 | 발생 | 문장마다 새 스냅샷, gap lock 거의 없음 |
| **REPEATABLE READ (기본)** | ✗ | ✗ | 일반 SELECT ✗ / 잠금 읽기는 **next-key lock**으로 방지 | 트랜잭션 첫 읽기 시점 스냅샷 |
| SERIALIZABLE | ✗ | ✗ | ✗ | 일반 SELECT도 공유 락 |

- 일반 `SELECT`는 락 없는 **MVCC 스냅샷 읽기**, `SELECT ... FOR UPDATE`·`UPDATE`·`DELETE`는 **현재 값 읽기 + 락**. 같은 트랜잭션 안에서도 두 읽기의 결과가 다를 수 있다.
- 스냅샷이 어떻게 만들어지고 어떤 버전이 보이는지(숨은 컬럼, undo 버전 체인, Read View, purge): [InnoDB MVCC는 어떻게 동작하나](../../../inquiry/database/0017-mysql-innodb-mvcc-mechanism.md)
- 락 세부 동작: [gap/next-key lock 정리](../../../inquiry/database/0003-mysql-gap-lock-next-key-lock-mechanism-and-terms.md), [RR에서 next-key lock이 걸리는 경우](../../../inquiry/database/0016-mysql-rr-next-key-lock-cases.md), [PostgreSQL과 락 처리 차이](../../../inquiry/database/0005-mysql-postgresql-lock-handling-differences.md)

### 5. 인덱스와 실행 계획

- 복합 인덱스는 **왼쪽부터** 사용된다(leftmost prefix). `(user_id, created_at)`은 `user_id` 조건 없이 `created_at`만으로는 거의 못 쓴다.
- 순서: **등호 조건 컬럼 → 범위/정렬 컬럼**.
- 조회 컬럼이 모두 인덱스에 있으면 테이블 접근 없이 끝난다(**커버링 인덱스**, EXPLAIN의 `Using index`).
- 인덱스 컬럼에 함수·형변환을 걸면 못 탄다: `WHERE DATE(created_at) = ...` ✗ → `created_at >= ... AND created_at < ...` ✓. (8.0.13+ 함수형 인덱스로 우회 가능)
- 인덱스는 쓰기 비용과 메모리를 늘린다. 안 쓰는 인덱스는 `sys.schema_unused_indexes`로 찾아 정리.

```sql
-- 복합 인덱스 (user_id, created_at)가 조건과 정렬을 모두 받는지 실제 실행으로 확인
EXPLAIN ANALYZE
SELECT id, amount FROM orders
WHERE user_id = 42 AND created_at >= '2026-11-01'
ORDER BY created_at DESC
LIMIT 20;
```

**EXPLAIN 읽는 법 (핵심 컬럼)**

| 컬럼 | 볼 것 |
|---|---|
| `type` | 좋은 순: `const` > `eq_ref` > `ref` > `range` > `index` > **`ALL`(풀스캔)** |
| `key` | 실제 선택된 인덱스 (NULL이면 인덱스 미사용) |
| `rows` | 예상 검사 행 수 |
| `Extra` | `Using index`(커버링) 좋음 / `Using filesort`, `Using temporary` 주의 |

### 6. 언제 다른 걸 고려하나

대용량 집계, PostGIS·벡터 같은 확장, 단일 primary를 넘는 쓰기 확장이 핵심이면 MySQL이 맞지 않을 수 있다. 상황별 대안과 선택 기준은 [트레이드오프 — 대안 비교](./03-tradeoffs.md#2-대안-비교), [쓰지 말아야 할 때](./03-tradeoffs.md#4-쓰지-말아야-할-때)에서 다룬다.

## 관련 문서

- [MySQL의 역사](./01-history.md)
- [MySQL 트레이드오프 — 무엇을 얻고 무엇을 포기했나, 언제 고르나](./03-tradeoffs.md)
- [MySQL 운영 시 흔한 함정과 해결 방법](./04-pitfalls.md)
- [MySQL 장애 대응과 고가용성](./05-failure-modes.md)
- [InnoDB MVCC는 어떻게 동작하나](../../../inquiry/database/0017-mysql-innodb-mvcc-mechanism.md)
- [PostgreSQL RR의 MVCC vs MySQL](../../../inquiry/database/0007-postgresql-repeatable-read-mvcc-vs-mysql.md)

## 참고 자료

- [MySQL 8.4 Reference Manual — The InnoDB Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/innodb-storage-engine.html)
- [MySQL 8.4 Reference Manual — Index Condition Pushdown Optimization](https://dev.mysql.com/doc/refman/8.4/en/index-condition-pushdown-optimization.html)
- [MySQL 8.4 Reference Manual — Restrictions on XA Transactions (internal XA: 서버가 조정자, 엔진이 참여자)](https://dev.mysql.com/doc/refman/8.4/en/xa-restrictions.html)
- [MySQL 8.4 Reference Manual — MySQL Data Dictionary](https://dev.mysql.com/doc/refman/8.4/en/data-dictionary.html)
- [MySQL 8.4 Reference Manual — Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [MySQL 8.4 Reference Manual — Optimization and Indexes](https://dev.mysql.com/doc/refman/8.4/en/optimization-indexes.html)
- [MySQL 8.4 Reference Manual — EXPLAIN Output Format](https://dev.mysql.com/doc/refman/8.4/en/explain-output.html)
- [MySQL 9.7 is out and the community wins — Oracle MySQL Blog](https://blogs.oracle.com/mysql/mysql-9-7-is-out-and-the-community-wins)
- [MySQL — endoflife.date](https://endoflife.date/mysql)
