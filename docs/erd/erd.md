# ERD 설계 및 근거

![erd](/docs/img/erd.png)

<br>

## 1. 개요

> CelFeed의 테이블은 **기본 DB**(`celfeed_social`)와 **알림 DB**(`celfeed_notification1`, `celfeed_notification2`)에 나뉘어 있습니다.
>
> 이 문서는 테이블별 컬럼·키·인덱스를 **어떤 쿼리 때문에 그렇게 정했는지** 정리합니다.


<br>

**✅ DB 구성**

| DB | 테이블 | 접근하는 서버 |
| :--- | :--- | :--- |
| 기본 DB (`celfeed_social`) | `member`, `follow`, `post`, `likes`, `outbox_event` | `server-social` (읽기·쓰기)<br>`server-consumer` (게시글·팔로워 조회)<br>`server-notification` (알림 actor 닉네임 조회) |
| 알림 DB (`celfeed_notification1`, `celfeed_notification2`) | `notification` | `server-consumer` (알림 저장)<br>`server-notification` (알림 조회·읽음·삭제)<br>`server-batch` (아카이브 이관) |

- 알림 DB 두 개는 스키마가 같은 **샤드**입니다. `receiver_id % 2`가 0이면 `celfeed_notification1`, 1이면 `celfeed_notification2`에 저장됩니다. ([알림 DB 샤딩 : 트래픽 분산](/docs/issues/issue6-0.md))

<br>

**✅ 공통 설계**

<aside>

- **PK** : 기본 DB 테이블은 `BIGINT AUTO_INCREMENT`, 알림 테이블은 애플리케이션에서 생성하는 **Snowflake ID**를 사용합니다.
- **NOT NULL** : 값이 없는 상태가 의미를 갖는 `outbox_event.published_at`, `outbox_event.last_error`를 제외한 모든 컬럼에 `NOT NULL`을 설정했습니다.
- **Enum** : `role`, `status`, `type`은 `@Enumerated(EnumType.STRING)`으로 이름을 그대로 저장합니다. enum 상수의 순서가 바뀌어도 저장된 값이 깨지지 않고, DB에서 값을 바로 읽을 수 있습니다. 또한 확장성을 고려하여 `VARCHAR` 타입으로 저장했습니다.
- **Boolean** : `is_deleted`, `is_read`는 `BooleanToYNConverter`로 `'Y'` / `'N'`을 저장하는 `VARCHAR(1)`입니다.
</aside>

<br>

## 2. 기본 DB

### ✏️ member

```sql
CREATE TABLE member (
    id         BIGINT       NOT NULL AUTO_INCREMENT,
    nickname   VARCHAR(20)  NOT NULL,  -- [1]
    email      VARCHAR(100) NOT NULL,  -- [2]
    password   VARCHAR(100) NOT NULL,
    role       VARCHAR(10)  NOT NULL,  -- [3]
    created_at DATETIME     NOT NULL,
    updated_at DATETIME     NOT NULL,

    PRIMARY KEY (id),
    CONSTRAINT uk_member_nickname UNIQUE (nickname), -- [1]
    CONSTRAINT uk_member_email    UNIQUE (email)     -- [2]
) ENGINE=InnoDB;
```
**[1]** 닉네임은 회원을 구분하는 값이므로 `UNIQUE`로 중복을 막습니다.
- 셀럽 검색(`GET /api/members/search`)은 닉네임 접두어로 찾고(`nickname LIKE '검색어%'`) 닉네임 오름차순으로 정렬합니다. `uk_member_nickname`의 B-Tree에서 범위 검색과 정렬을 함께 처리합니다.

**[2]** 로그인은 이메일로 회원을 찾으므로(`findByEmail`), `uk_member_email`로 한 건을 바로 찾습니다.

**[3]** `FAN`(팬)과 `CELEB`(셀럽) 두 값입니다. 셀럽 검색은 `role = 'CELEB'` 조건을 함께 사용합니다.

- 가입 전에 `existsByNickname`, `existsByEmail`로 중복을 검사하지만, 같은 값으로 **동시에** 가입하면 두 요청 모두 검사를 통과할 수 있습니다. 이 경우 두 번째 INSERT는 `UNIQUE` 제약이 막습니다.

<br>

**✅ 사용하는 쿼리**

