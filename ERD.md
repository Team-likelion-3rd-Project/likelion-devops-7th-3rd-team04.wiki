# ERD

> **기준:** 3차 목표 구조. 2차 대비 변경점을 표시했습니다. 🆕 신규 · ✏️ 변경 · 표시 없음 = 2차 그대로
> **근거:** 3차 저장소 `backend`의 TypeORM Entity 13개 + DynamoDB 2개(2차 최종 코드 `c6356bd`를 #34에서 이전), 「백엔드 메인 - 결제 분리 흐름」, TECHNICAL MEETING 2026-10-08(#14), 결제 API·DB 합의(2026-10-13)
> **컬럼 이름:** 2차 코드의 실제 이름 그대로 씁니다(일부 camelCase). 새로 만드는 테이블과 컬럼은 snake_case입니다.
> **관련 Issue:** #13 (LDP-11) · 작성 2026-10-08 · 현행화 #59 (2026-10-13) · V7·V8 반영 (2026-10-16) · 재고 규칙·마이그레이션 운영 규칙 보강 #139 (LDP-71, 2026-10-19) · 객실 구조 확정(객실 종류 `room_types` · 호실 `rooms` 분리, 이미지 경로 저장) #161 (LDP-82, 2026-10-19) · 예약 정책 반영(연장 연결, 대리 예약·직원 취소 기록, 결제 마감 규칙, 탈퇴 시 예약 처리) #162 (LDP-83, 2026-10-19) · 관리자 소속 지점·직급 V13 #359·#365 (LDP-176·178, 2026-10-29) · 지점별 공지 V14 #384 (LDP-188, 2026-10-29) · 소셜 로그인 연결 V15 #402 (LDP-194, 2026-11-02) · 내 예약·결제 목록 Index V17·결제 V5 (LDP-241, 2026-11-06)
> **🆕 객실 구조 (LDP-82):** 아래 그림과 표는 확정된 **목표 이름**(`room_types`, `rooms`, `room_type_id`)으로 적었습니다. 실제 DB는 아직 V8 기준(`rooms` = 객실 종류)이고, 이름 변경·호실 테이블·이미지 경로, 그리고 LDP-83의 예약 칸 추가는 별도 이슈의 마이그레이션으로 반영합니다. 변경 전 → 후 대응은 「[객실 구조 이름 대응](#-객실-구조-이름-대응-ldp-82)」을 참고하세요.

## 목차
1. [설계 원칙](#설계-원칙)
2. [전체 구성](#전체-구성)
3. [메인 DB ERD](#메인-db-erd)
4. [결제 DB ERD](#결제-db-erd)
5. [DynamoDB · Valkey](#dynamodb--valkey)
6. [상태 모델](#상태-모델) (예약 · 결제 · 결제 시도 · 객실 재고)
7. [결제 흐름과 테이블](#결제-흐름과-테이블)
8. [테이블 정의](#테이블-정의)
9. [FK · Index](#fk--index)
10. [마이그레이션](#마이그레이션)
11. [2차 설계(ver4) → 구현 → 3차 변화](#2차-설계ver4--구현--3차-변화)
12. [결정 사항 · 확인 필요 · 후보](#결정-사항--확인-필요--후보)

---

## 설계 원칙

1. **FK는 같은 서비스가 가진 테이블끼리만 겁니다.**
   - 서비스 경계를 넘는 참조(`user_id`, `room_type_id`·`room_id`(예약 쪽), `reservation_id`(결제 쪽))는 FK 없이 정수 컬럼으로만 저장합니다.
   - 정합성은 gRPC/PrivateLink 호출 시 검증, 그리고 대사 배치로 지킵니다.
   - 이렇게 해야 결제 DB처럼 서비스별로 DB를 쪼개도 깨지지 않습니다.
2. **스냅샷:** 예약 시점의 값(`hotel_id`, `total_amount`, `facility_name`)은 복사해서 저장합니다. 원본이 바뀌어도 지난 예약은 바뀌지 않습니다.
3. **자격증명과 프로필 분리:** 비밀번호 해시는 auth-service(`credentials`, `admin_credentials`), 이름·이메일은 user-service(`users`, `admins`)가 가집니다.
4. **상태는 조건부 UPDATE로만 바꿉니다.** 예: `WHERE status IN (...)`. 웹훅, 이벤트, 대사 배치가 같은 건을 동시에 처리해도 한 번만 반영됩니다.
5. **멱등성은 DB의 UNIQUE 제약으로 보장합니다.** 멱등 키, `event_id`, `pg_event_key`에 UNIQUE를 겁니다. 같은 요청이나 메시지가 두 번 와도 결과는 한 번만 생깁니다.

## 전체 구성

```mermaid
flowchart LR
  subgraph MAIN["메인 DB (MariaDB · hotel_service)"]
    U["user-service<br/>users · deleted_user · admins"]
    A["auth-service<br/>credentials · admin_credentials<br/>🆕 social_accounts"]
    H["hotel-service<br/>hotels · ✏️ room_types · 🆕 rooms(호실)<br/>room_images · facilities · room_availabilities"]
    B["booking-service<br/>reservations · reservation_facilities<br/>🆕 payment_attempts · 🆕 payment_result_inbox"]
  end
  subgraph PAY["결제 DB (온프레미스: 메인 DB VM에 별도 DB / AWS: 별도 RDS)"]
    P["payment-service<br/>✏️ payments · 🆕 payment_outbox<br/>🆕 pg_webhook_inbox"]
  end
  subgraph NOSQL["DynamoDB"]
    C["chat-bot-service<br/>ChatSessions · ChatMessages"]
  end
  R[("Valkey<br/>Refresh Token · 🆕 조회 캐시")]
  Q[["결제결과 큐<br/>SQS FIFO"]]
  W[["웹훅 큐<br/>SQS Standard"]]
  T(("토스"))

  B -- "결제·환불 요청<br/>PrivateLink (단방향)" --> P
  P -- "결과 이벤트 (Outbox)" --> Q
  Q -- "polling" --> B
  P -- "승인·취소·조회 API" --> T
  T -- "웹훅 → WAF → API GW → Lambda" --> W
  W -- "polling" --> P
  A --- R
```

- **메인 → 결제 요청**은 PrivateLink를 통한 **단방향** 동기 호출입니다.
- **결과(승인·실패·환불)**는 **SQS로만** 메인에 돌아옵니다.
- 예약 상태(`reservations.status`)는 **결과 이벤트 경로로만** 바뀝니다.

## 메인 DB ERD

**선 표시:** 실선 = FK · 점선 = 참조만 (FK 없음)

```mermaid
erDiagram
  users {
    int id PK
    varchar email UK
    varchar name
    varchar phone_number
    enum role "USER"
    enum status "ACTIVE / INACTIVE"
    datetime createdAt
    datetime updatedAt
  }
  deleted_user {
    int id PK
    int original_id "탈퇴 전 users.id"
    varchar email
    varchar name
    varchar phone_number
    enum role
    enum status
    datetime original_created_at
    datetime original_updated_at
    datetime deleted_at
  }
  admins {
    int id PK
    varchar email UK
    varchar name
    varchar department "NULL 가능"
    varchar position "NULL 가능"
    int hotelId "🆕 V13 소속 지점, hotels 참조, FK 없음, 본사는 NULL"
    enum adminRole "🆕 V13 SUPER·MANAGER·STAFF"
    datetime createdAt
    datetime updatedAt
  }
  credentials {
    int id PK
    int userId UK "users.id 참조"
    varchar passwordHash
    datetime createdAt
    datetime updatedAt
  }
  admin_credentials {
    int id PK
    int adminId UK "admins.id 참조"
    varchar passwordHash
    datetime createdAt
    datetime updatedAt
  }
  social_accounts {
    int id PK
    int userId "🆕 V15 users.id 참조"
    varchar provider "KAKAO"
    varchar providerUserId "카카오 회원번호"
    varchar email "가입 당시 카카오 이메일 (기록용)"
    datetime createdAt
  }
  notices {
    int notice_id PK "🆕 V12 LDP-147"
    varchar title "200자"
    text body "일반 텍스트"
    enum category "NOTICE / EVENT / MAINTENANCE"
    int hotel_id FK "🆕 V14 대상 지점, NULL = 전체 공지"
    tinyint is_pinned "중요 고정"
    int created_by_admin_id "admins 참조, FK 없음, seed는 NULL"
    datetime created_at
    datetime updated_at
  }
  hotels {
    int hotelId PK
    varchar name
    varchar address
    varchar phone_number
    text description "NULL 가능"
    datetime createdAt
    datetime updatedAt
  }
  room_types {
    int room_type_id PK "✏️ LDP-82 (기존 rooms.roomId)"
    int hotel_id FK
    varchar name "디럭스 더블룸 등"
    int capacity
    int total_count "보유 수량 = ACTIVE 호실 수, CHECK >= 0"
    text description "NULL 가능"
    datetime createdAt
    datetime updatedAt
  }
  rooms {
    int room_id PK "🆕 LDP-82 실제 호실"
    int room_type_id FK
    int hotel_id "방 번호 중복 검사용"
    varchar room_number "101"
    int floor "NULL 가능"
    enum status "ACTIVE / OUT_OF_SERVICE"
    datetime createdAt
    datetime updatedAt
  }
  room_images {
    int imageId PK
    int room_type_id FK "✏️ LDP-82 (기존 room_id)"
    varchar mime_type
    varchar object_key "🆕 LDP-82 저장소 경로 (기존 image_base64 삭제)"
    int sort_order "0 = 대표 사진"
    datetime createdAt
  }
  facilities {
    int facilityId PK
    int hotel_id FK
    varchar name
    int price "1인 1회"
    datetime createdAt
    datetime updatedAt
  }
  room_availabilities {
    int room_type_id PK, FK "✏️ LDP-82 (기존 room_id)"
    date date PK
    int price
    boolean is_available "✏️ V8 관리자 판매 중지 전용 (1 = 판매 중)"
    int booked_count "🆕 V8 예약된 수, 기본 0, CHECK >= 0"
  }
  reservations {
    int reservationId PK
    int user_id "users.id 참조"
    int room_type_id "✏️ LDP-82 예약한 객실 종류, room_types 참조"
    int room_id "🆕 LDP-82 배정된 호실, NULL = 배정 전, rooms 참조"
    int hotel_id "스냅샷, NULL 가능"
    date check_in_date
    date check_out_date
    int guest_count
    int total_amount "스냅샷"
    enum status "✏️ PAYMENT_FAILED, EXPIRED 추가"
    datetime payment_due_at "✏️ LDP-83 결제 마감 (아래 규칙), NULL 가능"
    int linked_reservation_id FK "🆕 LDP-83 연장 예약이면 원래 예약, NULL 가능"
    int created_by_admin_id "🆕 LDP-83 대리 예약 직원, admins 참조, NULL = 회원 본인"
    varchar created_by_admin_name "🆕 LDP-83 직원 이름 스냅샷, NULL 가능"
    int cancelled_by_admin_id "🆕 LDP-83 취소한 직원, admins 참조, NULL 가능"
    varchar cancel_reason "🆕 LDP-83 직원 취소 사유, NULL 가능"
    varchar idempotency_key "🆕 V16 예약 생성 멱등 키, NULL 가능"
    datetime createdAt
    datetime updatedAt
  }
  reservation_facilities {
    int reservationFacilityId PK
    int reservation_id FK
    int facility_id "facilities.facilityId 참조"
    varchar facility_name "스냅샷"
    int guest_count
    int total_amount "스냅샷"
    datetime createdAt
    datetime updatedAt
  }
  payment_attempts {
    bigint attempt_id PK "🆕"
    int reservation_id FK
    char idempotency_key UK "UUID, PrivateLink 헤더"
    varchar pg_order_id UK "시도별 토스 주문번호"
    int amount "브라우저 금액과 비교"
    enum status "REQUESTED / SUCCEEDED / FAILED"
    varchar failure_reason "NULL 가능"
    datetime confirm_requested_at "🆕 V7 승인 요청 시각, NULL 가능"
    datetime createdAt
    datetime updatedAt
  }
  payment_result_inbox {
    bigint inbox_id PK "🆕"
    char event_id UK "결제 outbox의 event_id"
    enum event_type "PAYMENT_APPROVED 등 4종"
    int reservation_id FK
    bigint attempt_id FK "NULL 가능, 환불 이벤트는 없음"
    int payment_id "결제 DB, FK 없음"
    json payload "SQS 메시지 원본"
    datetime received_at
    datetime processed_at "NULL = 미처리"
  }
  pending_refunds {
    int reservation_id PK, FK "🆕 V11 예약당 1줄"
    varchar reason "CANCELLED / APPROVED_AFTER_CLOSE"
    int attempts "결제 서비스 호출 실패 횟수"
    datetime next_attempt_at "다음 요청 시각 (lease로도 씀)"
    varchar last_error "NULL 가능"
    datetime completed_at "결제 서비스가 받음, NULL = 아직"
    datetime created_at
    datetime updated_at
  }

  hotels ||--o{ room_types : "RESTRICT"
  room_types ||--o{ rooms : "RESTRICT"
  hotels ||--o{ facilities : "RESTRICT"
  room_types ||--o{ room_images : "CASCADE"
  room_types ||--o{ room_availabilities : "CASCADE"
  reservations ||--o{ reservation_facilities : "RESTRICT"
  reservations |o--o{ reservations : "연장 (RESTRICT)"
  reservations ||--o{ payment_attempts : "RESTRICT"
  reservations ||--o{ payment_result_inbox : "RESTRICT"
  payment_attempts |o--o{ payment_result_inbox : "RESTRICT"
  reservations ||--o| pending_refunds : "RESTRICT"
  hotels |o--o{ notices : "RESTRICT (지점 공지)"

  users ||..o| credentials : "참조"
  users ||..o{ social_accounts : "참조 (🆕 V15 소셜 로그인)"
  admins ||..o| admin_credentials : "참조"
  users ||..o{ reservations : "참조"
  admins |o..o{ reservations : "참조 (대리 예약·직원 취소)"
  room_types ||..o{ reservations : "참조 (예약한 종류)"
  rooms |o..o{ reservations : "참조 (배정된 호실)"
  facilities ||..o{ reservation_facilities : "참조"
  users ||..o| deleted_user : "탈퇴 시 복사"
  admins |o..o{ notices : "참조 (작성 직원)"
  hotels |o..o{ admins : "참조 (소속 지점, 본사는 NULL)"
```

### 🆕 객실 구조 이름 대응 (LDP-82)

LDP-62(V8)부터 `rooms` 한 줄은 실제 방이 아니라 **객실 종류**인데 이름은 그대로라서, 호실(실제 방)을 추가하면 "room"이 두 가지 뜻으로 섞입니다. 그래서 **객실 종류 = `room_type`, 실제 방 = `room`**으로 이름을 나눕니다.

| 변경 전 (V8 기준 실제 DB) | 변경 후 (확정) | 의미 |
|---|---|---|
| `rooms` (`roomId`) | ✏️ `room_types` (`room_type_id`) | 객실 종류 (디럭스 더블룸 등) + 보유 수량 |
| - | 🆕 `rooms` (`room_id`) | 실제 호실 (101호 등) |
| `reservations.room_id` | ✏️ `reservations.room_type_id` | 예약한 객실 종류 |
| - | 🆕 `reservations.room_id` | 배정된 호실 (직원이 나중에 배정, 배정 전 NULL) |
| `room_images.room_id` | ✏️ `room_images.room_type_id` | 사진은 객실 종류 기준 |
| `room_images.image_base64` | ✏️ `room_images.object_key` | 이미지 파일은 저장소(dev MinIO · prod S3)에 두고 경로(`room-types/{room_type_id}/{uuid}.{ext}`)만 저장. 올리기는 hotel-service가 발급한 Presigned URL (LDP-88). 🆕 보기는 고정 URL `<IMAGE_BASE_URL>/<object_key>` — 운영은 CloudFront(버킷은 비공개), 온프레미스·로컬은 MinIO `room-types/*` 읽기 공개. `IMAGE_BASE_URL`이 없으면 Presigned URL(1시간) (LDP-224) |
| `room_availabilities.room_id` | ✏️ `room_availabilities.room_type_id` | 날짜별 재고는 객실 종류 기준 |
| `rooms.total_count` (직접 입력) | `room_types.total_count` (**ACTIVE 호실 수**) | 호실을 추가·점검·삭제할 때 같이 갱신. 직접 입력하지 않음 |

**확정된 규칙**
- 예약할 때는 **객실 종류의 재고만** 차감합니다(LDP-62 그대로). 호실은 **자동 배정하지 않고** 직원이 나중에 배정·변경합니다.
- 같은 호실·겹치는 기간에 두 예약을 배정할 수 없습니다.
- 호실 점검(`OUT_OF_SERVICE`)은 방 단위, 날짜별 판매 중지(`room_availabilities.is_available`)는 객실 종류 단위로 따로 둡니다.
- 호실을 점검·삭제해서 `total_count`가 줄 때, 오늘 이후 어느 날이든 `booked_count`가 새 값보다 크면 거절합니다(오버부킹 방지).
- `reservations.room_id`는 서비스 경계(호실 = hotel-service, 예약 = booking-service)라 FK 없이 번호만 저장합니다.

## 결제 DB ERD

결제 DB는 메인 DB와 물리적으로 분리됩니다. `reservation_id`와 `user_id`는 **메인 DB 값을 담은 정수 컬럼**이고, FK가 없습니다.

```mermaid
erDiagram
  payments {
    int paymentId PK
    int reservation_id "메인 DB 참조, FK 없음"
    int user_id "메인 DB 참조, FK 없음"
    char idempotency_key UK "🆕 메인이 보낸 멱등 키"
    varchar pg_order_id "🆕 토스 주문번호"
    enum provider "🆕 MOCK / TOSS"
    varchar payment_key UK "✏️ 토스 paymentKey, 승인 전 NULL"
    varchar approval_number "NULL 가능"
    int amount
    varchar payment_method
    enum status "✏️ 대문자 9종 (🆕 V4 수동 처리 2종)"
    int approved_reservation_id UK "🆕 생성 컬럼, uk_approved_reservation"
    char refund_idempotency_key UK "🆕 NULL 가능"
    json raw_response "🆕 PG 응답 원본"
    int reconcile_attempts "🆕 V4 대사 배치 조회 횟수"
    datetime next_reconcile_at "🆕 V4 대사 배치 다음 조회 시각, NULL 가능"
    datetime paid_at "승인 시각 (기존 이름 유지)"
    datetime refunded_at "🆕 NULL 가능"
    datetime createdAt
    datetime updatedAt
  }
  payment_outbox {
    char event_id PK "🆕 UUID, SQS 중복 제거 ID"
    varchar event_type "PAYMENT_APPROVED 등 4종"
    int reservation_id "FIFO 그룹 ID"
    int payment_id FK
    json payload
    datetime created_at
    datetime published_at "NULL = 미발행"
    datetime locked_until "🆕 V4 발행기 lease, NULL 가능"
  }
  pg_webhook_inbox {
    bigint inbox_id PK "🆕"
    varchar pg_event_key UK "toss:{paymentKey}:{status}"
    varchar event_type
    json headers
    json body "원본 본문"
    datetime received_at
    datetime processed_at "NULL = 미처리"
  }
  payments ||--o{ payment_outbox : "RESTRICT"
```

`pg_webhook_inbox`에는 FK가 없습니다. 우리 DB에 없는 결제에 대한 웹훅(가짜 웹훅 포함)도 일단 기록한 뒤, 토스 조회로 재확인해서 처리하기 때문입니다.

🆕 토스 웹훅 처리 흐름 (LDP-208 #439 · LDP-209 #443)
- **저장:** payment-service가 웹훅 큐를 polling → `eventType = PAYMENT_STATUS_CHANGED`만 원본 그대로 저장합니다. `paymentKey`나 `status`가 없으면 저장하지 않고 실패 처리 → DLQ로 보냅니다.
- **중복 판별 키:** `pg_event_key = toss:{paymentKey}:{status}`. 토스의 전송 ID(`tosspayments-webhook-transmission-id`)는 재전송마다 바뀌어 중복 판별에 쓰지 않습니다. 같은 키가 다시 오면 UNIQUE 충돌로 무시합니다.
- **처리:** 결제 대사 배치가 `processed_at IS NULL`인 행을 읽어 **토스 조회 API로 재확인**한 뒤 결제 상태에 반영하고 `processed_at`을 기록합니다. 웹훅 본문은 위조될 수 있어 판단에 쓰지 않습니다.
- **포기:** 24시간 안에 처리하지 못한 웹훅은 알람을 남기고 처리 완료로 표시합니다 → PG 콘솔에서 직접 확인합니다.
- **경로:** AWS는 API Gateway → Lambda → SQS Standard, 온프레미스는 Tailscale Funnel → Lambda 대체 컨테이너 → ElasticMQ (#454). 테이블과 처리 코드는 같습니다.

## DynamoDB · Valkey

> 2차의 Redis(ElastiCache)는 3차에서 **Valkey**로 바뀝니다(온프레미스 DB 노드 `valkey/valkey`, AWS는 Valkey Primary·Replica — 아키텍처 그림 기준). Redis와 프로토콜이 호환되어 앱의 Redis 클라이언트·키 구조는 그대로입니다.

| 저장소 | 테이블 / 키 | 구조 |
|---|---|---|
| DynamoDB | `ChatSessions` | PK `sessionId`, GSI `userId-index`(회원별 세션 조회), `createdAt`·`updatedAt`(ISO 문자열) |
| DynamoDB | `ChatMessages` | PK `sessionId`, SK `messageId` = `{createdAt}#{UUID}`(시간순 정렬), `role`(USER / ASSISTANT), `content` |
| Valkey | `refresh:{user\|admin}:{id}` | Refresh Token |
| Valkey | `refresh:issuedAt:{type}:{id}` | Refresh Token 발급 시각 |
| Valkey | `refresh:grace:{type}:{id}` | 토큰 교체 직후의 유예 토큰 |
| Valkey | 🆕 `social:state:{state}` | 카카오 로그인 요청 확인값 → 돌아올 주소. 10분, 한 번 쓰면 삭제 (LDP-194) |
| Valkey | 🆕 `social:signup:{token}` | 처음 온 카카오 회원의 가입 대기 정보(provider·회원번호·이메일). 10분, 가입하면 삭제 (LDP-194) |
| Valkey | 🆕 `throttle:{이름:키}` | api-gateway 요청 제한 횟수. gateway가 여러 개여도 같은 한도로 셈 (LDP-187) |
| Valkey | 🆕 `cache:hotel-service:v1:*` | hotel-service 조회 캐시 (아래 표, LDP-224) |

### 🆕 hotel-service 조회 캐시 (LDP-224, PR #472)

자주 읽고 드물게 바뀌는 데이터를 Valkey에 저장해 DB 조회를 줄입니다. 먼저 캐시를 읽고, 없으면 DB에서 읽어 저장합니다(cache-aside). 키 앞에는 `cache:hotel-service:v1:`가 붙습니다.

| 키 | 내용 | 지우는 시점 |
|---|---|---|
| `hotels`, `hotel:{id}` | 호텔 목록·단건 | 호텔 수정 |
| `hotel:{id}:rooms` | 객실 종류 목록 | 객실 종류 생성·수정·삭제, 호실 추가·점검(보유 수량 변경) |
| `hotel:{id}:room:{roomId}` | 객실 종류 단건 | 객실 종류 수정·삭제, 호실 추가·점검 |
| `hotel:{id}:facilities` | 편의시설 | 편의시설 생성 |
| `notices:{ver}:hotel:{id}:page:{n}:size:{n}`, `notice:{id}` | 공지 목록·단건 | 공지 생성·수정·삭제 (목록은 `notices:version`을 올려 이전 키를 더 쓰지 않음) |

- **캐시하지 않는 데이터:** 날짜별 재고(`room_availabilities`)와 예약은 정합성이 중요해서 매번 DB에서 읽습니다. 객실 검색도 객실 종류만 캐시에서 읽고 재고는 DB에서 읽습니다.
- **유지 시간:** 기본 300초(`READ_CACHE_TTL_SECONDS`). 삭제를 놓쳤을 때의 안전장치입니다.
- **Valkey 장애:** 명령이 200ms 안에 끝나지 않거나 실패하면 DB에서 읽습니다. 캐시 장애가 서비스 장애로 번지지 않습니다.
- **시드 후:** seed가 DB를 직접 바꾸므로 `cache:hotel-service:*`만 골라 지웁니다. 같은 Valkey에 Refresh Token이 있어 전체 삭제(`FLUSHDB`)는 쓰지 않습니다.
- **효과 측정:** `READ_CACHE_ENABLED=false`로 끄고 비교합니다. 적중률은 메트릭 `cache_requests_total{cache,result}`로 봅니다.

## 상태 모델

### 예약 `reservations.status`

```mermaid
stateDiagram-v2
  [*] --> PENDING_PAYMENT: 예약 생성 - 회원 또는 직원 대리 (재고 잡힘, 결제 마감 설정)
  PENDING_PAYMENT --> RESERVED: PAYMENT_APPROVED 이벤트
  PENDING_PAYMENT --> PAYMENT_FAILED: 재시도 불가 실패 (재고 반환)
  PENDING_PAYMENT --> EXPIRED: 결제 마감 경과 + 결제 서버 확인 (재고 반환)
  PENDING_PAYMENT --> CANCELLED: 손님 본인 또는 직원 취소 (재고 반환)
  RESERVED --> CANCELLED: 손님 본인 또는 직원 취소 (재고 반환, 전액 환불)
  RESERVED --> COMPLETED: 체크아웃
```

| 상태 | 의미 | 재고 |
|---|---|---|
| `PENDING_PAYMENT` | 결제 대기. 결제에 실패해도 만료 전까지 재시도 가능 | 잡힘 (`booked_count` +1) |
| `RESERVED` | 결제 승인, 예약 확정 | 잡힘 (`booked_count` +1) |
| 🆕 `PAYMENT_FAILED` | 재시도 불가 실패 (금액 위변조 감지, 최대 시도 횟수 초과) | 반환 (`booked_count` −1) |
| 🆕 `EXPIRED` | 결제 마감(`payment_due_at`)까지 결제가 끝나지 않음 — 만료 배치가 처리 (✅ LDP-92) | 반환 (`booked_count` −1) |
| `CANCELLED` | ✏️ 손님(본인 예약만) 또는 직원(모든 예약) 취소. `PENDING_PAYMENT`·`RESERVED`에서 가능. 직원 취소는 `cancelled_by_admin_id`·`cancel_reason` 기록. 환불은 결제 쪽에서 **전액** | 반환 (`booked_count` −1) |
| `COMPLETED` | 체크아웃 완료 | - |

일반적인 카드 거절은 예약을 그대로 두고, `payment_attempts`의 해당 시도만 `FAILED`로 남깁니다.

#### 🆕 결제 마감 `payment_due_at` 규칙 (LDP-83 · 10-19 결정)

| 예약 | 결제 마감 |
|---|---|
| 회원 예약, **당일 체크인** | 생성 + 30분 (기존과 같음) |
| 회원 예약, **내일 이후 체크인** | 체크인 전날 밤 자정 (체크인 당일 00:00) |
| **직원 대리 예약·연장 예약** | 생성한 날 밤 자정 (그 전에 직원이 직접 취소 가능) |
| 공통 — 최소 결제 시간 | 위 마감까지 30분이 안 남으면 **생성 + 30분** (예: 23:50 생성 → 00:20 마감) |

- 마감이 지나면 자동 취소(`EXPIRED`)하고 재고를 반환합니다. 자정은 **한국 시간** 기준입니다.
- ✅ 구현(LDP-92): 예약을 만들 때 위 규칙을 계산하는 함수 하나(`booking-service/src/payment-due.ts`)로 `payment_due_at`을 저장합니다.
- 대리 예약은 결제를 손님이 앱에서 합니다. 직원이 손님 회원 번호로 만들기 때문에 손님 앱의 "결제 대기"에 그대로 나타납니다.

#### 🆕 연장 · 대리 예약 · 취소 (LDP-83 · 10-19 결정)

| 항목 | 규칙 | 기록하는 칸 |
|---|---|---|
| 투숙 연장 | 기존 예약 날짜를 늘리지 않고 **새 예약을 만들어 원래 예약과 연결** — 결제 구조("예약 1건 = 승인 결제 1건")를 유지 | `linked_reservation_id` = 원래 예약 |
| 원래 예약 취소 | 연결된 연장 예약도 **함께 취소** | - |
| 대리 예약 | 직원이 **회원** 대신 예약 생성 (비회원 예약 없음) | `created_by_admin_id`, `created_by_admin_name` |
| 예약 취소 | 손님은 본인 예약만, 직원은 **모든 예약**. 환불은 **전액** (취소 수수료 규정 없음) | 직원 취소면 `cancelled_by_admin_id`, `cancel_reason` |
| 회원 탈퇴 | **이용 예정 예약**(결제 대기 전부 + 예약 확정 중 체크아웃이 오늘 이후)이 있으면 탈퇴 거절 — "예약을 먼저 취소해 주세요" | - (장부 변경 없음) |

> **만료 배치** (✅ LDP-92, `booking-service/src/reservation-expiry.service.ts`)
> - 1분 간격(`RESERVATION_EXPIRY_INTERVAL_SECONDS`, 0이면 끔). (`status`, `payment_due_at`) Index로 마감 지난 결제 대기를 찾습니다.
> - 마감 순간 결제가 진행 중(`CONFIRMING`, 승인 요청 후 10분 이내)인 예약은 이번에는 만료하지 않고 보류 — 10분이 지나면 다음 실행에서 만료됩니다.
> - 예약 한 건씩 행을 잠그고 다시 확인한 뒤 바꿉니다. 결제 승인 직전 단계도 같은 행을 잠그므로, 만료와 승인 요청이 동시에 일어나도 하나만 진행됩니다.
> - 서버가 여러 대면 DB 잠금(`GET_LOCK`)을 잡은 한 대만 돕니다. 잠금이 없어도 조건부 UPDATE라 같은 예약이 두 번 만료되지 않습니다.
> - 만료(또는 취소·실패) 뒤 결제 승인 이벤트가 도착하면 예약은 그대로 두고 **자동 환불**합니다 (예약 ID로 만든 같은 환불 키 → 환불 1번).
> - 연장 예약은 원래 예약이 예약 확정일 때만 만들 수 있어, 결제 대기로 만료되는 원래 예약에는 연장분이 없습니다.

### 결제 `payments.status`

```mermaid
stateDiagram-v2
  [*] --> PROCESSING: 승인 요청 접수
  PROCESSING --> APPROVED: 토스 승인
  PROCESSING --> FAILED: 토스 거절
  PROCESSING --> UNKNOWN: 타임아웃
  UNKNOWN --> APPROVED: PG 조회 (대사 배치)
  UNKNOWN --> FAILED: PG 조회 (대사 배치)
  APPROVED --> REFUND_REQUESTED: 환불 요청
  REFUND_REQUESTED --> REFUNDED: 토스 취소 성공
  REFUND_REQUESTED --> REFUND_FAILED: 실패 (대사 배치가 간격을 늘려 재시도)
  REFUND_FAILED --> REFUNDED: 재시도 성공
  REFUND_FAILED --> REFUND_MANUAL_REQUIRED: 10회 실패·환불 키 없음
  UNKNOWN --> UNKNOWN_MANUAL_REQUIRED: 24시간 안에 확정 못 함
  PROCESSING --> UNKNOWN_MANUAL_REQUIRED: 24시간 안에 확정 못 함
```

> **결제 대사 배치** (✅ LDP-97, `payment-service/src/reconciliation/payment-reconciliation.service.ts`)
> - 1분 간격(`RECONCILIATION_INTERVAL_SECONDS`, 0이면 끔). (`status`, `updatedAt`)·(`status`, `next_reconcile_at`) Index로 대상을 찾고, 시간 비교는 DB 시계(`NOW()`)로 합니다.
> - ① `UNKNOWN`·`PROCESSING`이 2분 넘게 그대로면 PG(토스·pg-mock)에 **결제 번호(`payment_key`)로 조회** → 승인 완료면 `APPROVED` + `PAYMENT_APPROVED`, 실패로 끝남·PG에 없음·취소됨이면 `FAILED` + `PAYMENT_FAILED`, 진행 중·조회 실패면 다음에 다시. 토스는 승인 요청을 처음 기록할 때부터 결제 번호를 저장합니다(LDP-97).
> - 결제 번호가 없는 건은 확정하지 않고 처음 발견할 때 알람 — PG 콘솔에서 주문번호로 확인합니다.
> - 🆕 확정하지 못한 건은 **간격을 늘려** 다시 조회합니다: 2·4·8·16·32·60분, 이후 60분마다(`reconcile_attempts`·`next_reconcile_at`). **24시간** 안에 확정하지 못하면 `UNKNOWN_MANUAL_REQUIRED`로 옮기고 자동 조회를 멈춥니다(운영자가 PG 콘솔에서 확인).
> - ② `REFUND_FAILED`와 10분 넘게 멈춘 `REFUND_REQUESTED`를 **처음 정한 환불 키 그대로** 다시 취소 요청 → PG가 한 번만 환불. 🆕 재시도 간격도 2분부터 두 배씩(최대 1시간) 늘려, 토스 장애가 길어도 10번을 약 5시간에 걸쳐 씁니다. `raw_response.refundAttempts`가 10이 되거나 환불 키가 없으면 🆕 `REFUND_MANUAL_REQUIRED`로 옮겨 자동 재시도를 멈춥니다(알림 없이 상태로만 남김, 10-22 결정).
> - 🆕 실행 보호: PG는 최대 4건까지 동시에 부르고, PG 호출이 5번 연달아 실패하거나 실행이 45초를 넘으면 이번 실행을 멈춥니다. 남은 건은 다음 실행에서 처리합니다. 결제 DB 커넥션 풀은 `PAYMENT_DB_POOL_SIZE`(기본 10).
> - 여러 대가 떠 있으면 `GET_LOCK`을 잡은 한 대만 돌고, 상태 변경은 모두 조건부라 겹쳐도 한 번만 반영됩니다.

| 2차 값 | 3차 값 |
|---|---|
| `paid` | `APPROVED` |
| `refunded` | `REFUNDED` |
| - | 🆕 `PROCESSING`, `FAILED`, `UNKNOWN`, `REFUND_REQUESTED`, `REFUND_FAILED` |
| - | 🆕 `REFUND_MANUAL_REQUIRED`, `UNKNOWN_MANUAL_REQUIRED` (결제 V4, LDP-97) — 자동 처리를 멈추고 운영자가 PG 콘솔에서 처리 |

### 결제 시도 `payment_attempts.status`
`REQUESTED` → `SUCCEEDED` 또는 `FAILED`

예약 응답의 `lastPaymentAttemptStatus`는 DB 상태에 승인 요청 시각(`confirm_requested_at`, V7 · #129)을 더해 정합니다. DB 상태 enum은 그대로입니다.

| 상황 | DB `status` | `confirm_requested_at` | 응답 `lastPaymentAttemptStatus` | 화면 |
|---|---|---|---|---|
| 결제 준비만 함 (토스 결제창 닫기 등) | `REQUESTED` | NULL | `REQUESTED` | 다시 결제 가능 |
| 승인 요청 후 결과 확인 중 (10분 이내) | `REQUESTED` | 있음 | `CONFIRMING` | 결제 버튼 막기 |
| 승인 요청 후 10분 경과 | `REQUESTED` | 있음 | `REQUESTED` | 다시 결제 가능 (이중 승인은 `ALREADY_PAID`로 자동 취소) |
| 결과 확정 | `SUCCEEDED` / `FAILED` | 있음 | 같음 | - |

### 🆕 객실 재고 `room_availabilities` (V8 · #132)

객실 종류(`room_types`, V8 실제 DB에서는 `rooms`) 한 줄의 `total_count`가 그 종류의 보유 수량입니다. LDP-82부터 보유 수량 = **ACTIVE 호실 수**입니다. 날짜별로 **예약된 수**(`booked_count`)를 따로 세고, `is_available`은 **관리자 판매 중지**로만 씁니다.

- 남은 방 = `room_types.total_count − room_availabilities.booked_count`
- 예약 가능 = `is_available = 1` (판매 중) **AND** 남은 방 > 0

| 동작 | 호출 (hotel-service gRPC) | `booked_count` | `is_available` | 비고 |
|---|---|---|---|---|
| 예약 생성 | `ReserveRoomAvailability` | 숙박 날짜마다 +1 | 그대로 | 날짜 행을 비관적 락으로 잠그고 확인 → 동시에 들어와도 성공 건수 ≤ 남은 방 |
| 예약 취소 · 재시도 불가 결제 실패 · (만료) | `ReleaseRoomAvailability` | 숙박 날짜마다 −1 (0이면 건너뜀) | 그대로 | 판매 중지한 날의 예약이 취소돼도 판매 중지가 풀리지 않음 |
| 관리자 판매 중지 / 재개 | `SetRoomAvailability` | 그대로 | 0 / 1 | 기존 예약은 유지, 새 예약만 막힘 |
| 관리자 보유 수량 변경 | `UpdateRoom` | 그대로 | 그대로 | 오늘 이후 `booked_count` 최댓값보다 작게 줄이면 거절. ✏️ LDP-82부터는 직접 입력 대신 호실 추가·점검·삭제로 변경 |

| V8 전 | V8 후 |
|---|---|
| `rooms` 한 줄 = 방 1개, 한 명 예약하면 그날 마감 | 한 줄 = 객실 타입, 보유 수량만큼 예약 |
| `is_available = 0`이 "예약됨"과 "판매 중지"를 함께 표현 | 예약은 `booked_count`, 판매 중지는 `is_available`로 분리 |
| 예약 취소 시 `is_available = 1`로 되돌림 → 관리자가 막은 날도 풀림 | `booked_count − 1`만 → 판매 중지 유지 |

> V8 적용 시 기존 달력 행은 "예약 0건, 판매 중"(`booked_count = 0`, `is_available = 1`)으로 초기화했습니다. 기존 `is_available = 0`은 "예약됨"과 "판매 중지"가 섞여 있어 옮길 수 없었고, dev DB는 Flyway 전환 때 새로 만들기로 해서 살릴 예약이 없었습니다(#109 결정 사항).

## 결제 흐름과 테이블

### 정상 승인

```mermaid
sequenceDiagram
  autonumber
  participant F as 프론트
  participant B as booking (메인 DB)
  participant P as payment (결제 DB)
  participant T as 토스
  participant Q as 결제결과 큐 (FIFO)
  F->>B: 예약 요청
  B->>B: reservations INSERT (PENDING_PAYMENT, payment_due_at)
  F->>B: 결제하기
  B->>B: payment_due_at 확인, payment_attempts INSERT (멱등 키, pg_order_id, amount)
  B-->>F: 주문번호, 금액
  F->>T: 토스 결제창 (사용자 인증)
  T-->>F: 성공 URL (paymentKey, orderId, amount)
  F->>B: 승인 요청
  B->>B: orderId로 시도 조회, 금액 비교 (다르면 거절)
  B->>P: 승인 요청 (PrivateLink, 헤더 멱등 키)
  P->>P: payments INSERT PROCESSING (idempotency_key UNIQUE)
  P->>T: 승인 API (멱등 키)
  T-->>P: 승인 결과 (타임아웃이면 UNKNOWN)
  P->>P: 한 트랜잭션: APPROVED (조건부) + payment_outbox INSERT
  P-->>B: 동기 응답 (화면에 결제 완료 표시)
  P->>Q: Outbox 발행기 (SKIP LOCKED), 그룹 = 예약 ID, 중복 제거 = event_id
  P->>P: payment_outbox.published_at 기록
  Q->>B: polling
  B->>B: 한 트랜잭션: payment_result_inbox INSERT (event_id UNIQUE) + RESERVED (조건부) + 시도 SUCCEEDED
```

사용자는 동기 응답으로 "결제 완료"를 먼저 보고, 예약 확정(`RESERVED`)은 이벤트 경로로 보통 1초 안에 반영됩니다.

### 이벤트별 메인 처리

| `payment_result_inbox.event_type` | `reservations` | `payment_attempts` |
|---|---|---|
| `PAYMENT_APPROVED` | `PENDING_PAYMENT` → `RESERVED`. 🆕 예약이 이미 끝났으면(취소·만료·결제 실패) 같은 트랜잭션에 `pending_refunds` 기록 → 환불 요청 워커가 자동 환불 | `SUCCEEDED` |
| `PAYMENT_FAILED` (재시도 가능) | 그대로 | `FAILED` |
| `PAYMENT_FAILED` (재시도 불가) | `PENDING_PAYMENT` → `PAYMENT_FAILED`, 재고 반환 | `FAILED` |
| `PAYMENT_REFUNDED` | 이미 `CANCELLED`. 환불 완료만 기록 | - |
| `PAYMENT_REFUND_FAILED` | 기록만 (결제 쪽 대사 배치가 간격을 늘려 재시도, 한도 초과 시 `REFUND_MANUAL_REQUIRED`로 수동 처리) | - |

### 테이블이 쓰이는 곳

| 장면 | 테이블 | 막아 주는 것 |
|---|---|---|
| 메인이 승인 요청을 재시도 | `payments.idempotency_key` UNIQUE | 결제가 1건만 생성됨 |
| 같은 예약에 승인 결제 2건 | `payments.approved_reservation_id` UNIQUE | 두 번째 건은 실패 → 즉시 토스 취소, 알람 |
| 브라우저 금액 조작 | `payment_attempts.amount` 비교 | 승인 요청 거절 |
| 상태 변경 후 이벤트 유실 | `payment_outbox` (같은 트랜잭션) | 반드시 발행됨 |
| 이벤트 중복 수신 | `payment_result_inbox.event_id` UNIQUE | 1번만 반영됨 |
| 웹훅 중복·가짜 웹훅 | `pg_webhook_inbox.pg_event_key` UNIQUE + 토스 조회 재확인 | 1번만 반영, 가짜는 반영 안 됨 |
| 환불 요청 재시도 | `payments.refund_idempotency_key` UNIQUE | 환불 1번 |
| 🆕 환불 요청 유실 (결제 서버 응답 없음 등) | `pending_refunds` (예약 상태 변경과 같은 트랜잭션) → 환불 요청 워커가 전달될 때까지 재시도 | 취소됐는데 환불 요청이 빠짐 |
| 결제 마감(`payment_due_at`) 경과 | `reservations(status, payment_due_at)` 조회 → 결제 서버 확인 (결제 진행 중이면 보류) | `EXPIRED`, 재고 반환 |
| 🆕 연장 예약의 원래 예약 조회·함께 취소 | `reservations.linked_reservation_id` (FK) | 연장분만 남는 예약 |

### 환불 (요청은 PrivateLink, 결과는 SQS)
1. 손님 본인 또는 직원 취소 → booking: `PENDING_PAYMENT`·`RESERVED` → `CANCELLED` (조건부), 재고 반환(`booked_count` −1). 직원 취소면 `cancelled_by_admin_id`·`cancel_reason` 기록, 연결된 연장 예약도 함께 취소. 환불은 **전액**
   - 🆕 취소와 `pending_refunds`("환불 필요") 기록을 **한 트랜잭션**으로 묶습니다 (LDP-97)
2. booking → 결제: PrivateLink로 요청 (환불용 멱등 키 — 예약 ID로 항상 같은 값을 만들어 취소가 두 번 와도 환불 1번, #41)
   - 🆕 취소 직후 한 번 바로 요청하고, 실패하면(응답 없음·기한 15초 초과) **환불 요청 워커**가 10초마다 확인해 30초부터 두 배씩(최대 1시간) 간격으로 다시 요청합니다(`REFUND_REQUEST_INTERVAL_SECONDS`). 결제 서비스가 받으면 `completed_at` 기록
3. 결제: `APPROVED` → `REFUND_REQUESTED` (조건부)
4. 결제 → 토스 취소 API (멱등 키)
5. 한 트랜잭션: `REFUNDED`(또는 `REFUND_FAILED`) + `payment_outbox`
6. 결제결과 큐 → booking `payment_result_inbox`

> 승인된 결제가 없으면(결제 전 취소) 3~6은 일어나지 않습니다. `REFUND_FAILED`는 같은 환불 키로 다시 요청하면 재시도되며, 자동 재시도는 대사 배치가 맡습니다 (✅ LDP-97, 위 "결제 대사 배치").
>
> 🆕 이미 끝난 예약(취소·만료·결제 실패)에 손님이 취소를 다시 요청하면 결제 쪽 환불 상태를 확인해 409로 알려 줍니다: `REFUND_MANUAL_REQUIRED`(결제사·고객센터 문의 안내) / `ALREADY_REFUNDED` / `REFUND_IN_PROGRESS` / `ALREADY_CANCELLED`(결제 없음). 결제 서버 호출 실패는 503 `PAYMENT_SERVICE_UNAVAILABLE` (API 명세 5.6).

## 테이블 정의

### 회원·인증 (user-service / auth-service)

| 테이블 | 소유 | PK | UNIQUE | 비고 |
|---|---|---|---|---|
| `users` | user | `id` | `email` | `status=INACTIVE`가 되면 `deleted_user`로 옮기고 삭제 |
| `deleted_user` | user | `id` | - | 탈퇴 회원 백업. `original_id` = 탈퇴 전 `users.id` |
| `admins` | user | `id` | `email` | 고객 `users`와 별개 테이블. 🆕 V13 소속 지점 `hotelId`·직급 `adminRole` — `SUPER` 본사(전 지점, 회원·계정·공통 공지) / `MANAGER` 지점 관리자(자기 지점 예약·호실 배정·호텔·객실·지점 공지) / `STAFF` 직원(자기 지점 예약·호실 배정만). 로그인 토큰(JWT)에 담기고 api-gateway가 검사 (LDP-176·178) |
| `credentials` | auth | `id` | `userId` | 비밀번호 해시. 회원 1명당 1개 |
| `admin_credentials` | auth | `id` | `adminId` | 관리자 비밀번호 해시 |
| 🆕 `social_accounts` | auth | `id` | (`provider`, `providerUserId`), (`userId`, `provider`) | 소셜 로그인 연결 (V15, LDP-194). 카카오로 가입한 회원은 `credentials`(비밀번호) 없이 여기에만 있음. 같은 카카오 계정은 한 회원에게만, 한 회원은 provider마다 하나만 연결. `email`은 가입 당시 카카오 이메일 기록용이고 로그인 판단에는 쓰지 않음. 탈퇴 시 `credentials`와 함께 삭제 |

### 호텔·객실 (hotel-service)

| 테이블 | PK | 참조 | 비고 |
|---|---|---|---|
| `hotels` | `hotelId` | - | |
| ✏️ `room_types` | `room_type_id` | `hotel_id` → hotels (FK) | 객실 종류 (기존 `rooms`, LDP-82). `total_count` = 보유 수량 = ACTIVE 호실 수 |
| 🆕 `rooms` | `room_id` | `room_type_id` → room_types (FK) | 실제 호실 (LDP-82). UNIQUE(`hotel_id`, `room_number`), `status` = ACTIVE / OUT_OF_SERVICE |
| ✏️ `room_images` | `imageId` | `room_type_id` → room_types (FK) | ✏️ 파일은 저장소(MinIO · S3), DB에는 `object_key`(경로)만 저장 (LDP-82, 기존 `image_base64` 삭제) |
| `facilities` | `facilityId` | `hotel_id` → hotels (FK) | 1인 1회 요금. 🆕 V18: 지점마다 수영장(성인) 77,000원 · 수영장 소인 44,000원 · 라운지(성인) 80,000원 · 라운지 소인 30,000원 |
| `room_availabilities` | (`room_type_id`, `date`) 복합 PK | `room_type_id` → room_types (FK) | 날짜별 요금·예약 수(`booked_count`)·판매 중지(`is_available`). 남은 방 = `room_types.total_count - booked_count` (V8 #132, 이름 LDP-82) |
| 🆕 `notices` | `notice_id` | `created_by_admin_id` (FK 없음, admins는 user-service) | 공지사항 (메인 V12, LDP-147). 분류 `NOTICE`/`EVENT`/`MAINTENANCE`, 중요 고정 `is_pinned`. 관리자 작성·수정·삭제(실제 삭제), 고객은 로그인 없이 조회. Index (`is_pinned`, `created_at`) = 고정 먼저·최신순 목록. 🆕 V14 대상 지점 `hotel_id` (NULL = 전체 공지, 본사만 작성) — 지점 관리자는 자기 지점 공지만 작성·수정·삭제, 지점 화면에는 그 지점 공지 + 전체 공지가 보임 (LDP-188) |

### 예약 (booking-service)

| 테이블 | PK | 참조 | 비고 |
|---|---|---|---|
| ✏️ `reservations` | `reservationId` | `user_id`, `room_type_id`, `room_id` (FK 없음) | `hotel_id`, `total_amount`는 스냅샷. `payment_due_at` 추가, status 2종 추가. 🆕 `room_id` = 배정된 호실(배정 전 NULL, LDP-82). 🆕 `linked_reservation_id` → reservations (FK, 연장), `created_by_admin_id`·`created_by_admin_name`(대리 예약), `cancelled_by_admin_id`·`cancel_reason`(직원 취소) (LDP-83), 🆕 `idempotency_key` = 예약 생성 멱등 키, 회원별 UNIQUE (V16, LDP-240) |
| `reservation_facilities` | `reservationFacilityId` | `reservation_id` → reservations (FK), `facility_id` (FK 없음) | `facility_name`, `total_amount`는 스냅샷 |
| 🆕 `payment_attempts` | `attempt_id` | `reservation_id` → reservations (FK) | 결제 시도별 기록. 시도마다 새 `pg_order_id`를 써서 재시도해도 토스 주문번호가 충돌하지 않음 |
| 🆕 `payment_result_inbox` | `inbox_id` | `reservation_id` → reservations (FK), `attempt_id` → payment_attempts (FK) | SQS로 받은 결과 기록. `event_id` UNIQUE |
| 🆕 `pending_refunds` | `reservation_id` | `reservation_id` → reservations (FK) | 환불 요청 대기열 (메인 V11, LDP-97). 취소·"예약이 끝난 뒤 승인"이 예약 상태 변경과 같은 트랜잭션으로 남기고, 환불 요청 워커가 결제 서비스에 전달될 때까지 재시도 |


### 결제 (payment-service · 결제 DB)

| 테이블 | PK | 참조 | 비고 |
|---|---|---|---|
| ✏️ `payments` | `paymentId` | `reservation_id`, `user_id` (FK 없음, 다른 DB) | 멱등 키, 상태 9종, 승인 건 UNIQUE, PG 응답 원본. 🆕 `reconcile_attempts`·`next_reconcile_at`(대사 배치 재조회, 결제 V4) |
| 🆕 `payment_outbox` | `event_id` | `payment_id` → payments (FK) | 상태 변경과 같은 트랜잭션에서 INSERT. 🆕 발행기가 짧은 트랜잭션에서 `locked_until`(lease, 30초)만 찍고 커밋 → **트랜잭션 밖에서** `SendMessageBatch`(최대 10건) → 성공한 행만 `published_at` 기록. 같은 예약에 앞선 미발행 이벤트가 있으면 가져가지 않음(예약별 순서) (결제 V4, LDP-97) |
| 🆕 `pg_webhook_inbox` | `inbox_id` | 없음 | 웹훅 원본 기록. `pg_event_key` UNIQUE |

**승인 건 UNIQUE (`uk_approved_reservation`) 예시 (MariaDB 10.5)**
```sql
ALTER TABLE payments
  ADD COLUMN approved_reservation_id INT AS (
    IF(status IN ('APPROVED','REFUND_REQUESTED','REFUND_FAILED','REFUNDED','REFUND_MANUAL_REQUIRED'), reservation_id, NULL)
  ) PERSISTENT,
  ADD UNIQUE KEY uk_approved_reservation (approved_reservation_id);
```
- 실패한 결제(`FAILED`)는 NULL이 되어 여러 건이 허용됩니다.
- 승인된 결제만 예약당 1건으로 제한됩니다.
- 🆕 결제 V4에서 `REFUND_MANUAL_REQUIRED`를 추가했습니다(돈이 빠진 채 남은 결제). `UNKNOWN_MANUAL_REQUIRED`는 돈이 빠졌는지 모르는 상태라 넣지 않습니다.

## FK · Index

### FK (같은 서비스 안에서만)

| # | DB | 자식 → 부모 | ON DELETE | 이유 | 적용 |
|---|---|---|---|---|---|
| 1 | 메인 | `room_types.hotel_id` → `hotels.hotelId` | RESTRICT | 객실 종류가 남은 호텔은 삭제 불가 | ✅ 메인 V2 (#74), 이름 LDP-82 |
| 2 | 메인 | `facilities.hotel_id` → `hotels.hotelId` | RESTRICT | 시설이 남은 호텔은 삭제 불가 | ✅ 메인 V2 (#74) |
| 3 | 메인 | `room_images.room_type_id` → `room_types.room_type_id` | CASCADE | 객실 종류를 지우면 사진도 삭제 (현재 삭제 코드와 충돌 없음) | ✅ 메인 V2 (#74), 이름 LDP-82 |
| 4 | 메인 | `room_availabilities.room_type_id` → `room_types.room_type_id` | CASCADE | 객실 종류를 지우면 날짜별 재고도 삭제 | ✅ 메인 V2 (#74), 이름 LDP-82 |
| 5 | 메인 | `reservation_facilities.reservation_id` → `reservations.reservationId` | RESTRICT | 예약은 금전 기록이라 삭제하지 않음 | ✅ 메인 V2 (#74) |
| 6 | 메인 | `payment_attempts.reservation_id` → `reservations.reservationId` | RESTRICT | 같은 이유 | ✅ 메인 V4 (#36) |
| 7 | 메인 | `payment_result_inbox.reservation_id` → `reservations.reservationId` | RESTRICT | 같은 이유 | ✅ 메인 V4 (#36) |
| 8 | 메인 | `payment_result_inbox.attempt_id` → `payment_attempts.attempt_id` | RESTRICT | 결과와 시도를 연결 (NULL 허용) | ✅ 메인 V4 (#36) |
| 9 | 결제 | `payment_outbox.payment_id` → `payments.paymentId` | RESTRICT | 발행 이력 보존 | ✅ 결제 V3 (#35) |
| 🆕 10 | 메인 | `rooms.room_type_id` → `room_types.room_type_id` | RESTRICT | 호실이 남은 객실 종류는 삭제 불가 (배정된 예약이 엉키지 않게) | ✅ 메인 V9 (#182) |
| 🆕 11 | 메인 | `reservations.linked_reservation_id` → `reservations.reservationId` | RESTRICT | 연장 예약이 가리키는 원래 예약 (같은 테이블 자기 참조, NULL 허용) | ✅ 메인 V9 (#182) |
| 🆕 12 | 메인 | `pending_refunds.reservation_id` → `reservations.reservationId` | RESTRICT | 환불 요청 대기열 (예약은 금전 기록이라 삭제하지 않음) | ✅ 메인 V11 (#236) |
| 🆕 13 | 메인 | `notices.hotel_id` → `hotels.hotelId` | RESTRICT | 지점 공지가 남은 호텔은 삭제 불가 (둘 다 hotel-service 소유) | ✅ 메인 V14 (#384) |

FK를 걸지 않는 참조: `credentials.userId`, 🆕 `social_accounts.userId`, `admin_credentials.adminId`, `reservations.user_id`·`room_type_id`·`room_id`·`hotel_id`·`created_by_admin_id`·`cancelled_by_admin_id`, `reservation_facilities.facility_id`, `payments.reservation_id`·`user_id`, `payment_result_inbox.payment_id`, `deleted_user.original_id`, 🆕 `notices.created_by_admin_id`, 🆕 `admins.hotelId` (hotels는 hotel-service 소유)

### Index

| 테이블 | Index | 용도 |
|---|---|---|
| `reservations` | ✏️ `idx_reservations_user_id_created_at` (`user_id`, `createdAt`) | 내 예약 조회 — 최신순 정렬·페이지 (✅ 메인 V17, 기존 (`user_id`) 대체, LDP-241) |
| `reservations` | (`room_type_id`, `check_in_date`) | 객실 종류별 기간 조회 (V5, 이름 LDP-82) |
| `reservations` | 🆕 (`room_id`, `check_in_date`) | 호실 배정 시 겹치는 예약 확인, 호실 현황 (✅ V9, 사용 LDP-89) |
| 🆕 `rooms` | UNIQUE (`hotel_id`, `room_number`), (`room_type_id`, `status`) | 같은 지점 방 번호 중복 방지, 종류별 사용 가능 호실 조회 (✅ V9) |
| `reservations` | 🆕 (`status`, `payment_due_at`) | 결제 대기 만료 배치 |
| `reservations` | 🆕 (`linked_reservation_id`) | 원래 예약의 연장분 조회 (✅ V9) |
| `payment_attempts` | UNIQUE (`idempotency_key`), UNIQUE (`pg_order_id`) | 멱등, 주문번호로 시도 조회 |
| `payment_result_inbox` | UNIQUE (`event_id`) | 이벤트 중복 방지 |
| `payments` | UNIQUE (`idempotency_key`), UNIQUE (`payment_key`), UNIQUE (`refund_idempotency_key`) | 멱등, PG 식별자 중복 방지 |
| `payments` | UNIQUE `uk_approved_reservation` | 예약당 승인 결제 1건 |
| `payments` | (`reservation_id`), ✏️ `idx_payments_user_id_paid_at` (`user_id`, `paid_at`) | 예약별 조회, 회원별 조회 — 최신순 정렬·페이지 (✅ 결제 V5, 기존 (`user_id`) 대체, LDP-241) |
| `payments` | (`status`, `updatedAt`) | 대사 배치 (오래된 `PROCESSING`·`UNKNOWN`·`REFUND_*`) — ✅ 결제 V2, 사용 LDP-97 |
| `payments` | 🆕 (`status`, `next_reconcile_at`) | 대사 배치가 다시 볼 때가 된 건 조회 (✅ 결제 V4, LDP-97) |
| `payment_outbox` | (`published_at`, `created_at`) | 미발행 이벤트 조회 |
| `payment_outbox` | 🆕 (`reservation_id`, `published_at`, `created_at`) | 같은 예약의 앞선 미발행 이벤트 확인 — 예약별 발행 순서 (✅ 결제 V4, LDP-97) |
| 🆕 `pending_refunds` | (`completed_at`, `next_attempt_at`) | 환불 요청 워커가 요청할 때가 된 건 조회 (✅ 메인 V11, LDP-97) |
| `pg_webhook_inbox` | UNIQUE (`pg_event_key`), (`processed_at`) | 웹훅 중복 방지, 미처리 조회 |
| 🆕 `admins` | `idx_admins_hotel` (`hotelId`) | 지점별 관리자 조회 (✅ 메인 V13, LDP-176) |
| 🆕 `social_accounts` | UNIQUE `uk_social_accounts_provider_user` (`provider`, `providerUserId`), UNIQUE `uk_social_accounts_user_provider` (`userId`, `provider`) | 카카오 회원번호로 연결된 회원 찾기, 중복 연결 방지 (✅ 메인 V15, LDP-194) |
| `reservations` | 🆕 UNIQUE `uk_reservations_user_idempotency_key` (`user_id`, `idempotency_key`) | 같은 회원·같은 키의 예약 생성 요청은 1건만 (✅ 메인 V16, LDP-240·243) |

> ⚠️ TypeORM `synchronize: true`는 서비스를 시작할 때마다 **Entity에 선언되지 않은 FK를 삭제합니다**. 그래서 FK와 Index는 해당 서비스를 `synchronize: false`로 바꾼 뒤 Flyway로만 적용합니다. (10-15 기준 모든 서비스 전환 완료, seed 스크립트 포함 — 아래 「마이그레이션」 참고)
>
> Index 적용: `reservations`의 (`status`, `payment_due_at`)는 메인 V3, `payment_attempts`·`payment_result_inbox`의 UNIQUE는 메인 V4, `reservations(user_id)`·(`room_id`, `check_in_date`)는 메인 V5(#85, V2에서 누락된 것을 보강)에서 적용했습니다(`user_id`는 메인 V17에서 (`user_id`, `createdAt`)으로 교체). 결제 DB는 결제 V2 · V3에서 UNIQUE와 Index를 적용했습니다(회원별 Index는 결제 V5에서 (`user_id`, `paid_at`)으로 교체).

### 🆕 CHECK 제약 (메인 V8 · V13)

| 테이블 | 제약 | 조건 | 막아 주는 것 |
|---|---|---|---|
| `room_types` (V8 실제 DB는 `rooms`) | `chk_rooms_total_count` | `total_count >= 1` → ✏️ **`>= 0`** (LDP-82) | 보유 수량 음수. 보유 수량 = ACTIVE 호실 수라서, 호실을 아직 등록하지 않은 객실 종류는 0이 될 수 있음 |
| `room_availabilities` | `chk_room_availabilities_booked_count` | `booked_count >= 0` | 취소가 중복 반영돼 예약 수가 음수가 되는 것 |
| 🆕 `admins` | `chk_admins_role_hotel` | (`adminRole = 'SUPER'` AND `hotelId IS NULL`) OR (`adminRole <> 'SUPER'` AND `hotelId IS NOT NULL`) | 본사 계정에 지점이 붙거나, 지점 관리자·직원에 지점이 빠지는 것 (✅ 메인 V13) |

`booked_count <= total_count`는 두 테이블에 걸친 조건이라 DB 제약으로 걸 수 없어서, 예약할 때 행을 잠그고 코드에서 확인합니다.

## 마이그레이션

**현재 (2026-11-09):** 메인 DB의 모든 테이블을 Flyway만 만들고, 모든 서비스가 `synchronize: false`입니다 (V6, #102). 메인 DB는 **V18**, 결제 DB는 **V5**까지 있습니다(develop 기준).

| 서비스 | `synchronize` | 스키마 관리 |
|---|---|---|
| hotel-service, booking-service, user-service, auth-service | `false` | 메인 DB Flyway (`backend/migrations/`) |
| payment-service | `false` | 결제 DB Flyway (`backend/apps/payment-service/migrations/`) |

**진행 상황 (2026-10-16, 담당: 백엔드 김좌형)**
- **결제 DB (#35, PR #63 merge):** V1~V3 적용 완료. 파일 이름 `V{번호}__{설명}.sql`
- **메인 DB (#74, PR #79 merge):** V1 기준선 + V2 FK 1~5 적용 완료. hotel · booking `synchronize: false`. 메인 DB는 hotel · booking이 함께 쓰므로 공용 폴더 `backend/migrations/`에서 관리
- **예약 (#36):** V3 · V4 적용 완료
- **Index 보강 (#85, PR #88):** V5 적용 완료 — 메인 DB 설계의 FK 8개 · Index 모두 반영
- **user / auth (#102, PR #106 merge):** V6 기준선(users · deleted_user · admins · credentials · admin_credentials) + `synchronize: false`. 서비스 경계를 넘는 참조(`credentials.userId` 등)는 원칙대로 FK 없음
- **결제 시도 승인 요청 시각 (#128, PR #129 merge):** V7
- **객실 재고 (#109, PR #132 merge):** V8 — 보유 수량·예약 수·CHECK 제약, 기존 달력 초기화
- **seed (`backend/scripts/seed.ts`):** Flyway가 만든 테이블에 `synchronize: false`로 데이터만 넣음. 여러 번 실행해도 안전. ✏️ V8부터 객실 타입 12개 · 보유 수량 합계 60개, 달력은 오늘부터 365일(`SEED_AVAILABILITY_DAYS`)을 **빠진 날짜만** 채워서 다시 실행하면 기간이 늘어나고 기존 예약 수는 유지됨. 이미 있는 시드 객실 중 보유 수량이 기본값(1)인 것만 정해진 수량으로 맞춤

**목표:** Flyway. 서비스는 `synchronize: false`로 바꾸고, 스키마는 Flyway만 바꿉니다.

| 순서 | 단계 | 내용 |
|---|---|---|
| 0 | 사전 점검 | 고아 데이터·UNIQUE 중복값 확인 → dev DB는 Flyway 기준으로 새로 만들기로 해서(10-15) 생략. 로컬 DB로 ERD와 실제 구조 일치 확인(10-15) |
| 1 | db-migration | Flyway로 스키마를 먼저 적용. 실패하면 배포 중단 (실행 위치는 아래 표) |
| 2 | db-seed (dev 전용) | 기존 `seed.ts`로 샘플 데이터 입력 (여러 번 실행해도 결과가 같게) |
| 3 | 서비스 배포 | `synchronize: false` |

**환경별 Flyway 실행 위치**
| 환경 | 메인 DB | 결제 DB |
|---|---|---|
| 로컬 | docker compose `main-db-migration` (서비스보다 먼저 실행) | docker compose의 Flyway 서비스 |
| 온프레미스 클러스터 | Helm 배포 전 Job으로 추가 중 (김태균, `backend/migrations/Dockerfile` 이미지) | ✅ Helm 배포 전 Job `payment-db-migration` (실패 시 배포 중단) |
| AWS | 결정 중 (클러스터 배포 전 단계) | 결제 서버가 EC2 ASG라 **SSM Run Command**로 실행 후 Instance Refresh (아키텍처 그림 기준) |

**메인 DB**
| 버전 | 내용 |
|---|---|
| V1 | ✅ 기준선: hotels · rooms · facilities · room_images · room_availabilities · reservations · reservation_facilities 생성 (synchronize가 만들던 구조 그대로) |
| V2 | ✅ FK 1~5 (Index는 V5로 분리) |
| V3 | ✅ `reservations`: status enum에 `PAYMENT_FAILED`·`EXPIRED` 추가, `payment_due_at` 추가 (기존 행은 `createdAt + 30분`으로 채움), (`status`, `payment_due_at`) Index |
| V4 | ✅ `payment_attempts`, `payment_result_inbox` 생성 (FK 6~8) |
| V5 | ✅ `reservations(user_id)`, `reservations(room_id, check_in_date)` Index 추가 (#85) |
| V6 | ✅ user/auth 기준선: users · deleted_user · admins · credentials · admin_credentials 생성 (synchronize가 만들던 구조 그대로, UNIQUE 이름만 정리) (#102) |
| V7 | ✅ `payment_attempts.confirm_requested_at` 추가 — 승인 요청 시각으로 "결과 확인 중(CONFIRMING)"과 "결제 준비만 함" 구분 (#128, PR #129) |
| V8 | ✅ `rooms.total_count`(보유 수량), `room_availabilities.booked_count`(예약 수) 추가, `is_available` = 판매 중지 전용 (#109, PR #132) |
| V9 | ✅ LDP-82·83 확정 구조: `rooms` → `room_types` 이름 변경(객실 종류 컬럼 `room_type_id`), 실제 호실 `rooms` 생성(FK 10, UNIQUE (`hotel_id`, `room_number`)), `reservations`에 `room_type_id` 이름 변경·`room_id`(배정 호실)·`linked_reservation_id`(FK 11)·`created_by_admin_id`·`created_by_admin_name`·`cancelled_by_admin_id`·`cancel_reason` 추가, CHECK `total_count >= 0`. 시드가 보유 수량만큼 호실을 만들어 `total_count` = ACTIVE 호실 수로 맞춤 (#168, PR #182) |
| V10 | ✅ `room_images.image_base64` 삭제 → `object_key`(저장소 경로) 추가 — 사진은 dev MinIO · prod S3, 보기·올리기는 Presigned URL. 기존 base64 사진은 옮길 수 없어 삭제(10-16 기준 0건) (#170, PR #191). 🆕 보기는 이후 고정 URL로 변경, 스키마 변경 없음 (LDP-224, PR #472) |
| V11 | ✅ `pending_refunds`(환불 요청 대기열) 생성 — PK `reservation_id`, FK 12, (`completed_at`, `next_attempt_at`) Index (LDP-97, #236) |
| V12 | ✅ `notices`(공지사항) 생성 — (`is_pinned`, `created_at`) Index. 첫 공지 6건은 seed가 비어 있을 때만 (LDP-147) |
| V13 | ✅ `admins`에 `hotelId`(소속 지점, 본사는 NULL)·`adminRole`(`SUPER`/`MANAGER`/`STAFF`, 기본 `STAFF`) 추가. 기존 관리자(seed 본사 계정)는 `SUPER`로 채움. CHECK `chk_admins_role_hotel`, Index `idx_admins_hotel`. seed가 지점 관리자 3개(서울·부산·제주)와 서울점 직원 1개를 만듦 (LDP-176, #359, PR #364) |
| V14 | ✅ `notices`에 `hotel_id`(대상 지점, NULL = 전체 공지) 추가, FK 13 `fk_notices_hotel`(RESTRICT, FK가 Index 생성). 기존 공지는 전체 공지로 그대로 둠 (LDP-188, #384, PR #386) |
| V15 | ✅ `social_accounts`(소셜 로그인 연결) 생성 — auth-service 소유라 `credentials`처럼 camelCase 컬럼, `userId`는 FK 없음, UNIQUE 2개. 기존 데이터 변경 없음 (LDP-194, #402, PR #416) |
| V16 | ✅ `reservations.idempotency_key`(예약 생성 멱등 키, `VARCHAR(64)` NULL) + UNIQUE `uk_reservations_user_idempotency_key` (`user_id`, `idempotency_key`). 503 뒤 다시 눌러도 같은 키면 처음 예약을 돌려줌. 기존 행·키 없는 예약(연장 예약)은 NULL이라 제약에 걸리지 않음. 컬럼 추가만 함 (LDP-240, #502, PR #505). 관리자 대리 예약도 같은 칸 사용, 스키마 변경 없음 (LDP-243, PR #510) |
| V17 | ✅ `reservations`에 Index `idx_reservations_user_id_created_at` (`user_id`, `createdAt`) 추가, 기존 `idx_reservations_user_id`(V5) 삭제 — 내 예약 목록을 최신순으로 읽다가 페이지 크기만큼에서 멈춤(정렬 filesort 없음). `user_id`는 FK가 없어 Index를 지워도 막히지 않음. Index만 바꿈 (LDP-241, 부하 테스트 11-06, #506, PR #512) |
| V18 | ✅ 수영장 · 라운지 성인 · 소인 요금 분리 — 테이블 구조는 그대로지만 **기존 행의 데이터를 바꿈**: `facilities` 수영장 30,000 → 77,000원, 라운지 50,000 → 80,000원으로 UPDATE, 지점마다 `수영장 소인`(44,000원) · `라운지 소인`(30,000원) INSERT. ⚠️ 배포하면 운영 DB의 시설 요금이 바뀜(이미 만든 예약의 금액 · 내역은 그대로). 기존 시설 이름은 성인 요금으로 유지해 배포 중 이전 서비스도 시설을 찾음 (LDP-247, #517, PR #519) |

> V1~V8 설명의 `rooms`·`room_id`는 적용 당시 이름(= 지금의 객실 종류)입니다.

> 원래 V6 자리에 계획했던 "메인 DB의 `payments` 삭제"는 필요 없어졌습니다. Flyway 기준선(V1)이 메인 DB에 `payments`를 만들지 않고, dev DB도 Flyway 기준으로 새로 만들기 때문입니다.

**🆕 마이그레이션 운영 규칙** (V7·V8을 진행하며 정리, 10-16)

| 규칙 | 이유 |
|---|---|
| 테이블·컬럼 변경은 **새 번호 파일**(`V{번호}__{설명}.sql`)로만 | 변경 이력이 Git과 `flyway_schema_history`에 남고 PR로 리뷰됨 |
| **이미 적용된 파일은 수정하지 않음** | Flyway가 파일 체크섬을 비교해서, 내용이 바뀌면 배포를 멈춤 |
| 이슈·PR을 만들 때 **다음 번호를 먼저 확인** (develop의 `backend/migrations/` + 열려 있는 PR) | 두 PR이 같은 번호를 쓰면 충돌 — LDP-62는 처음에 V7로 계획했다가 LDP-67이 V7을 써서 V8로 변경 |
| **번호 순서대로 merge** | 큰 번호가 먼저 적용된 DB에는 작은 번호가 들어가지 못함(Flyway 기본 설정). 순서가 꼬이면 아직 merge 안 된 쪽 번호를 올림 |
| 엔티티(TypeORM)는 SQL과 똑같이 맞춤, `synchronize`는 항상 `false` | 구조를 정하는 건 SQL, 엔티티는 읽기용. `true`면 Flyway가 만든 FK·제약이 지워짐 |
| 컬럼을 추가할 때 기존 행의 값을 정함 (기본값 또는 UPDATE) | 예: V3 `payment_due_at` = `createdAt + 30분`, V8 기존 달력 = 예약 0·판매 중 |

**결제 DB**
| 버전 | 내용 |
|---|---|
| V1 | ✅ `payments` 생성 (2차 구조). 메인 DB 데이터 이전은 생략 — 결제 DB를 만드는 시점에 결제 데이터가 쌓인 환경이 없음 |
| V2 | ✅ `payments` 변경: 신규 컬럼, status 대문자 전환(`paid`→`APPROVED`, `refunded`→`REFUNDED`), 생성 컬럼과 UNIQUE |
| V3 | ✅ `payment_outbox`, `pg_webhook_inbox` 생성 (FK 9) |
| V4 | ✅ `payments.status`에 `REFUND_MANUAL_REQUIRED`·`UNKNOWN_MANUAL_REQUIRED` 추가(9종), `approved_reservation_id` 생성 컬럼·UNIQUE 다시 만들기(`REFUND_MANUAL_REQUIRED` 포함), `reconcile_attempts`·`next_reconcile_at` + (`status`, `next_reconcile_at`) Index, `payment_outbox.locked_until` + (`reservation_id`, `published_at`, `created_at`) Index (LDP-97, #236). ⚠️ 생성 컬럼·UNIQUE를 지웠다 다시 만드는 몇 초 동안 "예약당 승인 1건" 제약이 풀리므로 운영은 결제가 적은 시간대에 적용 |
| V5 | ✅ `payments`에 Index `idx_payments_user_id_paid_at` (`user_id`, `paid_at`) 추가, 기존 `idx_payments_user_id`(V2) 삭제 — 내 결제 목록을 최신순·페이지로 읽을 때 정렬(filesort) 없이 읽음. Index만 바꿈 (LDP-241, 부하 테스트 11-06, #506, PR #512) |

> 버전 번호와 파일 이름은 팀 규칙에 맞춰 조정합니다. SQL에서는 실제 컬럼 이름(예: `payments(paymentId)`, `reservations(reservationId)`)을 써야 합니다.

## 2차 설계(ver4) → 구현 → 3차 변화

| 항목 | 2차 설계 ver4 (2026-08-18) | 2차 구현 | 3차 |
|---|---|---|---|
| 비밀번호 | `users`·`admins` 안에 저장 | `credentials`·`admin_credentials`로 분리 | 유지 |
| ID 타입 | `users.id`, `user_id`가 varchar | int 자동 증가 | 유지 |
| 호텔 | `hotel_info` (레스토랑·영업시간 포함) | `hotels` (레스토랑·영업시간 없음) | 유지 (레스토랑은 후보) |
| 객실 | `rooms.check_status` | 없음 | ✏️ 객실 종류 `room_types`(보유 수량 `total_count`, V8) + 🆕 실제 호실 `rooms`(번호·층·점검 상태), 예약에 배정 호실 (LDP-82) |
| 객실 이미지 | - | `room_images.image_base64` (DB에 파일 저장) | ✏️ 저장소(MinIO · S3) + `object_key` 경로만 저장 (LDP-82) |
| 날짜별 재고 | `reservation_available` | `room_availabilities` (`is_available` O/X) | FK 추가, ✏️ 예약 수 `booked_count` + 판매 중지 `is_available` 분리 (V8) |
| 부대시설 신청 | `reservations.pool_access`·`lounge_access` | `reservation_facilities` (스냅샷) | FK 추가 |
| 예약 상태 | reserved, cancelled | + PENDING_PAYMENT, COMPLETED | + PAYMENT_FAILED, EXPIRED |
| 결제 | 메인 DB, FK 있음 | 메인 DB, FK 없음 | **결제 DB로 분리**, 멱등·Outbox·Inbox |
| FK | 관계마다 FK | 0건 (MSA 전환 때 제거) | 같은 서비스 안에서만 9개 |
| 챗봇 기록 | `chat_log` (MariaDB) | DynamoDB 2개 테이블 | 유지 (변경 여부는 미정) |
| 스키마 관리 | - | `synchronize: true` | Flyway |

## 결정 사항 · 확인 필요 · 후보

**결정 사항 (2026-10-08)**
- 승인 시각 컬럼은 기존 `paid_at`을 유지합니다. 설계 문서의 `approved_at`과 같은 의미입니다.
- 온프레미스 결제 DB는 **메인 DB VM**에 둡니다. 같은 MariaDB 안에 별도 DB로 분리하고, AWS에서는 별도 RDS로 분리합니다.

**결정 사항 (2026-10-13)**
- **DB 계정:** 앱은 root를 쓰지 않습니다. 메인 DB는 앱 전용 계정 `hotel_app`, 결제는 전용 계정 `payment_app` + 별도 DB `payment_db`(#35 적용). 메인 DB를 서비스별 계정으로 더 나누는 것은 후순위입니다.
- **`uk_approved_reservation` 포함 상태:** `APPROVED`, `REFUND_REQUESTED`, `REFUND_FAILED`, `REFUNDED` 4개 (#35 적용) → 🆕 `REFUND_MANUAL_REQUIRED` 추가 5개 (결제 V4, 10-22)
- **Flyway·스키마 관리 담당:** 백엔드(김좌형)
- **캐시 저장소:** Redis → Valkey

**결정 사항 (2026-10-19)**
- **객실 구조:** 객실 종류 `room_types` · 실제 호실 `rooms` 분리, 호실은 예약 시 자동 배정하지 않고 직원이 나중에 배정, 보유 수량 = ACTIVE 호실 수, 이미지는 `object_key`(경로)만 저장 (LDP-82 #161)
- **투숙 연장:** 새 예약 + 원래 예약과 연결(`linked_reservation_id`). 원래 예약을 취소하면 연장 예약도 함께 취소 (LDP-83 #162)
- **대리 예약:** 직원이 회원 대신 생성, 결제는 손님이 앱에서. 만든 직원 기록. 예약은 회원만 (LDP-83)
- **결제 마감:** 회원 당일 체크인 = 생성 + 30분 / 회원 이후 체크인 = 체크인 전날 자정 / 대리 예약 = 생성일 자정 / 최소 30분 보장 (LDP-83)
- **취소:** 손님은 본인 예약만, 직원은 모든 예약. 직원 취소는 취소 직원·사유 기록. 환불은 전액 (LDP-83)
- **회원 탈퇴:** 이용 예정 예약이 있으면 탈퇴 거절 (LDP-83)

**결정 사항 (2026-10-22)**
- **결제 수동 처리 상태:** 자동 재시도·조회로 끝나지 않은 결제는 `REFUND_MANUAL_REQUIRED`(환불 10회 실패)·`UNKNOWN_MANUAL_REQUIRED`(24시간 미확정)로 옮겨 자동 처리를 멈춘다. 관리자 알림 시스템은 만들지 않고 **상태로만 남긴다**. 손님이 끝난 예약에 취소를 다시 요청하면 응답으로 안내한다 (LDP-97, #236)
- **환불 요청 유실 방지:** 예약 쪽은 환불을 직접 부르지 않고 `pending_refunds`에 남긴 뒤 워커가 전달될 때까지 재시도한다 (LDP-97)

**확인 필요** (프로젝트를 진행하면서 정하고, ERD 보완은 새 Issue로 진행)
- [x] 실제 DB 컬럼 이름과 타입을 `SHOW CREATE TABLE`로 대조 → 10-15 로컬 DB(V1~V5)로 확인, 모두 일치. V6~V8은 PR마다 임시 DB에 Flyway 적용 후 컬럼 확인(10-15 · 10-16)
- [ ] `pg_webhook_inbox`·`payment_outbox`·🆕 `pending_refunds`(완료 건)의 보존 기간과 정리(삭제) 정책
- [ ] 🆕 수동 처리 상태(`REFUND_MANUAL_REQUIRED`·`UNKNOWN_MANUAL_REQUIRED`)를 PG 콘솔에서 처리한 뒤 DB 상태를 정리하는 절차

**후보 (3차 범위 미정)**
- ~~`notices` (공지사항, F23·F24)~~ → V12에서 구현 (LDP-147, API 명세 4.19)
- `policies` (이용·환불 규정, F14·F15): 지금은 프론트에 하드코딩
- 레스토랑 정보 (F22): ver4 때 다음 프로젝트로 넘김
- ~~`room_images` → S3 이전~~ → LDP-82에서 구조 확정(`object_key`), 메인 DB 서비스별 계정 분리 (지금은 메인 서비스가 `hotel_app` 하나를 공유)
- ~~`room_availabilities.is_available`이 예약으로 막힌 날과 관리자가 닫은 날을 구분하지 못함~~ → V8(#132)에서 해결: 예약은 `booked_count`, 판매 중지는 `is_available`
- ~~호실 관리 테이블~~ → LDP-82에서 구조 확정(`rooms` 호실, `reservations.room_id` 배정). 남은 후보: 호실 **기간 점검**(수리 3일 등, 지금은 상태값만), 예약 메모, 현장 추가 청구(포스팅)
- ~~연장 예약 연결~~ → LDP-83에서 확정(`reservations.linked_reservation_id`)
- 🆕 **예약 고객 정보 스냅샷** — `reservations`에 고객 이름·연락처 복사. 회원이 탈퇴해도 관리자가 예약 주인을 확인할 수 있게 (지금은 `user_id`만 있어서 탈퇴 후 알 수 없음)
- ~~회원 탈퇴 시 진행 중 예약 처리~~ → LDP-83에서 확정: 이용 예정 예약이 있으면 탈퇴 거절
- 🆕 **취소 수수료 규정** — 지금은 취소 시 전액 환불. 기간별 수수료가 필요하면 결제 쪽 부분 환불과 함께 검토
