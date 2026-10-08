# ERD

> 기준: 2차 Repository `develop` (4a944e8)의 TypeORM Entity 13개 + DynamoDB 2개 · 작성 2026-10-08 · 관련 Issue #13 (LDP-11)
> 컬럼 이름은 **코드 기준 실제 이름**입니다. 운영 DB `SHOW CREATE TABLE`로 최종 확인이 필요합니다.
> 🆕 = 3차 신규 제안 · ✏️ = 변경 제안 (팀 리뷰 전 초안)

## 설계 원칙

1. **FK는 같은 서비스가 가진 테이블끼리만 겁니다.** 서비스 경계를 넘는 참조(`user_id`, `room_id` 등)는 FK 없이 정수 컬럼으로만 저장하고, 정합성은 gRPC 검증과 점검 쿼리로 확인합니다. 나중에 서비스별로 DB를 쪼개도 깨지지 않게 하기 위함입니다.
2. **스냅샷:** 예약 시점의 값(`hotel_id`, `total_amount`, `facility_name`)은 복사해서 저장합니다. 원본이 바뀌어도 지난 예약은 바뀌지 않습니다.
3. **자격증명과 프로필 분리:** 비밀번호는 auth-service(`credentials`, `admin_credentials`), 이름·이메일은 user-service(`users`, `admins`)가 가집니다.

## ERD (개념)

### 전체 구성

```mermaid
flowchart LR
  subgraph MAIN["메인 DB (MariaDB · hotel_service)"]
    U["user-service<br/>users · deleted_user · admins"]
    A["auth-service<br/>credentials · admin_credentials"]
    H["hotel-service<br/>hotels · rooms · room_images<br/>facilities · room_availabilities"]
    B["booking-service<br/>reservations · reservation_facilities<br/>🆕 payment_result_inbox"]
  end
  subgraph PAY["결제 DB (분리 목표: 별도 RDS)"]
    P["payment-service<br/>payments · 🆕 payment_events"]
  end
  subgraph NOSQL["DynamoDB"]
    C["chat-bot-service<br/>ChatSessions · ChatMessages"]
  end
  R[("Redis<br/>Refresh Token")]
  B -- "결제 요청 (Private 엔드포인트)" --> P
  P -- "결제 결과 (SQS)" --> B
  A --- R
```

### 메인 DB

