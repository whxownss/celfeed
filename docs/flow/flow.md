# 알림 발생 흐름

![flow](/docs/img/flow.png)

<br>

## 1. 개요

---
> 게시글 작성, 게시글 좋아요, 팔로우가 발생하면 알림이 생성됩니다.
>
> 알림은 기본 서버(`server-social`)에서 바로 만들지 않고, 이벤트를 Kafka로 전달한 뒤 **알림 생성 서버(`server-consumer`)** 에서 처리합니다.
>
> 이 문서는 이벤트가 발생한 순간부터 알림이 저장·전송되기까지의 흐름을 정리하고, 그 과정에서 **메시지가 유실되거나 중복 처리되지 않도록** 적용한 설계를 설명합니다.

<br>

**✅ 알림 이벤트 종류**

| 이벤트 | 발생 지점 | 알림 수신자 | 토픽 |
| :--- | :--- | :--- | :--- |
| 게시글 작성 | `PostService.write()` | 작성자의 팔로워 전체 (Fan-out) | `write-post` → `write-post-fanout` |
| 게시글 좋아요 | `PostService.likePost()` | 게시글 작성자 (본인 글 제외) | `like-post` |
| 팔로우 | `FollowService.followMember()` | 팔로우 대상 회원 | `follow-member` |

<br>

**✅ 핵심 설계 요약**

<aside>

- 비즈니스 데이터와 이벤트를 **같은 트랜잭션으로 아웃박스 테이블에 저장**해 이벤트 유실을 막습니다.
- 아웃박스는 **즉시 발행**과 **폴링(Fallback)** 두 경로로 Kafka에 발행합니다.
- Consumer는 **Redis 완료 마크와 분산 락**으로 중복 메시지를 걸러냅니다.
- 재시도해도 실패하는 메시지는 **DLQ(`*.DLT` 토픽)** 로 격리합니다.
- 알림 전송(푸시)은 **DB 트랜잭션 밖에서 best-effort 방식**으로 수행합니다.
</aside>

<br>

## 2. Kafka 선택 이유

---
> 메시지 큐를 도입한 배경과 도입 전후 성능 비교는 [Message Queue 도입 : 알림 데이터 보호](/docs/issues/issue4-0.md)에 정리했습니다.
>
> 여기서는 현재 알림 흐름이 **Kafka의 어떤 특성에 기대고 있는지** 정리합니다.

<br>

| Kafka 특성 | 현재 설계에서 쓰이는 곳 |
| :--- | :--- |
| 디스크 기반 메시지 영속성 | Consumer가 다운돼도 메시지는 브로커에 남아 있고, 재기동 후 마지막으로 커밋한 offset부터 다시 처리합니다. |
| 보존 기간(retention) | 소비된 메시지도 일정 기간(일반 토픽 3일, DLT 7일) 보관되므로, offset을 되돌려 재처리할 수 있습니다. |
| 파티션 + Consumer Group | 파티션 수만큼 Consumer를 병렬로 띄워 Fan-out 알림 생성을 분산 처리합니다. |
| 키 기반 파티셔닝 | 같은 키는 같은 파티션으로 들어가 순서가 보장되고, 같은 이벤트의 중복 메시지는 한 Consumer에서 순차 처리됩니다. |
| 멱등성 Producer / 트랜잭션 | Producer 재시도로 인한 중복 저장을 막고, `write-post` → `write-post-fanout` 구간을 원자적으로 처리합니다. |

- RabbitMQ의 일반 큐는 ack된 메시지를 삭제하므로 다시 읽기 어렵고, Redis Pub/Sub은 구독자가 없는 순간의 메시지가 유실됩니다.
- 대량의 Fan-out 알림을 **유실 없이, 높은 처리량으로, 필요하면 다시 읽을 수 있도록** 처리해야 했기 때문에 Kafka를 선택했습니다.

<br>

## 3. 전체 흐름

---
> 게시글 작성(`write-post`) 기준의 흐름입니다. (게시글 저장 → 아웃박스 저장 → Kafka Producer → Kafka Broker → Kafka Consumer)

<br>

```mermaid
sequenceDiagram
    autonumber
    actor U as 사용자
    participant S as server-social
    participant SDB as Social DB
    participant K as Kafka Broker
    participant C as server-consumer
    participant RD as Redis
    participant NDB as 알림 DB (샤드 0, 1)

    U->>S: POST /api/posts
    S->>SDB: [트랜잭션] post INSERT + outbox_event INSERT (PENDING)
    S-->>U: 201 Created
    Note over S: 커밋 이후 별도 스레드 (AFTER_COMMIT + @Async)
    S->>K: write-post 전송 (key = postId)
    K-->>S: ack (acks=all)
    S->>SDB: outbox_event → PUBLISHED
    K->>C: write-post 소비
    C->>K: [Kafka 트랜잭션] 팔로워 구간별 write-post-fanout 전송
    K->>C: write-post-fanout 소비 (3개 파티션 병렬)
    C->>RD: 완료 여부 확인, 락 획득
    C->>NDB: 샤드별 알림 bulk INSERT
    C->>RD: 완료 마크
    C-->>U: 알림 전송 (best-effort)
```

<br>

**✅ 단계별 설명**

1. **게시글 저장 + 아웃박스 저장** : `PostService.write()`가 게시글과 `outbox_event`(PENDING)를 하나의 트랜잭션으로 저장한 뒤 바로 응답합니다.
2. **Kafka Producer** : 커밋 직후 `OutboxRelay`가 별도 스레드에서 아웃박스를 Kafka로 전송하고, 성공하면 `PUBLISHED`로 바꿉니다. 실패하거나 누락된 이벤트는 3초마다 도는 폴링(Fallback)이 다시 전송합니다.
3. **Kafka Broker** : `acks=all`로 저장된 메시지를 retention 기간 동안 보관합니다.
4. **Kafka Consumer (`write-post`)** : 작성자의 팔로워를 1,000명 단위 구간으로 나누고, **구간의 경계값만** 담은 메시지를 `write-post-fanout` 토픽에 전송합니다.
5. **Kafka Consumer (`write-post-fanout`)** : 구간에 해당하는 팔로워를 조회해 샤드별로 알림을 bulk INSERT하고, 새로 저장된 알림을 전송합니다.

- 좋아요와 팔로우는 4번 단계 없이 `like-post`, `follow-member` Consumer가 바로 알림 1건을 저장하고 전송합니다.

<br>

**✅ 토픽 구성**

| 토픽 | 파티션 | 파티션 키 | Consumer Group (concurrency) | DLT |
| :--- | ---: | :--- | :--- | :--- |
| `write-post` | 1 | `postId` | `write-post` (1) | `write-post.DLT` |
| `write-post-fanout` | 3 | `eventId:startFollowerId` | `write-post-fanout` (3) | `write-post-fanout.DLT` |
| `like-post` | 3 | `postId:actorId` | `like-post` (3) | `like-post.DLT` |
| `follow-member` | 2 | `toId:fromId` | `follow-member` (2) | `follow-member.DLT` |

<br>

## 4. 트랜잭셔널 아웃박스 패턴

---
### ✏️ 이중 쓰기(Dual Write) 문제

<aside>