| 기능 | 조건 | 인덱스 |
| :--- | :--- | :--- |
| 로그인 | `email = ?` | `uk_member_email` |
| 닉네임·이메일 중복 검사 | `nickname = ?` / `email = ?` | `uk_member_nickname` / `uk_member_email` |
| 셀럽 검색 | `nickname LIKE '?%' AND role = 'CELEB' ORDER BY nickname` | `uk_member_nickname` |
| 알림 actor 닉네임 조회 | `id IN (...)` | PK |

<br>

### ✏️ follow

> 팔로잉 목록(`from_id` 기준)과 팔로워 목록(`to_id` 기준)을 모두 조회하므로 **양방향으로 인덱스**를 두었습니다.

```sql
CREATE TABLE follow (
    id         BIGINT      NOT NULL AUTO_INCREMENT,
    from_id    BIGINT      NOT NULL,  -- 팔로우한 회원
    to_id      BIGINT      NOT NULL,  -- 팔로우 받은 회원
    created_at DATETIME    NOT NULL,

    PRIMARY KEY (id),
    CONSTRAINT fk_follow_from    FOREIGN KEY (from_id) REFERENCES member (id),
    CONSTRAINT fk_follow_to      FOREIGN KEY (to_id)   REFERENCES member (id),
    CONSTRAINT uk_follow_from_to UNIQUE (from_id, to_id),  -- [1]
    INDEX idx_follow_to_from (to_id, from_id)              -- [2]
) ENGINE=InnoDB;
```
**[1]** `(from_id, to_id)` 쌍에 `UNIQUE`를 설정해 같은 팔로우 관계가 한 번만 생기도록 했습니다.
- 팔로우·언팔로우할 때 관계가 이미 있는지 확인하는 쿼리(`from_id = ? AND to_id = ?`)와 팔로잉 목록 조회(`from_id = ?`)가 이 키를 사용합니다.
- 회원 대부분은 팬이고, 팬은 자신이 팔로우한 셀럽 목록을 자주 조회하므로 `from_id`를 앞에 두었습니다.

**[2]** `(to_id, from_id)` 인덱스는 팔로워 목록 조회와 **게시글 작성 알림의 Fan-out**에 사용됩니다.
- 셀럽이 게시글을 쓰면 `write-post` Consumer가 팔로워를 1,000명 단위 구간으로 나누고, `write-post-fanout` Consumer가 구간에 속한 팔로워를 다시 조회합니다. ([알림 발생 흐름](/docs/flow/flow.md))

```sql
-- 구간 경계값 조회 (FollowQueryRepository.findBoundaryFollowerId)
SELECT from_id FROM follow
WHERE to_id = ? AND from_id > ?
ORDER BY from_id
LIMIT 1 OFFSET 999;

-- 구간 팔로워 조회 (FollowQueryRepository.findFollowerIds)
SELECT from_id FROM follow
WHERE to_id = ? AND from_id > ? AND from_id <= ?
ORDER BY from_id;
```
- 두 쿼리 모두 `to_id` 동등 조건 + `from_id` 범위·정렬이고 조회하는 컬럼도 `from_id`뿐이라, **인덱스만 읽는 커버링 인덱스**로 처리됩니다. 경계값 조회의 `OFFSET 999`도 테이블이 아닌 인덱스 엔트리 1,000개만 건너뜁니다.
- `to_id` 단일 인덱스였다면 인덱스 순서가 `(to_id, id)`이므로, 셀럽의 팔로워 전체를 읽어 `from_id`로 정렬(filesort)한 뒤에야 경계값을 구할 수 있습니다.

<br>

**✅ 사용하는 쿼리**

| 기능 | 조건 | 인덱스 |
| :--- | :--- | :--- |
| 팔로우·언팔로우 시 존재 확인 | `from_id = ? AND to_id = ?` | `uk_follow_from_to` |
| 팔로잉 목록 | `from_id = ?` | `uk_follow_from_to` |
| 팔로워 목록 | `to_id = ?` | `idx_follow_to_from` |
| Fan-out 경계값·구간 조회 | `to_id = ? AND from_id 범위 ORDER BY from_id` | `idx_follow_to_from` (커버링) |

<br>

### ✏️ post