실선 = FK(추천) · 점선 = 참조만 (FK 없음)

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
    int original_id "users.id 값"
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
  hotels {
    int hotelId PK
    varchar name
    varchar address
    varchar phone_number
    text description "NULL 가능"
    datetime createdAt
    datetime updatedAt
  }
  rooms {
    int roomId PK
    int hotel_id FK
    varchar name
    int capacity
    text description "NULL 가능"
    datetime createdAt
    datetime updatedAt
  }
  room_images {
    int imageId PK
    int room_id FK
    varchar mime_type
    longtext image_base64 "개선 대상: S3로 이전"
    int sort_order "0 = 대표 사진"
    datetime createdAt
  }
  facilities {
    int facilityId PK
    int hotel_id FK
    varchar name
    int price
    datetime createdAt
    datetime updatedAt
  }
  room_availabilities {
    int room_id PK, FK
    date date PK
    int price
    boolean is_available "기본 true"
  }
  reservations {
    int reservationId PK
    int user_id "users.id 참조"
    int room_id "rooms.roomId 참조"
    int hotel_id "스냅샷, NULL 가능"
    date check_in_date
    date check_out_date
    int guest_count
    int total_amount "스냅샷"
    enum status "PENDING_PAYMENT / RESERVED / CANCELLED / COMPLETED"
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
  payment_result_inbox {
    int inbox_id PK "🆕"
    varchar event_id UK "결제 이벤트 ID, 중복 수신 방지"
    int reservation_id FK
    int payment_id "결제 DB, FK 없음"
    varchar result "APPROVED / FAILED / REFUNDED"
    text payload "SQS 메시지 원본"
    datetime received_at
    datetime processed_at "NULL = 미처리"
  }

  hotels ||--o{ rooms : "RESTRICT"
  hotels ||--o{ facilities : "RESTRICT"
  rooms ||--o{ room_images : "CASCADE"
  rooms ||--o{ room_availabilities : "CASCADE"
  reservations ||--o{ reservation_facilities : "RESTRICT"
  reservations ||--o{ payment_result_inbox : "RESTRICT"

  users ||..o| credentials : "참조"
  admins ||..o| admin_credentials : "참조"
  users ||..o{ reservations : "참조"
  rooms ||..o{ reservations : "참조"
  facilities ||..o{ reservation_facilities : "참조"
  users ||..o| deleted_user : "탈퇴 시 복사"
```

### 결제 DB (분리 목표)

```mermaid
erDiagram
  payments {
    int paymentId PK
    int reservation_id UK "✏️ UNIQUE 제안, 메인 DB 참조(FK 없음)"
    int user_id "메인 DB 참조(FK 없음)"
    enum provider "🆕 MOCK / TOSS"
    varchar payment_key UK "✏️ UNIQUE 제안"
    varchar approval_number
    int amount
    varchar payment_method
    enum status "paid / refunded + ✏️ pending / failed / refund_failed"
    text raw_response "🆕 PG 응답 원본(JSON)"
    datetime paid_at
    datetime createdAt
    datetime updatedAt
  }
  payment_events {
    int event_id PK "🆕"
    int payment_id FK
    varchar event_type "APPROVED / CANCELED / SQS_PUBLISHED"
    text payload "받거나 보낸 데이터 원본"
    datetime received_at
  }
  payments ||--o{ payment_events : "RESTRICT"
```

### DynamoDB · Redis

| 저장소 | 테이블 / 키 | 구조 |
|---|---|---|
| DynamoDB | `ChatSessions` | PK `sessionId`, GSI `userId-index`(회원별 세션 조회), `createdAt`·`updatedAt`(ISO 문자열) |
| DynamoDB | `ChatMessages` | PK `sessionId`, SK `messageId` = `{createdAt}#{UUID}` (시간순 정렬), `role`(USER / ASSISTANT), `content` |
| Redis | `refresh:{user\|admin}:{id}` | Refresh Token |
| Redis | `refresh:issuedAt:{type}:{id}` · `refresh:grace:{type}:{id}` | 발급 시각, 토큰 교체 직후 유예 토큰 |

## 테이블

### 회원·인증 (user-service / auth-service)

| 테이블 | 소유 | PK | UNIQUE | 비고 |
|---|---|---|---|---|
| `users` | user | `id` | `email` | `status=INACTIVE`가 되면 `deleted_user`로 옮기고 삭제 |
| `deleted_user` | user | `id` | - | 탈퇴 회원 백업. `original_id` = 탈퇴 전 `users.id` |
| `admins` | user | `id` | `email` | 고객 `users`와 별개 테이블 |
| `credentials` | auth | `id` | `userId` | 비밀번호 해시. 회원 1명당 1개 |
| `admin_credentials` | auth | `id` | `adminId` | 관리자 비밀번호 해시 |

### 호텔·객실 (hotel-service)

| 테이블 | PK | 참조 | 비고 |
|---|---|---|---|
| `hotels` | `hotelId` | - | |
| `rooms` | `roomId` | `hotel_id` → hotels **(FK 추천)** | |
| `room_images` | `imageId` | `room_id` → rooms **(FK 추천)** | 이미지를 base64로 `longtext`에 저장 → DB 비대화. S3 이전 검토 |
| `facilities` | `facilityId` | `hotel_id` → hotels **(FK 추천)** | 1인 1회 요금 |
| `room_availabilities` | (`room_id`, `date`) 복합 PK | `room_id` → rooms **(FK 추천)** | 날짜별 재고. 예약으로 막힌 날과 관리자가 닫은 날을 구분할 수 없음(알려진 한계) |

### 예약 (booking-service)

| 테이블 | PK | 참조 | 비고 |
|---|---|---|---|
| `reservations` | `reservationId` | `user_id`, `room_id` (FK 없음) | `hotel_id`, `total_amount`는 스냅샷 |
| `reservation_facilities` | `reservationFacilityId` | `reservation_id` → reservations **(FK 추천)**, `facility_id` (FK 없음) | `facility_name`, `total_amount`는 스냅샷 |
| 🆕 `payment_result_inbox` | `inbox_id` | `reservation_id` → reservations **(FK 추천)** | SQS로 받은 결제 결과 기록. `event_id` UNIQUE로 같은 메시지를 두 번 처리하지 않음 |

### 결제 (payment-service · 분리 대상)

| 테이블 | PK | 참조 | 비고 |
|---|---|---|---|
| `payments` | `paymentId` | `reservation_id`, `user_id` (FK 없음, 다른 DB) | ✏️ `reservation_id`·`payment_key` UNIQUE, `provider`·`raw_response` 추가, `status` 확장 제안 |
| 🆕 `payment_events` | `event_id` | `payment_id` → payments **(FK 추천)** | PG 웹훅 이력 + SQS 발행 기록(Outbox) |

### 결제 연동 흐름

```mermaid
sequenceDiagram
  participant B as booking-service (메인 DB)
  participant P as payment-service (결제 DB)
  participant Q as SQS
  B->>P: 결제 요청 (Private 엔드포인트)
  P->>P: payments 저장, payment_events 기록
  P->>Q: 결제 결과 발행 (event_id 포함)
  P->>P: payment_events에 SQS_PUBLISHED 기록
  Q->>B: 결제 결과 수신
  B->>B: payment_result_inbox 저장 (event_id 중복이면 무시)
  B->>B: reservations.status 변경 (RESERVED 등)
```

> 메인 → 결제 방향(환불·취소)도 SQS를 쓰는지는 **확인 필요**입니다.

## FK · Index 설계안

| # | 자식 → 부모 | ON DELETE | 이유 |
|---|---|---|---|
| 1 | `rooms.hotel_id` → `hotels.hotelId` | RESTRICT | 객실이 남은 호텔은 삭제 불가 |
| 2 | `facilities.hotel_id` → `hotels.hotelId` | RESTRICT | 시설이 남은 호텔은 삭제 불가 |
| 3 | `room_images.room_id` → `rooms.roomId` | CASCADE | 객실을 지우면 사진도 삭제 |
| 4 | `room_availabilities.room_id` → `rooms.roomId` | CASCADE | 객실을 지우면 날짜별 재고도 삭제 |
| 5 | `reservation_facilities.reservation_id` → `reservations.reservationId` | RESTRICT | 예약은 금전 기록이라 삭제하지 않음 |
| 6 | `payment_result_inbox.reservation_id` → `reservations.reservationId` | RESTRICT | 같은 이유 |
| 7 | `payment_events.payment_id` → `payments.paymentId` | RESTRICT | 결제 이력 보존 |

FK 없이 Index만 두는 참조 (서비스 경계를 넘음):

| 컬럼 | Index |
|---|---|
| `reservations.user_id` | 일반 Index (내 예약 조회) |
| `reservations.room_id`, `check_in_date` | 복합 Index (객실별 기간 조회) |
| `payments.reservation_id` | UNIQUE (예약 1건 = 결제 1건) |
| `payments.payment_key` | UNIQUE (PG 결제 식별자 중복 방지) |
| `payments.user_id` | 일반 Index |

> ⚠️ 현재는 `synchronize: true`라서, Entity에 선언되지 않은 FK는 서비스가 시작될 때 TypeORM이 **삭제합니다**. FK와 Index는 아래 Flyway 전환 이후에 적용합니다.

## 마이그레이션

**현재:** 5개 서비스 모두 TypeORM `synchronize: true`, `logging: true` (주석에는 "Dev에서만"이라고 적혀 있지만 환경 구분 없이 운영에도 적용됨). Migration 기록이 없습니다.

**목표:** Flyway 기반 마이그레이션. 서비스는 `synchronize: false`로 바꾸고, 스키마는 Flyway만 바꿉니다.

| 순서 | 단계 | 내용 |
|---|---|---|
| 0 | 고아 데이터 점검 | FK를 걸 관계마다 `LEFT JOIN ... WHERE 부모 IS NULL`로 깨진 데이터가 있는지 확인 |
| 1 | db-migration (ArgoCD PreSync) | Flyway로 스키마를 먼저 적용. 실패하면 배포를 중단 |
| 2 | db-seed (dev 전용) | 기존 `seed.ts`로 샘플 데이터 입력 (여러 번 실행해도 결과가 같게) |
| 3 | 서비스 배포 | `synchronize: false` |

| 버전 | 내용 |
|------|------|
| V1 | 현재 운영 스키마 기준선 (`flyway baseline`) |
| V2 | FK 1~5 + Index 추가 (메인 DB) |
| V3 | `payment_result_inbox` 생성 (메인 DB) |
| (결제 DB) V1 · V2 | 기준선 / `payments` 컬럼 추가·UNIQUE + `payment_events` 생성 |

> 버전 번호와 파일 이름은 팀 규칙에 맞춰 조정합니다. SQL에서는 실제 컬럼 이름(예: `payments(paymentId)`)을 써야 합니다.

## 알려진 개선 과제

- 모든 서비스가 같은 DB(`hotel_service`)를 같은 root 계정으로 사용 → 서비스별 계정 분리
- `@Index` 0건, 컬럼 이름 snake_case / camelCase 혼용
- `room_images` base64 저장 → S3 이전 검토
- `room_availabilities.is_available`가 예약으로 막힌 날과 관리자가 닫은 날을 구분하지 못함