- DB 커밋과 Kafka 전송은 서로 다른 시스템에 대한 쓰기이므로 **하나의 트랜잭션으로 묶을 수 없습니다.**
- 커밋 후 전송 전에 서버가 죽거나 그 순간 브로커가 응답하지 않으면, **게시글은 저장됐지만 이벤트는 사라집니다.**
- 반대로 트랜잭션 안에서 먼저 전송하면, 이후 롤백됐을 때 **존재하지 않는 게시글에 대한 이벤트**가 발행됩니다.
</aside>

<br>

### ✏️ 아웃박스 테이블

> 이벤트를 Kafka로 바로 보내지 않고, **비즈니스 데이터와 같은 DB, 같은 트랜잭션**으로 `outbox_event` 테이블에 먼저 저장합니다.
>
> 커밋되면 이벤트도 반드시 남고, 롤백되면 이벤트도 함께 사라집니다. 이후 Relay가 테이블에 남은 이벤트를 Kafka로 옮깁니다.

<br>

**✅ outbox_event 테이블**
```sql
CREATE TABLE outbox_event (
    id            BIGINT       NOT NULL AUTO_INCREMENT,
    event_id      CHAR(36)     NOT NULL,  -- [1]
    event_type    VARCHAR(20)  NOT NULL,  -- [2]
    aggregate_id  BIGINT       NOT NULL,
    partition_key VARCHAR(100) NOT NULL,  -- [3]
    payload       TEXT         NOT NULL,
    status        VARCHAR(20)  NOT NULL,  -- [4]
    published_at  DATETIME,
    retry_count   INT          NOT NULL DEFAULT 0,  -- [5]
    retry_at      DATETIME     NOT NULL,
    last_error    VARCHAR(255),
    created_at    DATETIME     NOT NULL,
    updated_at    DATETIME     NOT NULL,

    PRIMARY KEY (id),
    CONSTRAINT uk_outbox_event UNIQUE (event_id),
    INDEX idx_outbox_status_craeted (status, created_at)  -- [6]
) ENGINE=InnoDB;
```
**[1]** 이벤트마다 발급하는 UUID로, Consumer에서 **멱등키**로 사용합니다.

**[2]** 이벤트 타입(`WRITE_POST`, `LIKE_POST`, `FOLLOW_MEMBER`)으로, 발행할 토픽을 결정합니다.

