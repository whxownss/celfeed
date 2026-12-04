# CelFeed

<br>

## 1. 소개

> **CelFeed**(Celeb + Feed)는 셀럽 전용 SNS를 가정해 개발한 백엔드 API 프로젝트입니다.
>
> 셀럽이 `게시글을 작성`하면 팬들에게 알림이 전송되고, 팬이 `팔로우`하거나 `게시글에 좋아요`를 누르면 셀럽에게 알림이 전송됩니다.
>
> 이처럼 알림 이벤트를 중심으로 알림 기능 구현에 중점을 두었습니다.

<br>

**✅ 사용 기술**

| 분류 | 기술 |
| --- | --- |
| Backend | `Java 21` / `Spring Boot 4.0.1` / `Spring Data JPA` / `Querydsl` / `Spring Batch` / `Gradle 9.2.1` |
| Database | `MySQL 8.4` (기본 DB, 알림 DB 샤드 2개, 아카이브 DB) |
| Messaging / Cache | `Apache Kafka 4.4` / `Redis 7.4` |
| Infra | `Docker Compose` / `Nginx` |
| Monitoring / Test | `Prometheus` / `Grafana` / `mysqld_exporter` / `nGrinder` |

<img width="600" height="325" alt="skills" src="docs/img/skills.png" />

<br><br>

**✅ 실행 방법**

```bash
# 애플리케이션 서버 + MySQL + Kafka + Redis + Nginx
docker compose up --build
```
```bash
# 위 구성 + 모니터링(Prometheus, Grafana) + 부하 테스트(nGrinder)
docker compose -f docker-compose.yaml -f docker-compose-monitoring.yaml up --build
```

| 서비스 | 주소                      | 비고                                            |
| --- |-------------------------|-----------------------------------------------|
| API (Nginx) | `http://localhost:80`   | 경로에 따라 기본 서버(`:8080`) / 알림 조회 서버(`:8081`)로 라우팅 |
| Kafka UI | `http://localhost:8085` |                                               |
| Redis Insight | `http://localhost:5540` |                                               |
| Prometheus | `http://localhost:9090` | 모니터링 구성 실행 시                                  |
| Grafana | `http://localhost:3000` | 모니터링 구성 실행 시                                  |
| nGrinder | `http://localhost:9000` | 모니터링 구성 실행 시                                  |

<br>

## 2. 아키텍처

**✅ 멀티 모듈**

| 모듈명 | 설명 | 상세 설명                                             |
| --- | --- |---------------------------------------------------|
| `server-social`| 기본 API 서버 (Producer) | 기본(회원, 게시글, 팔로우 등) SNS 기능 / 이벤트 발행 / `port:8080`  |
| `server-notification` | 알림 조회 API 서버 | 알림 조회 전용 / 생성 서버와 분리해서 부하 및 장애 차단 / `port:8081`   |
| `server-consumer`| 알림 생성 서버 (Consumer) | `server-social`에서 발행한 이벤트(게시글 작성, 팔로우 등)를 받아 알림 생성 |
| `server-batch`| 배치 서버 | 사용자에게 노출되지 않는 알림 데이터를 아카이브 DB에 이관                 |
| `common-web` | 웹 계층 공통 처리 | 인터셉터 기반 로그인 체크, 전역 예외 처리, 공통 응답 포맷 등              |
| `common-event` | 이벤트 메시지 공통 정의 | 서버끼리 `Kafka`로 주고받는 이벤트 메시지와 토픽 정의                 |
| `domain-social` | 기본 도메인 | 기본(회원, 게시글, 좋아요 등) DB의 엔티티와 리포지토리 정의              |
| `domain-notification` | 알림 도메인 | 알림 DB의 엔티티와 리포지토리 정의                              |
| `infra-sharding`| DB 샤딩 설정 | 샤딩 처리된 알림 DB를 위한 샤딩 관련 코드                         |

<br>

**✅ 전체 구조**

<img width="800" height="434" alt="architecture" src="docs/img/architecture.png" />

- 사용자의 요청은 Nginx에서 경로에 따라 **기본 서버** 또는 **알림 조회 서버**로 라우팅됩니다.
- **알림 생성 서버**는 외부에 노출되지 않고, 기본 서버(Producer)에서 발행한 이벤트가 Kafka로 전달되면 알림 생성 서버(Consumer)가 이벤트를 처리합니다.
- **기본 DB**에는 회원, 게시글 등의 테이블이 존재하며, **알림 DB**에는 샤딩을 적용했습니다.

<br>

**✅ 알림 발생 흐름**

<img width="750" height="250" alt="flow" src="docs/img/flow.png" />