```sql
CREATE TABLE post (
    id         BIGINT       NOT NULL AUTO_INCREMENT,
    member_id  BIGINT       NOT NULL,
    content    VARCHAR(255) NOT NULL,
    is_deleted VARCHAR(1)   NOT NULL, -- [1]
    created_at DATETIME     NOT NULL,
    updated_at DATETIME     NOT NULL,

    PRIMARY KEY (id),
    CONSTRAINT fk_post_member FOREIGN KEY (member_id) REFERENCES member (id),
    INDEX idx_post_member_deleted_created (member_id, is_deleted, created_at DESC) -- [2]
) ENGINE=InnoDB;
```
**[1]** 게시글 삭제는 행을 지우지 않고 `is_deleted = 'Y'`로 바꾸는 **논리 삭제**입니다.
- 행을 실제로 지우면 `likes`의 FK(`fk_likes_post`) 때문에 좋아요를 먼저 모두 지워야 하고, 이미 발송된 알림의 `target_id`가 가리키는 게시글도 사라집니다.
- 게시글 상세·목록 조회와 좋아요 API는 `is_deleted = 'N'` 조건으로 삭제된 게시글을 제외합니다.

**[2]** 게시글 목록은 "특정 회원(`member_id`)의 삭제되지 않은(`is_deleted`) 게시글을 최신순(`created_at DESC`)"으로 조회합니다.
- 동등 조건 두 개를 앞에, 정렬 컬럼을 마지막에 두어 **정렬까지 인덱스 순서로 처리**합니다. (filesort 없음)

<br>

**✅ 사용하는 쿼리**

| 기능 | 조건 | 인덱스 |
| :--- | :--- | :--- |
| 회원의 게시글 목록 | `member_id = ? AND is_deleted = 'N' ORDER BY created_at DESC` | `idx_post_member_deleted_created` |
| 게시글 단건·상세 | `id = ? AND is_deleted = 'N'` | PK |
| 상세의 좋아요 수·좋아요 여부 | `likes.post_id = ?` | `uk_likes_post_member` (`likes` 테이블) |

<br>

### ✏️ likes

```sql
CREATE TABLE likes (  -- [1]
    id         BIGINT      NOT NULL AUTO_INCREMENT,
    post_id    BIGINT      NOT NULL,
    member_id  BIGINT      NOT NULL,
    created_at DATETIME    NOT NULL,

    PRIMARY KEY (id),
    CONSTRAINT fk_likes_post        FOREIGN KEY (post_id)   REFERENCES post (id),
    CONSTRAINT fk_likes_member      FOREIGN KEY (member_id) REFERENCES member (id),
    CONSTRAINT uk_likes_post_member UNIQUE (post_id, member_id),               -- [2]
    INDEX idx_likes_member_created_post (member_id, created_at DESC, post_id)  -- [3]
) ENGINE=InnoDB;
```
**[1]** `LIKE`는 SQL 예약어이므로 테이블 이름을 `likes`로 정했습니다. (엔티티는 `Like`, `@Table(name = "likes")`)

**[2]** `(post_id, member_id)` 쌍에 `UNIQUE`를 설정해 한 회원이 한 게시글에 좋아요를 한 번만 누를 수 있도록 했습니다.
- 좋아요·좋아요 취소 시 존재 확인(`post_id = ? AND member_id = ?`)에 사용됩니다.
- 게시글 상세 조회는 `likes`를 `post_id`로 조인해 **좋아요 수**(`COUNT`)와 **내가 눌렀는지**(`MAX(member_id = ?)`)를 함께 구합니다. 보조 인덱스에는 PK(`id`)가 함께 저장되므로, 두 값 모두 이 인덱스만 읽어서 계산됩니다.

**[3]** "회원(`member_id`)이 최근(`created_at DESC`) 좋아요를 누른 게시글(`post_id`) 목록"을 위한 인덱스입니다. 조회 컬럼인 `post_id`까지 포함해 커버링 인덱스로 처리되도록 설계했습니다.

<br>

### ✏️ outbox_event