**[3]** 이벤트를 저장하는 시점에 Kafka 파티션 키를 함께 저장합니다. ([파티션 키 선택 기준](#6-파티션-키-선택-기준))

**[4]** `PENDING` → `PUBLISHED` / `FAILED`로 상태가 바뀝니다.

**[5]** `retry_count`, `retry_at`, `last_error`는 발행 실패 시 백오프 재시도에 사용합니다.

**[6]** Relay의 PENDING 조회와 Cleanup의 PUBLISHED 삭제가 모두 `status`와 `created_at`으로 조회하므로 복합 인덱스를 추가했습니다.

<br>

**✅ PostService**
```java
@Transactional
public Long write(Long loginId, PostRequest postRequest) {
    Member loginMember = getMemberOrThrow(loginId);
    Post savedPost = postRepository.save(Post.create(loginMember, postRequest.getContent()));

    outboxEventRecorder.record(new WritePostEvent(savedPost.getId(), savedPost.getMember().getId()));

    return savedPost.getId();
}
```
- 게시글 저장과 아웃박스 저장이 하나의 트랜잭션 안에서 실행됩니다.
- Kafka 전송 코드가 없으므로, **브로커 상태와 관계없이 API 응답이 나갑니다.**

<br>

**✅ OutboxEventRecorder**
```java
@Component
@RequiredArgsConstructor
public class OutboxEventRecorder {
    ...
    @Transactional(propagation = Propagation.MANDATORY) // [1]
    public void record(SocialEvent socialEvent) {
        OutboxEvent outbox = switch (socialEvent) { // [2]
            case WritePostEvent writePostEvent -> writePostToOutbox(writePostEvent);
            case LikePostEvent likePostEvent -> likePostToOutbox(likePostEvent);
            case FollowMemberEvent followMemberEvent -> followMemberToOutbox(followMemberEvent);
        };

        OutboxEvent savedOutbox = outboxRepository.save(outbox);

        publisher.publishEvent(new OutboxCreatedEvent(savedOutbox.getId())); // [3]
    }
    ...
}
```
**[1]** `MANDATORY`는 이미 진행 중인 트랜잭션이 없으면 예외를 던집니다. 아웃박스가 **비즈니스 트랜잭션 밖에서 단독으로 저장되는 실수**를 막습니다.

**[2]** `SocialEvent`를 `sealed interface`로 선언해, 이벤트 타입이 추가되면 `switch`에서 컴파일 오류가 나도록 했습니다.

**[3]** 아웃박스 id만 담은 스프링 이벤트를 발행합니다. 실제 Kafka 전송은 커밋 이후 `OutboxRelay`가 처리합니다.

<br>

➡️ 아웃박스 패턴으로 **비즈니스 데이터가 커밋되면 이벤트도 반드시 발행**되도록 보장했습니다. (Producer 측 at-least-once)

<br>


## 5. Outbox Relay

---
> 아웃박스에 저장된 이벤트를 Kafka로 옮기는 역할입니다. 두 가지 경로로 발행합니다.

| 경로 | 트리거 | 역할 |
| :--- | :--- | :--- |
| 즉시 발행 | 트랜잭션 커밋 직후 (`AFTER_COMMIT` + `@Async`) | 정상 상황에서 지연 없이 발행 |
| Relay Fallback | 3초마다 폴링 (`@Scheduled`) | 즉시 발행이 실패했거나 누락된 PENDING 이벤트를 다시 발행 |

- 폴링만 사용하면 모든 이벤트가 최대 폴링 주기만큼 늦어지고, 주기를 줄일수록 DB 부하가 커집니다.
- 즉시 발행만 사용하면 커밋 직후 서버가 죽거나 스레드 풀이 가득 찬 경우 이벤트가 PENDING으로 남은 채 방치됩니다.
- 그래서 **정상 경로는 즉시 발행, 예외 경로는 폴링**으로 역할을 나눴습니다.

<br>

### ✏️ 즉시 발행

**✅ OutboxRelay.onCreated()**
```java
@Async(AsyncConfig.OUTBOX_RELAY_EXECUTOR) // [1]
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT) // [2]
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void onCreated(OutboxCreatedEvent event) {
    outboxRepository.findById(event.outboxId())
            .filter(outbox -> outbox.getStatus() == OutboxStatus.PENDING)
            .ifPresent(outbox -> {
                try {
                    sendInternal(outbox);
                    markPublished(outbox); // [3]
                } catch (RuntimeException e) {
                    handleFailure(outbox, e, "[Outbox]"); // [4]
                }
            });
}
```
**[1]** 전용 스레드 풀에서 실행되므로, Kafka 응답을 기다리는 시간이 **API 응답 시간에 포함되지 않습니다.** 스레드 풀이 가득 차면 작업을 버리고 로그만 남기며, 해당 이벤트는 Fallback이 처리합니다.

**[2]** 비즈니스 트랜잭션이 **커밋된 경우에만** 실행됩니다. 롤백되면 아웃박스도 없으므로 발행할 것이 없습니다.

**[3]** `UPDATE ... WHERE id = ? AND status = 'PENDING'` 조건부 갱신입니다. Fallback이 먼저 발행해 이미 `PUBLISHED`라면 0건이 갱신되고 그대로 종료합니다.

**[4]** 브로커 장애(타임아웃)는 상태를 바꾸지 않고 Fallback에게 맡깁니다.

<br>

### ✏️ Relay Fallback

**✅ OutboxRepository.findPendingForRelay()**
```sql
SELECT *
FROM outbox_event
WHERE status = 'PENDING'
AND retry_at <= :now
ORDER BY created_at ASC, id ASC
LIMIT :limit
FOR UPDATE SKIP LOCKED
```
- `retry_at <= now` 조건으로 **백오프 시간이 지난 이벤트만** 가져옵니다. (최초 저장 시 `retry_at = created_at`)
- `FOR UPDATE SKIP LOCKED`로 다른 인스턴스가 잡고 있는 행은 건너뜁니다. 서버를 여러 대 띄워도 **같은 이벤트를 두 인스턴스가 동시에 발행하지 않습니다.**
- 생성 순서대로 발행하므로, 장애 복구 후에도 이벤트가 대체로 발생 순서대로 전달됩니다.

<br>

**✅ OutboxRelay.relayFallback()**
```java
@Scheduled(fixedDelayString = "${app.outbox.relay.fixed-delay}")
@Transactional
public void relayFallback() {
    List<OutboxEvent> pending = outboxRepository.findPendingForRelay(LocalDateTime.now(), batchSize);
    ...
    for (int i = 0; i < pending.size(); i++) {
        OutboxEvent outbox = pending.get(i);
        try {
            sendInternal(outbox);
            publishedIds.add(outbox.getId());
        } catch (RuntimeException e) {
            if (handleFailure(outbox, e, tag) == FailureAction.ABORT) {
                break; // 브로커 장애 → 남은 이벤트도 실패할 것이므로 배치 중단
            }
        }
    }
    outboxRepository.markPublishedIn(publishedIds, LocalDateTime.now());
}
```

<br>

### ✏️ 실패 분류

> `KafkaProducer`는 `kafkaTemplate.send().get(timeout)`으로 전송 결과를 동기로 확인하고, 실패 원인을 세 가지로 분류해 던집니다.
>
> Relay는 분류된 예외에 따라 처리 방식을 다르게 가져갑니다.

| 예외 | 원인 예시 | 처리 | retry_count |
| :--- | :--- | :--- | :--- |
| `ProducerTimeoutException`<br>`ProducerInterruptedException` | 브로커 다운, 메타데이터 조회 실패, 전송 타임아웃, 종료 중 스레드 인터럽트 | **ABORT** : 상태를 바꾸지 않고 배치 중단 | 증가 안 함 |
| `ProducerNonRetriableException` | 알 수 없는 `eventType`, `RecordTooLargeException` 등 | 즉시 **FAILED** | - |
| `ProducerRetriableException`<br>분류되지 않은 예외 | 리더 변경 중 오류 등 일시 장애 | 백오프 후 재시도, 5번째 실패 시 **FAILED** | +1 |

- 브로커 장애는 이벤트 자체의 문제가 아니므로 `retry_count`를 올리지 않습니다. 올리면 장애가 길어질 때 **정상 이벤트들이 모두 FAILED로 넘어가** 사실상 유실됩니다.
- 브로커 장애 시에는 다음 이벤트도 같은 이유로 실패하므로, 타임아웃을 이벤트 수만큼 기다리지 않도록 배치를 바로 중단합니다.
- 재시도 백오프는 `min(2^retryCount, 300)`초입니다. (2초 → 4초 → 8초 → 16초 → FAILED)

<br>

### ✏️ 상태 전이

```mermaid
stateDiagram-v2
    [*] --> PENDING : 비즈니스 트랜잭션에서 INSERT
    PENDING --> PUBLISHED : 전송 성공
    PENDING --> PENDING : 일시 장애, retry_count 증가 후 백오프
    PENDING --> FAILED : 영구 실패 또는 재시도 5회 도달
    PUBLISHED --> [*] : 6시간 후 Cleanup 삭제
    FAILED --> [*] : 수동 확인
```

- 모든 상태 변경 쿼리는 `WHERE status = 'PENDING'` 조건을 포함합니다. 즉시 발행과 Fallback이 경합하더라도 **이미 PUBLISHED나 FAILED가 된 이벤트를 되돌리지 않습니다.**

<br>

### ✏️ 아웃박스 정리 (OutboxCleanupScheduler)

```sql
DELETE FROM outbox_event
WHERE status = 'PUBLISHED'
AND created_at < :threshold  -- now - 6시간
ORDER BY created_at ASC
LIMIT 5000
```
- 30초마다 6시간이 지난 `PUBLISHED` 이벤트를 최대 5,000건씩 삭제해 테이블이 커지지 않도록 합니다.
- `LIMIT`으로 한 번에 지우는 양을 제한해 긴 락과 큰 undo 로그를 피했습니다.
- `FAILED` 이벤트는 원인 확인을 위해 삭제하지 않습니다.

<br>

➡️ 즉시 발행과 Fallback 폴링을 함께 사용해, **평소에는 지연 없이 발행하고 장애 상황에서도 이벤트를 놓치지 않도록** 했습니다.

<br>

## 6. 파티션 키 선택 기준

---
> 파티션 키는 메시지가 어느 파티션으로 갈지 결정합니다. 다음 세 가지를 기준으로 선택했습니다.

<aside>

1. **순서가 필요한 단위** : 같은 키는 같은 파티션으로 들어가 순서가 보장됩니다.
2. **균등 분산** : 특정 키에 메시지가 몰리면 한 파티션(한 Consumer)만 바빠지는 **핫 파티션**이 생깁니다.
3. **중복 메시지의 위치** : 같은 이벤트를 재발행해도 키가 같으므로 같은 파티션으로 들어가고, 같은 Consumer가 **순차적으로** 처리합니다. 덕분에 대부분의 중복은 Redis 완료 마크만으로 걸러집니다.
</aside>

<br>

| 토픽 | 파티션 키 | 선택 이유 |
| :--- | :--- | :--- |
| `write-post` | `postId` | 게시글 1건당 이벤트 1건입니다. 현재 파티션은 1개지만, 파티션을 늘려도 같은 게시글의 이벤트 순서가 유지되도록 게시글 단위 키를 사용했습니다. |
| `like-post` | `postId:actorId` | 셀럽의 인기 게시글에는 좋아요가 몰립니다. `postId`만 쓰면 한 게시글의 좋아요가 전부 한 파티션에 쌓이므로, 누른 사람(`actorId`)까지 키에 포함해 분산했습니다. |
| `follow-member` | `toId:fromId` | 셀럽(`toId`)에게 팔로우가 몰립니다. 대상 회원만 키로 쓰면 핫 파티션이 생기므로 팔로우한 회원(`fromId`)까지 포함했습니다. |
| `write-post-fanout` | `eventId:startFollowerId` | 게시글 1건에서 나온 여러 팔로워 구간이 **서로 다른 파티션으로 흩어져** 3개 Consumer가 병렬로 처리합니다. |

- 알림은 조회 시 `created_at` 기준으로 정렬되므로, 서로 다른 회원의 좋아요나 팔로우 사이에는 처리 순서가 필요하지 않습니다. 그래서 순서 보장 범위를 **"같은 회원이 같은 대상에게 한 행동"** 까지로 좁히고 분산을 우선했습니다.
- Kafka 파티션 키와 알림 DB의 샤드 키(`receiver_id`)는 목적이 다르므로 따로 정했습니다.

<br>

## 7. Consumer 멱등 처리

---
### ✏️ 멱등 처리가 필요한 이유

> 아웃박스 패턴은 **"적어도 한 번(at-least-once)"** 발행을 보장할 뿐, **"정확히 한 번"** 을 보장하지 않습니다.
>
> 이벤트를 잃지 않기 위해 재전송을 허용했으므로, **같은 메시지가 두 번 이상 도착하는 것을 전제**로 Consumer를 설계해야 합니다.

<br>

**✅ 중복 메시지가 생기는 지점**

| 위치 | 상황 |
| :--- | :--- |
| Outbox Relay | Kafka 전송은 성공했지만 `PUBLISHED`로 바꾸기 전에 서버가 죽으면, Fallback이 같은 이벤트를 다시 발행합니다. |
| Outbox Relay | 즉시 발행 스레드와 Fallback이 같은 PENDING 이벤트를 거의 동시에 읽으면 둘 다 전송할 수 있습니다. |
| Producer | 멱등성 Producer는 **한 Producer 세션(PID) 안의 재시도**만 중복 제거합니다. 서버 재기동 후의 재전송은 막지 못합니다. |
| Consumer | 알림을 저장한 뒤 offset을 커밋하기 전에 죽거나 리밸런싱이 일어나면, 같은 메시지를 다시 받습니다. |
| Consumer | 리밸런싱 중에는 이전 소유자가 처리 중인 메시지를 새 소유자가 **동시에** 처리할 수 있습니다. |

- Kafka 트랜잭션은 **Kafka → Kafka 구간**(offset 커밋과 메시지 발행)만 원자적으로 묶을 수 있습니다. Consumer가 **알림 DB에 쓰는 작업은 Kafka 트랜잭션에 포함되지 않습니다.**
- 따라서 알림이 중복 저장되거나 중복 전송되지 않도록 **Consumer에서 직접 멱등성을 보장**해야 합니다.

<br>

### ✏️ 멱등키 선택 기준

> 멱등키는 "같은 이벤트인가?"를 판별하는 기준입니다. 다음 조건을 만족해야 합니다.

<aside>

1. **이벤트 발생 1건당 유일**해야 합니다.
2. **재전송해도 바뀌지 않아야** 합니다. 그러려면 전송 시점이 아니라 이벤트를 만드는 시점에 한 번만 발급해야 합니다.
3. **Kafka 메타데이터에 의존하지 않아야** 합니다.
</aside>

<br>

**✅ 후보 비교**

| 후보 | 판단 |
| :--- | :--- |
| topic-partition-offset | ❌ 아웃박스에서 재발행한 메시지는 새 offset을 받으므로, 같은 이벤트를 다른 메시지로 판단합니다. |
| 비즈니스 ID (`postId`, `likeId` 등) | ❌ 한 엔티티에서 여러 종류의 이벤트가 생길 수 있어(예: 게시글 수정 이벤트 추가 시) "같은 엔티티"와 "같은 이벤트"가 구분되지 않습니다. |
| **`eventId` (UUID)** | ✅ 이벤트 객체를 만들 때 한 번 발급하고 아웃박스에 `UNIQUE`로 저장합니다. 재발행할 때도 저장된 payload를 그대로 보내므로 값이 바뀌지 않습니다. |

<br>

**✅ 단계별 멱등키**

| 단계 | 멱등키 | 이유 |
| :--- | :--- | :--- |
| Redis 완료 마크 / 락 | `{eventType}:{eventId}` | `write-post`와 `write-post-fanout`이 같은 `eventId`를 공유하므로, 이벤트 타입으로 네임스페이스를 나눴습니다. |
| `write-post-fanout` | `{eventId}:{start}-{end}` | 게시글 이벤트 1건이 여러 팔로워 구간 메시지로 나뉘므로, **구간 하나가 독립된 작업 단위**입니다. |
| 알림 DB | `(event_id, receiver_id)` 유니크 키 | 최종 결과 기준으로 **"한 이벤트로 한 수신자에게 가는 알림은 1건"** 입니다. |

<br>

### ✏️ 처리 흐름 (like-post, follow-member)

```mermaid
flowchart TD
    A[메시지 수신] --> B{"Redis 완료 마크 있음?"}
    B -- 예 --> Z[skip 후 ack]
    B -- 아니오 --> C{"Redis 락 획득"}
    C -- 다른 Consumer가 보유 --> R["RetryableConsumerException<br/>백오프 후 재시도"]
    C -- "획득 또는 Redis 장애" --> D{"완료 마크 재확인"}
    D -- 예 --> L[락 해제] --> Z
    D -- 아니오 --> E[알림 DB 저장]
    E --> F[Redis 완료 마크]
    F --> G["알림 전송 (best-effort)"]
    G --> H[락 해제]
    H --> I[ack, offset 커밋]
```

<br>

**✅ LikePostListener**
```java
private void process(LikePostEvent event) {
    String eventId = event.getEventId();

    // [1] 이미 처리된 이벤트면 skip
    if (idempotencyCache.isProcessed(EVENT_TYPE, eventId)) {
        return;
    }

    // [2] 락 획득 (동시 처리 방지)
    IdempotencyCache.LockHandle lock = idempotencyCache.tryLock(EVENT_TYPE, eventId);

    if (lock.isHeldByOther()) {
        // [3] skip(ack) 하지 않음
        throw new RetryableConsumerException("[LIKE-POST] 다른 Consumer가 처리 중 : eventId=" + eventId);
    }

    try {
        // [4] 더블 체크
        if (idempotencyCache.isProcessed(EVENT_TYPE, eventId)) {
            return;
        }
        handle(event); // [5] 알림 저장 → 완료 마크 → 알림 전송
    } finally {
        idempotencyCache.releaseLock(lock);
    }
}
```
**[1]** 대부분의 중복 메시지는 같은 파티션으로 들어와 순차 처리되므로, 완료 마크 확인만으로 걸러집니다.

**[2]** 리밸런싱처럼 두 Consumer가 같은 메시지를 **동시에** 처리하는 경우, 둘 다 [1]을 통과할 수 있습니다. 락으로 한 Consumer만 처리하도록 합니다.

**[3]** 락을 가진 Consumer가 처리 도중 죽으면 그 메시지는 아무도 처리하지 않게 됩니다. 그래서 바로 ack하지 않고 예외를 던져 **잠시 후 재시도**합니다. 재시도 시점에는 [1]에서 skip되거나, 락이 만료되어 직접 처리합니다.

**[4]** [1]과 [2] 사이에 다른 Consumer가 처리를 끝내고 락을 놓았을 수 있으므로 한 번 더 확인합니다.

**[5]** 저장한 뒤 완료 마크를 먼저 찍고 전송합니다. 전송 도중 죽어도 재처리할 때 알림을 다시 저장하거나 다시 전송하지 않습니다.

<br>

### ✏️ write-post : Kafka 트랜잭션과 커밋 후 완료 마크

**✅ WritePostListener**
```java
@KafkaListener(topics = KafkaTopic.WRITE_POST, containerFactory = KafkaConsumerConfig.WRITE_POST_CF)
public void listener(ConsumerRecord<String, String> record, Acknowledgment ack) {
    WritePostEvent event = parse(record.value());

    if (idempotencyCache.isProcessed(EVENT_TYPE, event.getEventId())) { // [1]
        ack.acknowledge();
        return;
    }

    process(event);                               // [2]
    markProcessedAfterCommit(event.getEventId()); // [3]
    ack.acknowledge();
}

private void process(WritePostEvent event) {
    ...
    Long cursorFollowerId = null;
    while (true) {
        Long boundaryFollowerId =
                followQueryRepository.findBoundaryFollowerId(event.getActorId(), cursorFollowerId, batchSize);

        kafkaTemplate.send(
                KafkaTopic.WRITE_POST_FANOUT,
                eventId + ":" + cursorFollowerId,
                new WritePostFanoutEvent(eventId, postId, actorId, nickname, cursorFollowerId, boundaryFollowerId)
        );

        if (boundaryFollowerId == null) break; // 마지막 구간
        cursorFollowerId = boundaryFollowerId;
    }
}
```
**[1]** Producer가 같은 이벤트를 중복 발행한 경우, Fan-out 메시지를 다시 만드는 낭비를 막습니다.

**[2]** 팔로워 ID 목록이 아니라 **구간 경계값(`start` 초과 ~ `end` 이하)** 만 전송합니다. 팔로워가 아무리 많아도 메시지가 작고, 이 Consumer가 팔로워 전체를 메모리에 올리지 않습니다.

**[3]** 완료 마크는 **Kafka 트랜잭션이 커밋된 뒤에만** 찍습니다(`TransactionSynchronization.afterCommit`). 커밋 전에 찍었다가 트랜잭션이 롤백되면, 재시도할 때 완료 상태로 판단해 skip하므로 **Fan-out 메시지가 영영 발행되지 않습니다.**

- 컨테이너에 `KafkaTransactionManager`를 설정해 **Fan-out 메시지 발행과 offset 커밋을 하나의 Kafka 트랜잭션**으로 묶었습니다.
- 중간에 실패하면 이미 보낸 Fan-out 메시지도 함께 롤백되고, `write-post-fanout` Consumer는 `read_committed`로 커밋된 메시지만 읽습니다. 따라서 **일부 구간만 발행된 상태가 노출되지 않습니다.**

<br>

### ✏️ write-post-fanout : 구간 단위 + 팔로워 단위 멱등

**✅ WritePostFanoutListener**
```java
private void process(WritePostFanoutEvent event) {
    String idempotencyKey = event.eventId() + ":" + start + "-" + end; // [1]
    ... // 완료 마크 확인 → 락 → 더블 체크 (like-post와 동일)
    handle(event);
    idempotencyCache.markProcessed(EVENT_TYPE, idempotencyKey); // [3]
    ...
}

private void handle(WritePostFanoutEvent event) {
    List<Long> followerIds =
            followQueryRepository.findFollowerIds(event.authorId(), event.startFollowerId(), event.endFollowerId());

    Map<Long, List<Long>> idsByShard = followerIds.stream()
            .collect(Collectors.groupingBy(followerId -> followerId % mod));

    idsByShard.forEach((shardKey, ids) -> {
        List<Notification> saved = notificationService.saveWritePostNotification(shardKey, ids, ...); // [2]
        send(saved, event.authorNickname());
    });
}
```
**[1]** 구간마다 별도의 멱등키를 사용합니다.

**[2]** 샤드별로 `INSERT ... ON DUPLICATE KEY UPDATE id = id`로 저장하고, **이번 호출에서 새로 저장된 알림만** 반환해 전송합니다. 이미 저장된 팔로워는 다시 전송하지 않는 것이 목적입니다.

**[3]** 모든 샤드 저장이 끝난 뒤에만 완료 마크를 찍습니다.

<br>

➡️ **Redis(빠른 1차 필터) + DB 유니크 키(최종 방어)** 2단계로 중복을 막고, Kafka 트랜잭션으로 Fan-out 메시지의 부분 발행을 막았습니다.

<br>

## 8. Redis 활용

---
> Consumer의 멱등 처리에서 Redis를 **처리 완료 마크**와 **처리 중 락** 두 가지 용도로 사용합니다.

| 용도 | 키 | 명령 | TTL |
| :--- | :--- | :--- | :--- |
| 처리 완료 마크 | `idempotency:done:{eventType}:{eventId}` | `SET key "1" EX` | 24시간 |
| 처리 중 락 | `idempotency:lock:{eventType}:{eventId}` | `SET key token NX EX` | 20초 |
| 락 해제 | - | Lua 스크립트로 `GET == token`일 때만 `DEL` | - |

<br>

**✅ Redis를 선택한 이유**

<aside>

- 모든 메시지가 거치는 경로이므로 **인메모리 조회 속도**가 중요합니다.
- **TTL로 자동 만료**되므로 완료 마크를 정리하는 배치가 필요 없습니다.
- `SET NX EX`로 **락 획득과 만료 설정을 원자적으로** 처리할 수 있습니다.
- 알림 DB는 `receiver_id`로 샤딩되어 있어, 이벤트 단위의 공용 체크 저장소로 쓰기에 적합하지 않습니다.
</aside>

<br>

**✅ IdempotencyCache**
```java
public LockHandle tryLock(String eventType, String eventId) {
    String key = lockKey(eventType, eventId);
    String token = UUID.randomUUID().toString(); // [1]

    try {
        Boolean acquired = redisTemplate.opsForValue()
                .setIfAbsent(key, token, Duration.ofSeconds(lockTtlSeconds));

        return Boolean.TRUE.equals(acquired)
                ? new LockHandle(key, token, LockState.ACQUIRED)
                : new LockHandle(key, null, LockState.HELD_BY_OTHER);
    } catch (Exception e) {
        return new LockHandle(key, null, LockState.REDIS_UNAVAILABLE); // [3]
    }
}

public void releaseLock(LockHandle lock) {
    if (lock.state() != LockState.ACQUIRED) return;
    redisTemplate.execute(RELEASE_SCRIPT, List.of(lock.key()), lock.token); // [2]
}
```
```lua
-- RELEASE_SCRIPT
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])
else
    return 0
end
```
**[1]** 락 값으로 Consumer마다 다른 토큰을 저장합니다.

**[2]** 처리 시간이 TTL을 넘겨 락이 만료되고 다른 Consumer가 새 락을 잡았을 때, 원래 Consumer가 그냥 `DEL`하면 **남의 락을 지우게 됩니다.** 토큰이 같을 때만 삭제하도록 비교와 삭제를 Lua 스크립트로 원자적으로 처리했습니다.

**[3]** Redis 장애 시 예외를 던지지 않고 **락 없이 진행(fail-open)** 합니다. `isProcessed()`도 장애 시 `false`를 반환합니다. 알림 생성이 Redis 가용성에 묶이지 않도록 가용성을 우선하고, 최종 방어는 DB 유니크 키에 맡겼습니다.

<br>

## 9. 알림 전송은 트랜잭션 밖에서

---
> 외부 시스템 호출(Kafka 전송, 알림 푸시)은 모두 **DB 트랜잭션이 커밋된 뒤**에 수행합니다.

<br>

**✅ Producer 측 : 이벤트 발행**
- 비즈니스 트랜잭션에서는 아웃박스 INSERT까지만 하고, Kafka 전송은 커밋 이후 별도 스레드에서 수행합니다. ([4장](#4-트랜잭셔널-아웃박스-패턴), [5장](#5-outbox-relay))

<br>

**✅ Consumer 측 : 알림 저장과 전송**
```java
@Service
@Sharding(target = ShardingTarget.NOTIFICATION)
@NotificationTransactional // [1]
public class NotificationService {
    public Notification saveLikePostNotification(...) { ... }
}
```
```java
// LikePostListener.handle()
savedNotification = notificationService.saveLikePostNotification(...); // [1] 저장 후 커밋
idempotencyCache.markProcessed(EVENT_TYPE, eventId);                   // [2]
send(savedNotification, actorNickname);                                // [3] 트랜잭션 밖

private void send(Notification notification, String actorNickname) {
    try {
        senderResolver.resolve().send(NotificationDto.of(notification, actorNickname));
    } catch (Exception e) {
        log.error("[LIKE-POST] 알림 전송 실패 : id={}", notification.getId(), e); // [4]
    }
}
```
**[1]** 알림 저장 트랜잭션은 `NotificationService` 메서드가 끝나면서 커밋됩니다.

**[2]** 전송 전에 완료 마크를 찍습니다.

**[3]** 전송은 커밋된 알림에 대해서만, 트랜잭션 밖에서 수행합니다.

**[4]** 전송 실패는 로그만 남기고 예외를 다시 던지지 않습니다. **메시지 재시도를 일으키지 않습니다.**

<br>

**✅ 전송을 트랜잭션 안에서 하면 생기는 문제**

| 문제 | 설명 |
| :--- | :--- |
| 유령 알림 | 전송한 뒤 커밋이 실패하면, 사용자는 **DB에 없는 알림**을 받습니다. |
| 중복 전송 | 전송 실패로 트랜잭션이 롤백되면 메시지가 재시도되고, Fan-out의 경우 **이미 전송된 다른 수신자들에게 다시 전송**됩니다. |
| 커넥션 점유 | 푸시 같은 외부 I/O가 느려지면, 그동안 샤드 DB 커넥션과 트랜잭션을 붙잡고 있어 커넥션 풀이 고갈됩니다. |

- 결과적으로 **저장은 at-least-once + 멱등**으로 정확히 한 번에 가깝게, **전송은 at-most-once(best-effort)** 로 처리합니다.
- 전송에 실패해도 알림은 DB에 남아 있으므로, 사용자는 알림 조회 API(`GET /api/notifications`)로 확인할 수 있습니다.

<br>

## 10. DLQ (Dead Letter Queue)

---
> 재시도해도 처리할 수 없는 메시지가 파티션을 계속 막지 않도록, 일정 횟수 실패한 메시지는 `{토픽}.DLT` 토픽으로 옮기고 다음 메시지를 처리합니다.

<br>

**✅ KafkaConsumerConfig**
```java
private DefaultErrorHandler errorHandler(KafkaTemplate<String, String> dltKafkaTemplate, String dltTopic) {
    DefaultErrorHandler errorHandler =
            new DefaultErrorHandler(deadLetterRecoverer(dltKafkaTemplate, dltTopic), retryBackOff()); // [1]
    errorHandler.addNotRetryableExceptions(NonRetryableConsumerException.class); // [2]
    errorHandler.setCommitRecovered(true); // [3]
    return errorHandler;
}

private DeadLetterPublishingRecoverer deadLetterRecoverer(KafkaTemplate<String, String> dltKafkaTemplate,
                                                          String dltTopic) {
    return new DeadLetterPublishingRecoverer(
            dltKafkaTemplate,
            (record, ex) -> new TopicPartition(dltTopic, record.partition()) // [4]
    );
}

private BackOff retryBackOff() {
    // 1초 → 2초 → 4초 → 8초 → 10초, 최대 5번 (총 대기 약 25초)
    ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(retryProps.maxRetries());
    backOff.setInitialInterval(retryProps.initialInterval().toMillis());
    backOff.setMultiplier(retryProps.multiplier());
    backOff.setMaxInterval(retryProps.maxInterval().toMillis());
    return backOff;
}
```
**[1]** 지수 백오프로 최대 5번 재시도하고, 그래도 실패하면 DLT로 보냅니다.

**[2]** 재시도해도 결과가 같은 예외는 **재시도 없이 바로** DLT로 보냅니다.

**[3]** DLT로 보낸 뒤 원본 메시지의 offset을 커밋해, 같은 메시지가 파티션을 막는 **poison pill**을 방지합니다.

**[4]** 원본과 같은 파티션 번호의 DLT 파티션으로 보냅니다. 그래서 DLT 토픽의 파티션 수를 원본 토픽과 같게 맞췄습니다.

<br>

**✅ 예외 분류**

| 구분 | 예외 | 예시 | 처리 |
| :--- | :--- | :--- | :--- |
| 재시도 불가 | `NonRetryableConsumerException` | JSON 역직렬화 실패, 필수 값 누락, 유니크 키 외 제약 위반 | 즉시 DLT |
| 재시도 가능 | `RetryableConsumerException` | 다른 Consumer가 락을 보유 중 | 백오프 재시도 → DLT |
| 재시도 가능 | 그 외 예외 | DB 커넥션 실패 등 일시 장애 | 백오프 재시도 → DLT |
| DLT 대상 아님 | - | 빈 payload, 대상 엔티티 없음(좋아요 취소, 언팔로우 등) | 로그 후 ack (skip) |

<br>

**✅ write-post : AfterRollbackProcessor**
```java
DefaultAfterRollbackProcessor<String, String> afterRollbackProcessor =
        new DefaultAfterRollbackProcessor<>(
                deadLetterRecoverer(dltKafkaTemplate, KafkaTopic.WRITE_POST_DLT),
                retryBackOff(),
                kafkaTemplate, // 트랜잭션용 템플릿 : DLT로 보낸 메시지의 offset을 트랜잭션으로 커밋
                true           // commitRecovered
        );
afterRollbackProcessor.addNotRetryableExceptions(NonRetryableConsumerException.class);
factory.setAfterRollbackProcessor(afterRollbackProcessor);
```
- `write-post` 컨테이너는 Kafka 트랜잭션을 사용하므로, 예외가 발생하면 트랜잭션이 먼저 롤백됩니다.
- 그래서 `DefaultErrorHandler` 대신 **롤백 이후에 동작하는 `AfterRollbackProcessor`** 에 재시도와 DLT 정책을 설정했습니다.

<br>

**✅ 역직렬화를 Listener에서 하는 이유**
- 모든 Consumer의 value deserializer를 `StringDeserializer`로 고정하고, JSON 파싱은 Listener 안에서 합니다.
- Deserializer 단계에서 실패하면 Listener까지 오지 못한 채 같은 레코드를 계속 다시 읽는 **무한 루프**가 생길 수 있습니다. Listener에서 파싱하면 실패를 `NonRetryableConsumerException`으로 바꿔 바로 DLT로 보낼 수 있습니다.
- DLT 전송용 `KafkaTemplate<String, String>`과 타입이 맞아, 원본 payload를 그대로 DLT에 보관할 수 있습니다.

<br>

## 11. 장애 시나리오

---
**✅ Producer 측 (server-social)**

| 상황 | 동작 | 결과 |
| :--- | :--- | :--- |
| 비즈니스 커밋 직후, 즉시 발행 전에 서버 다운 | 아웃박스가 PENDING으로 남음 | 재기동한 인스턴스(또는 다른 인스턴스)의 Fallback이 발행 ✅ |
| Kafka 브로커 다운 | 전송 타임아웃 → ABORT, `retry_count` 유지 | API는 정상 응답. 브로커 복구 후 Fallback이 생성 순서대로 발행 ✅ |
| 이벤트 폭주로 비동기 스레드 풀 포화 | `RejectedExecutionHandler`가 로그만 남기고 작업을 버림 | Fallback이 최대 3초 지연으로 발행 ✅ |
| 전송 성공 후 `PUBLISHED` 전이 전에 서버 다운 | 아웃박스가 PENDING으로 남음 | Fallback이 재발행 → **중복 메시지** → Consumer 멱등 처리로 흡수 ✅ |
| 즉시 발행과 Fallback이 동시에 같은 이벤트 전송 | 두 번 전송, 상태 변경은 `status = 'PENDING'` 조건으로 한 번만 적용 | **중복 메시지** → Consumer 멱등 처리로 흡수 ✅ |
| 인스턴스 여러 대의 Fallback이 동시에 폴링 | `FOR UPDATE SKIP LOCKED` | 같은 이벤트를 나눠 갖지 않음 ✅ |
| 일시 장애 (리더 변경 등) | `retry_count + 1`, 2초 → 4초 → 8초 → 16초 백오프 | 대부분 재시도로 회복, 5번째 실패 시 FAILED |
| 레코드 자체 문제 (알 수 없는 타입, 메시지 크기 초과) | 즉시 FAILED | 다른 이벤트 발행은 계속 진행, FAILED는 수동 확인 |

<br>

**✅ Consumer 측 (server-consumer)**

| 상황 | 동작 | 결과                                                     |
| :--- | :--- |:-------------------------------------------------------|
| 완료 마크까지 찍은 뒤 offset 커밋 전에 Consumer 다운 | 재기동 후 같은 메시지 재수신 | Redis 완료 마크로 skip ✅                                    |
| 알림 저장 후 완료 마크 전에 Consumer 다운 | 재기동 후 같은 메시지 재수신, 완료 마크 없음 | DB 유니크 키에 의존                        |
| 리밸런싱으로 두 Consumer가 같은 메시지를 동시 처리 | Redis 락으로 한쪽만 처리, 다른 쪽은 재시도 | 재시도 시 완료 마크로 skip ✅                                    |
| 락을 잡은 Consumer가 처리 중 다운 | 다른 Consumer는 `HELD_BY_OTHER` → 재시도 | 락 TTL(20초) 만료 후 재시도(총 약 25초)에서 처리 ✅                    |
| `write-post` 처리 중 실패 | Kafka 트랜잭션 롤백, 이미 보낸 Fan-out 메시지도 abort | `read_committed`로 노출되지 않고, 재시도 시 처음부터 다시 발행 ✅          |
| 잘못된 형식의 메시지 | `NonRetryableConsumerException` | 즉시 DLT, 다음 메시지 계속 처리 ✅                                 |
| 알림 DB 샤드 장애 | 저장 실패 → 백오프 재시도 | 재시도 5회 안에 복구되면 처리, 아니면 DLT                             |
| 알림 전송(푸시) 실패 | 예외를 삼키고 로그만 남김 | 알림은 DB에 저장되어 있어 조회 API로 확인 가능                          |
| Redis 장애 | fail-open : 락과 완료 마크 없이 진행 | 처리는 계속되지만 중복 방어는 DB 유니크 키에 의존 |

<br>

## 12. 설정값 근거

---
**✅ Producer (server-social → `write-post`, `like-post`, `follow-member`)**

| 설정 | 값 | 근거 |
| :--- | :--- | :--- |
| `acks` | `all` | ISR 전체가 저장해야 성공으로 판단합니다. 리더 장애 시 유실을 막습니다. |
| `enable.idempotence` | `true` | Producer 내부 재시도로 인한 중복 저장을 막고 파티션 내 순서를 보장합니다. |
| `max.in.flight.requests.per.connection` | `5` | 멱등성 Producer가 순서를 보장할 수 있는 최대값입니다. (브로커가 최근 5개 배치의 시퀀스를 기억) |
| `retries` | `3` | 일시 오류는 Producer 내부에서 짧게 재시도하고, 그 이상은 Relay의 백오프 재시도에 맡깁니다. |
| `max.block.ms` | `2000` | 브로커가 다운돼 메타데이터를 가져오지 못할 때 `send()`가 오래 블로킹되지 않도록 합니다. (기본 60초) |
| `request.timeout.ms` | `3000` | 요청 1건의 응답 대기 시간입니다. (기본 30초) |
| `linger.ms` | `5` | 배치를 모으기 위해 짧게 대기해, 지연은 거의 늘리지 않고 처리량을 높입니다. |
| `delivery.timeout.ms` | `5000` | 전송 시작부터 최종 성공/실패 판단까지의 시간입니다. Kafka 제약 `delivery.timeout.ms ≥ linger.ms + request.timeout.ms`를 만족합니다. (기본 2분) |
| `app.kafka.producer.send-timeout` | `6000` | `future.get()` 대기 시간입니다. `delivery.timeout.ms`보다 길게 두어 **Kafka가 먼저 정확한 예외로 결과를 확정**하도록 했습니다. |

- 기본값보다 타임아웃을 크게 줄인 이유는, Relay가 Kafka 응답을 기다리는 동안 **DB 커넥션과 아웃박스 행 락을 잡고 있기 때문**입니다. 브로커 장애 시 빨리 실패하고 Fallback에 넘기는 것이 낫습니다.

<br>

**✅ Producer (server-consumer → `write-post-fanout`)**

| 설정 | 값 | 근거 |
| :--- | :--- | :--- |
| `transactionIdPrefix` | `tx-` | 트랜잭션 Producer를 활성화해 Fan-out 발행과 offset 커밋을 원자적으로 처리합니다. |
| `max.block.ms` / `request.timeout.ms` / `delivery.timeout.ms` | `3000` / `5000` / `10000` | 사용자 요청이나 DB 락과 무관한 Consumer 내부 작업이라 server-social보다 여유 있게 두었습니다. |

<br>

**✅ Outbox**

| 설정 | 값 | 근거 |
| :--- | :--- | :--- |
| `app.outbox.async.core-pool-size` | `5` | 평상시 즉시 발행 처리 스레드 수입니다. |
| `app.outbox.async.max-pool-size` | `10` | 즉시 발행 스레드는 Kafka 응답을 기다리는 동안 DB 커넥션을 잡고 있습니다. 커넥션 풀(30)의 1/3 이내로 제한해 API 요청용 커넥션을 남겼습니다. |
| `app.outbox.async.queue-capacity` | `500` | 순간적인 이벤트 폭주를 흡수합니다. 넘치는 작업은 버려도 Fallback이 처리하므로 유실되지 않습니다. |
| `app.outbox.async.await-termination-seconds` | `30` | 배포나 종료 시 진행 중인 발행을 마무리할 시간입니다. |
| `app.outbox.relay.fixed-delay` | `3000` | Fallback은 예외 경로이므로 3초 지연을 허용하고 폴링 부하를 줄였습니다. |
| `app.outbox.relay.batch-size` | `100` | 순차 동기 전송 동안 `FOR UPDATE` 락을 잡고 있으므로, 한 번에 잡는 행 수와 트랜잭션 시간을 제한했습니다. |
| `app.outbox.relay.max-retry` | `5` | 2 + 4 + 8 + 16 = 약 30초 동안 재시도합니다. 일시 장애는 대부분 이 안에 회복됩니다. |
| `app.outbox.relay.max-backoff-sec` | `300` | 재시도 횟수를 늘리더라도 백오프 간격이 5분을 넘지 않도록 하는 상한입니다. |
| `app.outbox.scheduler.ttl-hours` | `6` | 발행 완료 이벤트를 장애 추적용으로 잠시 보관합니다. |
| `app.outbox.scheduler.batch-size` | `5000` | 한 번의 DELETE로 지우는 양을 제한해 긴 락과 큰 undo 로그를 피했습니다. |
| `app.outbox.scheduler.fixed-delay` | `30000` | 30초마다 5,000건씩, 시간당 최대 60만 건을 정리할 수 있습니다. |
| `spring.task.scheduling.pool.size` | `2` | 기본값 1이면 Relay와 Cleanup이 서로를 기다리므로 각자 스레드를 갖도록 했습니다. |

<br>

**✅ Topic**

| 설정 | 값 | 근거 |
| :--- | :--- | :--- |
| `write-post` 파티션 | `1` | 이 단계는 팔로워 경계값만 계산하는 가벼운 작업이라 Consumer 1개로 충분합니다. 무거운 작업은 Fan-out 토픽으로 넘깁니다. |
| `write-post-fanout` 파티션 | `3` | 샤드별 bulk INSERT라는 무거운 작업을 3개 Consumer로 병렬 처리합니다. |
| `like-post` 파티션 | `3` | 인기 게시글에 좋아요가 몰리는 상황을 고려해 병렬도를 높였습니다. |
| `follow-member` 파티션 | `2` | 좋아요보다 발생 빈도가 낮습니다. |
| concurrency | 파티션 수와 동일 | 파티션보다 Consumer가 많으면 남는 Consumer는 놀게 됩니다. |
| `replicas` | `1` | 로컬 단일 브로커 환경입니다. |
| retention (일반 토픽) | `3d` | Consumer 장애가 길어져도 복구 후 재처리할 수 있는 기간입니다. |
| retention (DLT) | `7d` | 원인 분석과 수동 재처리에 필요한 시간을 확보합니다. |
| DLT 파티션 | 원본 토픽과 동일 | DLT 전송 시 원본과 같은 파티션 번호를 사용하기 때문입니다. |

<br>

**✅ Consumer**

| 설정 | 값 | 근거 |
| :--- | :--- | :--- |
| `enable.auto.commit` | `false` | 처리를 마친 뒤에만 offset을 커밋합니다. |
| `AckMode` | `MANUAL_IMMEDIATE` | `ack()` 호출 즉시 커밋해, 처리 완료와 커밋 사이의 간격(중복 재처리 범위)을 줄입니다. |
| `auto.offset.reset` | `earliest` | 새 Consumer Group이 시작될 때 기존 메시지부터 읽어 유실을 막습니다. |
| `isolation.level` (fanout) | `read_committed` | 롤백된 `write-post` 트랜잭션의 Fan-out 메시지를 읽지 않습니다. |
| value deserializer | `StringDeserializer` | 역직렬화 실패 무한 루프를 막고, DLT 템플릿과 타입을 맞춥니다. ([10장](#10-dlq-dead-letter-queue)) |
| `write-post.batch-size` | `1000` | Fan-out 메시지 1건 = 팔로워 1,000명입니다. 샤드별 bulk INSERT 크기, 트랜잭션 크기, 실패 시 재시도 범위를 적당한 크기로 유지합니다. |
| `write-post-fanout.max-poll-record` | `50` | 레코드 1건이 최대 1,000건을 INSERT합니다. 기본값 500이면 poll 1회에 최대 50만 건을 처리해야 해서 `max.poll.interval.ms`(기본 5분)를 넘기면 리밸런싱과 중복 처리가 발생할 수 있습니다. |
| retry | 1초 × 2배, 최대 10초, 5회 | 총 재시도 시간(약 25초)이 락 TTL(20초)보다 길어야, 처리 중 죽은 Consumer의 락이 만료된 뒤에도 재시도 기회가 남아 **DLT로 잘못 가지 않습니다.** |
| `lock-ttl-seconds` | `20` | 정상 처리 시간보다 충분히 길고, 재시도 총 시간보다는 짧게 잡았습니다. |
| `done-ttl-hours` | `24` | 중복 메시지는 대부분 수 초~수 분 안에 도착합니다(Relay 재시도 약 30초, Consumer 재시도 약 25초, 리밸런싱). 여유 있게 하루 보관하면서 Redis 메모리 사용량을 제한했습니다. |

<br>

## 13. 한계와 개선 방향

---
### ✏️ 알림 유니크 키에 `created_at`이 포함되어 DB 최종 방어가 동작하지 않음

<aside>

- 알림 테이블은 `created_at`으로 [파티셔닝](/docs/issues/issue5-0.md)되어 있고, MySQL은 파티션 테이블의 모든 유니크 키에 파티션 키를 포함해야 합니다. 그래서 유니크 키가 `(event_id, receiver_id, created_at)`입니다.
- `created_at`은 저장 시점의 `now()`이므로 **재처리할 때마다 값이 달라** 유니크 키에 걸리지 않습니다.
- 그 결과 **Redis 완료 마크가 없는 상태**에서 같은 이벤트를 다시 처리하면 알림이 중복 저장되고 중복 전송됩니다.
    - Redis 장애나 완료 마크 TTL 만료 후 재수신
    - Fan-out에서 일부 샤드만 저장된 뒤 다른 샤드가 실패해 재시도 (완료 마크는 모든 샤드 저장 후에 찍히므로)
- 현재 동작은 테스트로 기록해 두었습니다.
    - `NotificationRepositoryTest#duplicateSaveIsNotBlocked`
    - `NotificationBulkRepositoryTest#duplicateAcrossCallsIsNotIgnored`
    - `ConsumerIntegrationTest#duplicateAfterRedisMarkLost`
</aside>

**개선 방향**
- `created_at`을 저장 시각 대신 **이벤트 발생 시각(`occurredAt`)** 으로 저장하면, 재처리해도 같은 값이 되어 유니크 키가 동작합니다. (`WritePostFanoutEvent`에 `occurredAt` 추가 필요)
- 또는 파티셔닝하지 않은 `(event_id, receiver_id)` 중복 체크 테이블을 두고, 같은 샤드 트랜잭션 안에서 함께 INSERT합니다.

<br>

### ✏️ 단일 브로커 (replicas = 1)

- `acks=all`이어도 ISR이 리더 1개뿐이라, 브로커 디스크 장애 시 메시지가 유실될 수 있습니다.
- 운영 환경에서는 `replication.factor=3`, `min.insync.replicas=2`로 구성해야 `acks=all`이 의미를 갖습니다.

<br>

### ✏️ FAILED 아웃박스와 DLT 재처리 수단 부재

- `FAILED` 아웃박스와 DLT 메시지는 보관만 되고, 이를 감지하거나 다시 발행하는 수단이 없습니다.
- FAILED 건수와 DLT 적재량에 대한 모니터링 알림, 그리고 원인을 해결한 뒤 재발행하는 관리용 API나 배치가 필요합니다.

<br><br>

[뒤로가기](https://github.com/whxownss/celfeed)