- 비즈니스 데이터와 이벤트를 **같은 트랜잭션으로 아웃박스 테이블에 저장**해 이벤트 유실을 막습니다. ([트랜잭셔널 아웃박스 패턴](docs/flow/flow.md#4-트랜잭셔널-아웃박스-패턴))
- 아웃박스는 **즉시 발행**과 **폴링(Fallback)** 두 경로로 Kafka에 발행합니다. ([Outbox Relay](docs/flow/flow.md#5-outbox-relay))
- Consumer는 **Redis 완료 마크와 분산 락**으로 중복 메시지를 걸러냅니다. ([Consumer 멱등 처리](docs/flow/flow.md#7-consumer-멱등-처리))
- 재시도해도 실패하는 메시지는 **DLQ(`*.DLT` 토픽)** 로 격리합니다. ([DLQ](docs/flow/flow.md#10-dlq-dead-letter-queue))
- 알림 전송(푸시)은 **DB 트랜잭션 밖에서 best-effort 방식**으로 수행합니다. ([알림 전송은 트랜잭션 밖에서](docs/flow/flow.md#9-알림-전송은-트랜잭션-밖에서))
- [알림 발생 흐름 전체 설명](docs/flow/flow.md)

<br>

## 3. ERD

<img width="648" height="356" alt="erd" src="docs/img/erd.png" />

- [ERD 설계 및 근거](docs/erd/erd.md)

<br>

## 4. 알림 서버의 발전

> 아래 문서는 단계별 개선 **과정의 기록**입니다. 현재 최종 구조는 [알림 발생 흐름](docs/flow/flow.md)을 기준으로 합니다.

| # | 개선 | 성과                                                                 |
| :---: | --- |--------------------------------------------------------------------|
| 1 | [JdbcTemplate : 벌크 INSERT 최적화](docs/issues/issue1.md) | 알림 저장 `219,420ms → 8,700ms` (**-96%**)                             |
| 2 | [알림 생성 서버와 조회 서버의 분리 : 장애 전파 차단](docs/issues/issue2.md) | 알림 조회 응답 `약 14s → 약 60ms`                                          |
| 3 | [Thread Pool 기반 알림 생성 비동기 처리 : 응답 시간 단축](docs/issues/issue3.md) | 게시글 작성 응답 `8,700ms → 160ms` (**-98%**)                             |
| 4 | [Message Queue 도입 : 알림 데이터 보호](docs/issues/issue4-0.md) | 게시글 작성 부하 테스트 TPS `94.6 → 255.1` (**+170%**)                       |
| | ↳ [[Querydsl] Cursor-based Pagination](docs/issues/issue4-1.md) |                                                                    |
| 5 | [알림 테이블 파티셔닝 : 데이터 조회 및 삭제 쿼리 속도 향상](docs/issues/issue5-0.md) | 알림 조회 `3,047ms → 16ms` / 알림 삭제 `22,469ms → 46ms` (**-99%**) |
| | ↳ [[JPA] 복합 키와 @GeneratedValue를 함께 사용할 수 없는 제약](docs/issues/issue5-1.md) |                                                                    |
| | ↳ [[Spring Batch] 대량의 알림 데이터 이관](docs/issues/issue5-2.md) |                                                                    |
| 6 | [알림 DB 샤딩 : 트래픽 분산](docs/issues/issue6-0.md) | 기본 DB QPS `363.73 → 145.68` (**-60%**)        |
| | ↳ [[JPA] Snowflake ID 키 생성기 적용](docs/issues/issue6-1.md) |                                                                    |
| | ↳ [[JPA] 샤딩 적용 과정에서 발생한 알림 엔티티의 연관관계 문제](docs/issues/issue6-2.md) |                                                                    |

<br>

## 5. 공통 처리

- [Spring Interceptor를 활용한 공통 로그인 체크](docs/commons/common1.md)
- [HandlerMethodArgumentResolver를 활용하여 로그인 ID 쉽게 가져오기](docs/commons/common2.md)
- [@ExceptionHandler를 활용한 공통 예외 처리 (ft. HandlerExceptionResolver)](docs/commons/common3.md)
- [공통 응답 포맷](docs/commons/common4.md)

<br>

## 6. 한계와 개선 방향

- **알림 유니크 키가 중복 저장을 막지 못함** : 파티션 제약으로 유니크 키에 저장 시각(`created_at`)이 포함되어, Redis 완료 마크가 없는 상태에서 재처리하면 알림이 중복 저장될 수 있습니다. ([상세](docs/flow/flow.md#13-한계와-개선-방향))
- **단일 Kafka 브로커** : `acks=all`이어도 레플리카가 1개라 브로커 디스크 장애 시 유실될 수 있습니다. 운영 환경에서는 `replication.factor=3`, `min.insync.replicas=2`가 필요합니다. ([상세](docs/flow/flow.md#13-한계와-개선-방향))
- **FAILED 아웃박스·DLT 재처리 수단 부재** : 보관만 하고 있어, 모니터링 알림과 재발행 API·배치가 필요합니다. ([상세](docs/flow/flow.md#13-한계와-개선-방향))
- **파티션 추가·삭제 미자동화** : 정의된 파티션 이후의 알림은 모두 `pmax`에 쌓이므로, 이관 후 `DROP`과 다음 달 파티션 생성 작업이 필요합니다. ([상세](docs/erd/erd.md#4-한계와-개선-방향))
- **샤드 증설 시 데이터 재배치** : 알림 DB는 `receiver_id % 샤드 수`로 나누는 모듈러 샤딩이라, 샤드를 2개에서 3개로 늘리면 회원의 약 2/3가 다른 샤드로 배정되어 기존 알림을 옮겨야 합니다. ([상세](docs/erd/erd.md#4-한계와-개선-방향))