> 게시글 작성·좋아요·팔로우 이벤트를 Kafka로 보내기 전에, **비즈니스 데이터와 같은 트랜잭션으로 저장하는 아웃박스 테이블**입니다.
>
> 패턴 자체는 [알림 발생 흐름 - 트랜잭셔널 아웃박스 패턴](/docs/flow/flow.md#4-트랜잭셔널-아웃박스-패턴)에 정리했고, 여기서는 테이블 설계만 다룹니다.

```sql
CREATE TABLE outbox_event (
    id            BIGINT       NOT NULL AUTO_INCREMENT,
    event_id      CHAR(36)     NOT NULL,  -- [1]
    event_type    VARCHAR(20)  NOT NULL,  -- [2]
    aggregate_id  BIGINT       NOT NULL,  -- [2]
    partition_key VARCHAR(100) NOT NULL,  -- [3]
    payload       TEXT         NOT NULL,  -- [4]
    status        VARCHAR(20)  NOT NULL,  -- [5]
    published_at  DATETIME,               -- [5]
    retry_count   INT          NOT NULL DEFAULT 0,  -- [6]
    retry_at      DATETIME     NOT NULL,            -- [6]
    last_error    VARCHAR(255),                     -- [6]
    created_at    DATETIME     NOT NULL,
    updated_at    DATETIME     NOT NULL,

    PRIMARY KEY (id),
    CONSTRAINT uk_outbox_event UNIQUE (event_id),
    INDEX idx_outbox_status_craeted (status, created_at) -- [7]
) ENGINE=InnoDB;
```
**[1]** `event_id`는 이벤트 객체를 만들 때 발급하는 UUID(36자 고정)라 `CHAR(36)`입니다. Consumer에서 **멱등키**로 사용하며, `UNIQUE`로 같은 이벤트가 두 번 저장되지 않도록 했습니다.

**[2]** `aggregate_id`는 이벤트 타입에 따라 가리키는 테이블이 다릅니다.

| `event_type` | `aggregate_id` | `partition_key` |
| :--- | :--- | :--- |
| `WRITE_POST` | `post.id` | `postId` |
| `LIKE_POST` | `likes.id` | `postId:actorId` |
| `FOLLOW_MEMBER` | `follow.id` | `toId:fromId` |

- 한 컬럼이 여러 테이블을 가리키므로 FK를 걸 수 없습니다.
- 좋아요·팔로우를 취소하면 `likes`, `follow` 행이 삭제됩니다. FK가 있었다면 아웃박스에 남은 이벤트 때문에 취소가 막힙니다.

**[3]** Kafka 파티션 키를 저장 시점에 계산해 둡니다. Relay는 `payload`를 해석하지 않고 저장된 키와 본문을 그대로 전송합니다. ([파티션 키 선택 기준](/docs/flow/flow.md#6-파티션-키-선택-기준))

**[4]** 이벤트 JSON 전체입니다. 재발행할 때도 이 값을 그대로 보내므로 `event_id`가 바뀌지 않습니다.

**[5]** `PENDING` → `PUBLISHED` / `FAILED`로 바뀝니다. `published_at`은 발행 전까지 값이 없으므로 NULL을 허용합니다.

**[6]** 발행에 실패하면 `retry_count`를 늘리고 지수 백오프(2ⁿ초, 최대 300초)로 다음 재시도 시각(`retry_at`)을 기록합니다. 5회 실패하면 `FAILED`가 되고, `last_error`에 원인을 255자까지 남깁니다. (실패 전까지는 NULL)

**[7]** Relay Fallback과 Cleanup이 모두 `status` + `created_at`으로 조회합니다.

```sql
-- Relay Fallback (3초마다, 최대 100건)
SELECT * FROM outbox_event
WHERE status = 'PENDING' AND retry_at <= ?
ORDER BY created_at ASC, id ASC
LIMIT 100
FOR UPDATE SKIP LOCKED;

-- Cleanup (30초마다, 6시간 지난 PUBLISHED를 최대 5,000건씩)
DELETE FROM outbox_event
WHERE status = 'PUBLISHED' AND created_at < ?
ORDER BY created_at ASC
LIMIT 5000;
```
- InnoDB 보조 인덱스에는 PK가 뒤에 붙으므로 실제 인덱스 순서는 `(status, created_at, id)`입니다. 그래서 `ORDER BY created_at, id`도 정렬 없이 인덱스 순서대로 읽습니다.
- `retry_at`은 인덱스에 없어 읽은 행에서 걸러냅니다. 대부분의 이벤트는 커밋 직후 즉시 발행으로 `PUBLISHED`가 되므로, 폴링 시점의 `PENDING` 행은 많지 않습니다.
- `FOR UPDATE SKIP LOCKED`로, 서버를 여러 대 띄워도 같은 이벤트를 두 Relay가 동시에 가져가지 않습니다.
- `PUBLISHED`는 6시간 뒤 삭제되어 테이블이 계속 커지지 않습니다. `FAILED`는 원인 확인을 위해 남겨둡니다.

<br>

## 3. 알림 DB

### ✏️ notification

> 게시글 한 건이 작성되면 팔로워 수만큼 알림이 생기므로, 데이터가 가장 빠르게 쌓이는 테이블입니다.
>
> 그래서 **월 단위 파티셔닝**([알림 테이블 파티셔닝](/docs/issues/issue5-0.md))과 **수신자 기준 샤딩**([알림 DB 샤딩](/docs/issues/issue6-0.md))을 함께 적용했습니다.

```sql
CREATE TABLE notification (
    id          BIGINT      NOT NULL,  -- [1]
    event_id    CHAR(36)    NOT NULL,  -- [2]
    receiver_id BIGINT      NOT NULL,  -- [3]
    actor_id    BIGINT      NOT NULL,  -- [3]
    type        VARCHAR(20) NOT NULL,  -- [4]
    target_id   BIGINT      NOT NULL,  -- [4]
    is_read     VARCHAR(1)  NOT NULL,  -- [5]
    created_at  DATETIME    NOT NULL,

    -- [6]
    PRIMARY KEY (id, created_at),

    -- [7]
    CONSTRAINT uk_notification_event_receiver UNIQUE (event_id, receiver_id, created_at),

    -- [8]
    INDEX idx_notification_receiver_created (receiver_id, created_at DESC)
) ENGINE=InnoDB
PARTITION BY RANGE (TO_DAYS(created_at)) (  -- [9]
    PARTITION p202609 VALUES LESS THAN (TO_DAYS('2026-10-01')),
    ...
    PARTITION p202703 VALUES LESS THAN (TO_DAYS('2027-04-01')),
    PARTITION pmax    VALUES LESS THAN MAXVALUE
);
```
**[1]** `AUTO_INCREMENT` 대신 애플리케이션에서 생성하는 **Snowflake ID**(시간 41비트 + 노드 10비트 + 시퀀스 12비트)를 사용합니다. ([Snowflake ID 키 생성기 적용](/docs/issues/issue6-1.md))
- 샤드마다 `AUTO_INCREMENT`를 쓰면 샤드끼리 같은 id가 생깁니다. Snowflake ID는 전역에서 유일하므로, 두 샤드의 알림을 하나의 아카이브 테이블로 옮겨도 id가 겹치지 않습니다.
- PK가 `(id, created_at)` 복합 키라 JPA의 `@GeneratedValue`를 사용할 수 없는 제약도 있었습니다. ([복합 키와 @GeneratedValue](/docs/issues/issue5-1.md))
- INSERT 전에 id를 알 수 있습니다. Fan-out 저장(`INSERT ... ON DUPLICATE KEY UPDATE id = id`) 후 다시 조회한 알림 중 **이번에 만든 id와 같은 것만** 새로 저장된 알림으로 판단해 전송합니다.
- 시간 순으로 증가하므로, 아카이브 배치가 `id` 순으로 페이징하면 생성 순서대로 읽게 됩니다.

**[2]** 아웃박스에서 발급한 이벤트 UUID입니다. 같은 이벤트로 같은 수신자에게 알림이 두 번 저장되지 않도록 유니크 키(**[7]**)에 사용합니다.

**[3]** 회원 id지만 `member` 테이블이 기본 DB에 있어 **FK를 걸 수 없습니다.** ([알림 엔티티의 연관관계 문제](/docs/issues/issue6-2.md))
- 알림 목록을 조회할 때 actor 닉네임은 기본 DB에서 `id IN (...)`으로 한 번에 조회해 합칩니다. (`MemberRepository.findByIdIn`)
- `receiver_id`는 **샤드 키**입니다. 알림은 항상 "내 알림"으로 조회되므로, 수신자 기준으로 나누면 한 사용자의 알림 조회가 샤드 하나에서 끝납니다.

**[4]** `target_id`는 알림 종류(`type`)에 따라 다른 대상을 가리킵니다. 대상이 여러 테이블이고 DB도 다르므로 FK가 없습니다.

| `type` | `target_id` |
| :--- | :--- |
| `WRITE_POST` | 작성된 게시글 id |
| `LIKE_POST` | 좋아요가 눌린 게시글 id |
| `FOLLOW_MEMBER` | 팔로우 id |

**[5]** 읽음 처리(`PATCH /api/notifications/{notificationId}`)로 바뀌는 값입니다.

**[6]** MySQL은 파티션 테이블의 **모든 유니크 키(PK 포함)에 파티션 키가 포함**되어야 합니다. `id`만으로도 유일하지만 `created_at`을 PK에 함께 넣은 이유입니다.

**[7]** "한 이벤트로 한 수신자에게 가는 알림은 1건"을 DB에서 보장하기 위한 키입니다.
- 좋아요·팔로우 Consumer는 이 키 이름(`Notification.UK_EVENT_RECEIVER`)으로 중복 예외를 구분하고, 게시글 Fan-out은 `ON DUPLICATE KEY UPDATE`로 중복을 무시합니다.
- Fan-out 저장 후 `event_id = ? AND receiver_id IN (...)`으로 방금 저장한 알림을 다시 조회할 때도 이 키의 앞 두 컬럼을 사용합니다.
- 다만 **[6]** 과 같은 이유로 `created_at`이 포함되어 있고, `created_at`은 저장 시각이라 재처리할 때마다 값이 달라집니다. 그래서 **현재는 이 키가 중복을 막지 못합니다.** ([한계와 개선 방향](#4-한계와-개선-방향))

**[8]** 알림 목록은 "내(`receiver_id`) 최근 30일(`created_at`) 알림을 최신순"으로 조회합니다.

```sql
SELECT * FROM notification
WHERE receiver_id = ?
  AND created_at <= NOW()
  AND created_at >= ?  -- 29일 전 00:00
ORDER BY created_at DESC
LIMIT ? OFFSET ?;
```
- 동등 조건(`receiver_id`) + 범위(`created_at`) + 정렬(`created_at DESC`)을 인덱스 하나로 처리합니다.
- 파티셔닝만 적용했을 때 `1,281ms`였던 최근 30일 조회가 인덱스 추가 후 `16ms`로 줄었습니다. ([알림 테이블 파티셔닝](/docs/issues/issue5-0.md))

**[9]** `created_at` 기준의 월 단위 RANGE 파티션입니다.
- 조회 범위가 최근 30일이라 **최대 2개 파티션**만 읽습니다. (파티션 프루닝)
- 오래된 알림은 `DELETE` 대신 `DROP PARTITION`으로 지웁니다. 100만 건 기준 `22,469ms` → `46ms`였습니다.
- 사용자에게 보이지 않는 알림은 매월 3일 04:00에 배치(`server-batch`)가 **지지난달까지의 데이터**를 아카이브 DB(`celfeed_batch.notification`)로 옮깁니다. ([대량의 알림 데이터 이관](/docs/issues/issue5-2.md))
- `pmax`는 정의한 범위를 넘는 데이터도 INSERT 오류 없이 저장되도록 둔 파티션입니다.

<br>

**✅ 사용하는 쿼리**

| 기능 | 조건 | 인덱스 |
| :--- | :--- | :--- |
| 알림 목록 | `receiver_id = ? AND created_at 범위 ORDER BY created_at DESC` | `idx_notification_receiver_created` + 파티션 프루닝 |
| 알림 읽음·삭제 | `id = ?` | PK의 첫 컬럼 (`created_at` 조건이 없어 프루닝 없이 파티션마다 PK로 찾음) |
| Fan-out 저장 결과 조회 | `event_id = ? AND receiver_id IN (...)` | `uk_notification_event_receiver` |
| 아카이브 이관 | `created_at < ? ORDER BY id` | 파티션 프루닝 + PK |

- 아카이브 테이블은 같은 컬럼에 파티션과 유니크 키 없이 PK `(id)`와 `(receiver_id, created_at DESC)` 인덱스만 둡니다.

<br>

## 4. 한계와 개선 방향

### ✏️ 알림 유니크 키가 중복 저장을 막지 못함

- 파티션 제약 때문에 유니크 키에 `created_at`(저장 시각)이 들어가 있어, 같은 이벤트를 다시 처리하면 다른 행으로 판단됩니다.
- 원인과 재현 테스트, 개선 방향은 [알림 발생 흐름 - 한계와 개선 방향](/docs/flow/flow.md#13-한계와-개선-방향)에 정리했습니다.

<br>

### ✏️ 파티션 추가·삭제가 자동화되어 있지 않음

- 파티션은 `p202609` ~ `p202703`까지 고정되어 있고, 파티션을 추가하거나 지우는 코드는 없습니다.
- 2027년 4월 이후의 알림은 모두 `pmax`에 쌓여 파티션 프루닝과 `DROP PARTITION`의 이점이 사라집니다.
- 이관 배치가 끝난 뒤 이관한 파티션을 `DROP`하고, `REORGANIZE PARTITION pmax`로 다음 달 파티션을 미리 만드는 작업이 필요합니다.

<br>

### ✏️ 샤드를 늘리면 기존 알림을 재배치해야 함

- 알림 DB는 `receiver_id % mod`로 샤드를 정하는 **모듈러 샤딩**이고, `mod`는 알림 DB 수(현재 `2`)와 같습니다.
    - 같은 연산을 `DataSourceRouter`(조회·저장 라우팅)와 `WritePostFanoutListener`(Fan-out 저장 시 샤드별 분류)가 사용합니다.
    - `mod` 값은 `server-consumer`, `server-notification`, `server-batch`의 `application.yaml`(`celfeed.sharding.notification.mod`)에 각각 설정되어 있습니다.
- 알림 DB를 하나 더 추가해 `mod`를 `2` → `3`으로 바꾸면, `receiver_id % 2`와 `receiver_id % 3`이 같은 회원만 샤드가 유지됩니다.

| `receiver_id` | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `% 2` (현재) | 1 | 0 | 1 | 0 | 1 | 0 |
| `% 3` (증설 후) | 1 | 2 | 0 | 1 | 2 | 0 |
| 이동 여부 | 유지 | **이동** | **이동** | **이동** | **이동** | 유지 |

- 6명 중 4명, 즉 **회원의 약 2/3가 다른 샤드로 배정**됩니다. 알림을 옮기기 전에 `mod`만 바꾸면, 이 회원들의 알림 조회는 빈 결과를 반환합니다.
- 재배치하려면 이동 대상 알림을 새 샤드로 복사하고, 모든 서버의 `mod`를 함께 바꾼 뒤, 원래 샤드에서 삭제해야 합니다. 그동안에도 알림이 계속 저장되므로, 쓰기를 잠시 멈추거나 양쪽에 함께 쓰는 전환 절차가 필요합니다.
- 다만 사용자에게는 최근 30일 알림만 보여주고 오래된 알림은 아카이브 DB로 이관하므로, 실제로 옮길 데이터는 최근 약 두 달 치로 제한됩니다.

**개선 방향**
- 샤드를 **2배씩**(2 → 4) 늘리면, 각 샤드의 알림은 제자리에 남거나 정해진 새 샤드 하나로만 이동합니다. (샤드 0 → 0 또는 2, 샤드 1 → 1 또는 3) 기존 샤드 DB를 통째로 복제한 뒤 각자 맞지 않는 절반을 지우는 방식으로 옮길 수 있습니다.
- 처음부터 물리 DB 수보다 많은 **논리 샤드**(예: `receiver_id % 64`)로 나누고, 논리 샤드와 물리 DB의 매핑을 설정으로 관리하는 방법도 있습니다. 증설할 때는 일부 논리 샤드만 통째로 새 DB로 옮기고 매핑을 바꾸면 되며, `receiver_id`를 다시 계산할 필요가 없습니다.

<br>

### ✏️ 셀럽 검색의 `role` 필터

- 셀럽 검색은 `uk_member_nickname`으로 닉네임 범위를 읽은 뒤, `role`은 행마다 테이블에서 확인합니다. 회원 대부분이 팬이므로 검색어에 걸리는 팬이 많을수록 읽고 버리는 행이 늘어납니다.
- `(role, nickname)` 인덱스를 추가하면 `role = 'CELEB'` 범위 안에서 닉네임 접두어 검색과 정렬을 함께 처리할 수 있습니다.

<br><br>

[뒤로가기](/README.md#3-erd)
