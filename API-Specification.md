# API 명세서 — Team04 호텔 예약 서비스

| 항목 | 내용 |
|------|------|
| 서비스 | AuthService, UserService, HotelService, BookingService, PaymentService, ChatBotService (NestJS MSA — api-gateway가 REST로 공개, 서비스 간은 gRPC) |
| 인증 | JWT Bearer 토큰(`Authorization: Bearer <accessToken>`). 리프레시 토큰은 httpOnly 쿠키(`refreshToken`/관리자는 `adminRefreshToken`)로 별도 발급. 인증 불필요: 회원가입/로그인/호텔·객실 조회/챗봇 메시지 전송(토큰은 선택) |
| Base URL (로컬) | `http://localhost:3000` |
| 데이터 형식 | JSON (`Content-Type: application/json`) |

이 문서는 [GitLab REST API 문서화 스타일가이드](https://docs.gitlab.com/development/documentation/restful_api_styleguide/)의 형식(요청 속성 표 → cURL 예시 → JSON 응답)을 따릅니다.

> **변경 이력**
> - 2026-10-14: 결제 준비·승인 API 추가(5.8, 5.9), 결제 API 실패 응답 형식(5.10), 예약 응답에 결제 필드 추가(5.1), 예약·결제 상태값 갱신, 6.1 `POST /api/payments` 제거 예정 표시, 6.6 결제 결과 이벤트 4종으로 정리, 헬스체크(1장) 실제 구현 반영 — 2026-10-13 백엔드·프론트 합의 기준

이 문서 확인 시, 클로드코드로 제작한 두 문서 참고 바랍니다.
(https://claude.ai/artifact/3cYV6MUEyJcLrGXi6Khqkc)
(https://claude.ai/artifact/QN7hab9shEHywgYSGVbKrp)


---

## 공통 규칙
실패 응답 목표 형식:
```json
{
  "error": "사용자에게 보여줄 메시지",
  "code": "ERROR_CODE"
}
```

> ⚠️ **현재 실제 구현은 이 형식을 따르지 않습니다.** NestJS 기본 예외 필터가 반환하는 아래 형태 그대로 나갑니다. 이 문서의 모든 에러 응답 예시는 **실제 구현 기준**입니다. 공통 규칙대로 통일하려면 전역 예외 필터 추가가 필요합니다(Night Audit 302번 "에러 응답 표준화"와 동일 이슈).
> ```json
> {
>   "statusCode": 404,
>   "message": "존재하지 않는 호텔입니다.",
>   "error": "Not Found"
> }
> ```

- 날짜는 `YYYY-MM-DD`, 일시는 ISO 8601(UTC) 형식을 따른다.
- 관리자 전용 API는 `Authorization` 헤더가 **관리자 토큰**이어야 한다(고객 토큰으로 호출 시 403).

---

## 1. Health Check

모든 서비스에 `GET /health`가 있습니다(LDP-29). docker compose `healthcheck`와 쿠버네티스 probe가 주기적으로 호출합니다.
DB·Redis 같은 외부 의존성은 확인하지 않습니다 — DB가 잠깐 끊겼다고 모든 서비스가 한꺼번에 재시작되는 것을 막기 위함입니다.

| 서비스 | 헬스체크 주소 | 비고 |
|---|---|---|
| api-gateway | `GET http://<host>:3000/health` | 외부 공개 포트와 같음 |
| pg-mock-service | `GET http://<host>:3007/health` | |
| user / hotel / booking / payment / chat-bot / auth | `GET http://<host>:3101~3106/health` | gRPC 전용 서비스라 **gRPC 포트 + 100**에 헬스체크용 HTTP 포트를 따로 엶 (user 3101, hotel 3102, booking 3103, payment 3104, chat-bot 3105, auth 3106). 컨테이너·파드 내부 확인용이라 외부에 노출하지 않음 |

```shell
curl --request GET \
  --url "http://localhost:3000/health"
```

**응답 (200 OK)**
```json
{
  "status": "ok"
}
```

> 기존 서비스별 `GET /api/{service}/hello` 엔드포인트도 그대로 남아 있습니다(api-gateway → 각 서비스 gRPC 연결 확인용).

---

## 2. AuthService API

### 2.1 `POST /api/auth/register` — 신규 회원가입
인증 불필요. user-service에 프로필 생성 + 비밀번호 해시 저장 후 토큰 발급.

**요청 속성**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `email` | body | string | Y | 로그인 이메일 |
| `password` | body | string | Y | 비밀번호 |
| `name` | body | string | Y | 이름 |
| `phoneNumber` | body | string | Y | 전화번호 |

```shell
curl --request POST \
  --url "http://localhost:3000/api/auth/register" \
  --header "Content-Type: application/json" \
  --data '{
    "email": "user@example.com",
    "password": "password123",
    "name": "홍길동",
    "phoneNumber": "010-1234-5678"
  }'
```

**응답 (201 Created)**
```json
{
  "accessToken": "eyJhbGciOi...",
  "userId": 1,
  "email": "user@example.com",
  "name": "홍길동",
  "role": "USER"
}
```

**응답 (400) — 유효성 검사 실패**
```json
{
  "statusCode": 400,
  "message": ["email must be an email"],
  "error": "Bad Request"
}
```

---

### 2.2 `POST /api/auth/login` — 로그인
인증 불필요.

**요청 속성**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `email` | body | string | Y | 이메일 |
| `password` | body | string | Y | 비밀번호 |

```shell
curl --request POST \
  --url "http://localhost:3000/api/auth/login" \
  --header "Content-Type: application/json" \
  --data '{
    "email": "user@example.com",
    "password": "password123"
  }'
```

**응답 (200 OK)**: 2.1과 동일한 형태(`accessToken`, `userId`, `email`, `name`, `role`)

**응답 (401) — 비밀번호 불일치**
```json
{
  "statusCode": 401,
  "message": "이메일 또는 비밀번호가 일치하지 않습니다.",
  "error": "Unauthorized"
}
```

---

### 2.3 `POST /api/auth/admin/login` — 관리자 로그인
인증 불필요. 요청/응답 형태는 2.2와 동일하나 `role`이 `"ADMIN"`으로 내려오고, 리프레시 토큰이 `adminRefreshToken` 쿠키로 발급됨.

```shell
curl --request POST \
  --url "http://localhost:3000/api/auth/admin/login" \
  --header "Content-Type: application/json" \
  --data '{
    "email": "admin@example.com",
    "password": "ChangeMe123!"
  }'
```

---

### 2.4 `POST /api/auth/refresh` — 토큰 재발급 (고객)
인증 불필요(쿠키의 `refreshToken` 사용). 요청 바디 없음.

```shell
curl --request POST \
  --url "http://localhost:3000/api/auth/refresh" \
  --cookie "refreshToken=<refreshToken>"
```

**응답 (200 OK)**: 새 `accessToken` 반환

**응답 (401) — 쿠키 없음/만료/로그아웃됨**
```json
{
  "statusCode": 401,
  "message": "유효하지 않거나 만료된 토큰입니다.",
  "error": "Unauthorized"
}
```

---

### 2.5 `POST /api/auth/admin/refresh` — 토큰 재발급 (관리자)
2.4와 동일하되 `adminRefreshToken` 쿠키 사용.

---

### 2.6 `POST /api/auth/logout` — 로그아웃
인증 필요(User). 요청 바디 없음.

```shell
curl --request POST \
  --url "http://localhost:3000/api/auth/logout" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**
```json
{
  "success": true
}
```

---

### 2.7 `PATCH /api/auth/password` — 비밀번호 변경
인증 필요(User).

**요청 속성**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `currentPassword` | body | string | Y | 현재 비밀번호 |
| `newPassword` | body | string | Y | 새 비밀번호 |

```shell
curl --request PATCH \
  --url "http://localhost:3000/api/auth/password" \
  --header "Authorization: Bearer <accessToken>" \
  --header "Content-Type: application/json" \
  --data '{
    "currentPassword": "password123",
    "newPassword": "newPassword456"
  }'
```

**응답 (200 OK)**
```json
{
  "success": true
}
```

**응답 (401) — 현재 비밀번호 불일치**
```json
{
  "statusCode": 401,
  "message": "현재 비밀번호가 일치하지 않습니다.",
  "error": "Unauthorized"
}
```

---

## 3. UserService API

### 3.1 `GET /api/users` — 전체 회원 목록 조회
인증 필요(Admin).

```shell
curl --request GET \
  --url "http://localhost:3000/api/users" \
  --header "Authorization: Bearer <adminAccessToken>"
```

**응답 (200 OK)**
```json
{
  "users": [
    {
      "id": 1,
      "email": "user@example.com",
      "name": "홍길동",
      "phoneNumber": "010-1234-5678",
      "role": "USER",
      "status": "ACTIVE"
    }
  ]
}
```

---

### 3.2 `GET /api/users/me` — 내 정보 조회
인증 필요(User).

```shell
curl --request GET \
  --url "http://localhost:3000/api/users/me" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**
```json
{
  "id": 1,
  "email": "user@example.com",
  "name": "홍길동",
  "phoneNumber": "010-1234-5678",
  "role": "USER",
  "status": "ACTIVE"
}
```

---

### 3.3 `PUT /api/users/me` — 내 정보 수정
인증 필요(User).

**요청 속성**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `name` | body | string | Y | 이름 |
| `phoneNumber` | body | string | Y | 전화번호 |

```shell
curl --request PUT \
  --url "http://localhost:3000/api/users/me" \
  --header "Authorization: Bearer <accessToken>" \
  --header "Content-Type: application/json" \
  --data '{
    "name": "홍길동",
    "phoneNumber": "010-9999-8888"
  }'
```

**응답 (200 OK)**: 3.2와 동일한 형태

---

### 3.4 `DELETE /api/users/me` — 회원 탈퇴
인증 필요(User). 요청 바디 없음. `users`에서 제거되고 `deleted_user`로 이관.

```shell
curl --request DELETE \
  --url "http://localhost:3000/api/users/me" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**
```json
{
  "success": true
}
```

> ⚠️ 진행 중인 예약이 있어도 확인 없이 탈퇴됩니다 — 알려진 개선 과제.

---

### 3.5 `GET /api/users/{userId}` — 특정 회원 조회
인증 필요(Admin).

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `userId` | path | number | Y | 조회할 회원 ID |

```shell
curl --request GET \
  --url "http://localhost:3000/api/users/1" \
  --header "Authorization: Bearer <adminAccessToken>"
```

**응답 (200 OK)**: 3.2와 동일한 형태

**응답 (404)**
```json
{
  "statusCode": 404,
  "message": "존재하지 않는 유저입니다.",
  "error": "Not Found"
}
```

---

## 4. HotelService API

### 4.1 `GET /api/hotels` — 전체 호텔 목록
인증 불필요.

```shell
curl --request GET \
  --url "http://localhost:3000/api/hotels"
```

**응답 (200 OK)**
```json
{
  "hotels": [
    {
      "hotelId": 1,
      "name": "르메르디앙 서울",
      "address": "서울시 강남구 테헤란로 123",
      "phoneNumber": "02-1234-5678",
      "description": "도심 속 5성급 호텔"
    }
  ]
}
```

---

### 4.2 `GET /api/hotels/{hotelId}` — 호텔 상세
인증 불필요.

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `hotelId` | path | number | Y | 호텔 PK |

```shell
curl --request GET \
  --url "http://localhost:3000/api/hotels/1"
```

**응답 (200 OK)**: 4.1의 항목 1개 형태

**응답 (404)**
```json
{
  "statusCode": 404,
  "message": "존재하지 않는 호텔입니다.",
  "error": "Not Found"
}
```

---

### 4.3 `PUT /api/hotels/{hotelId}` — 호텔 정보 수정
인증 필요(Admin).

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `hotelId` | path | number | Y | 호텔 PK |
| `name` | body | string | Y | 호텔명 |
| `address` | body | string | Y | 주소 |
| `phoneNumber` | body | string | Y | 전화번호 |
| `description` | body | string | N | 소개 |

```shell
curl --request PUT \
  --url "http://localhost:3000/api/hotels/1" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{
    "name": "르메르디앙 서울",
    "address": "서울시 강남구 테헤란로 123",
    "phoneNumber": "02-1234-5678",
    "description": "도심 속 5성급 호텔입니다."
  }'
```

**응답 (200 OK)**: 4.1의 항목 1개 형태

---

### 4.4 `GET /api/hotels/{hotelId}/rooms` — 전체 객실 조회
인증 불필요.

```shell
curl --request GET \
  --url "http://localhost:3000/api/hotels/1/rooms"
```

**응답 (200 OK)**
```json
{
  "rooms": [
    {
      "roomId": 1,
      "hotelId": 1,
      "name": "디럭스 더블룸",
      "capacity": 2,
      "description": "시티뷰를 갖춘 넓은 더블룸",
      "images": [
        {
          "imageId": 1,
          "mimeType": "image/jpeg",
          "imageBase64": "/9j/4AAQSkZJRg...",
          "sortOrder": 0
        }
      ]
    }
  ]
}
```

---

### 4.5 `POST /api/hotels/{hotelId}/rooms` — 신규 객실 등록
인증 필요(Admin).

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `hotelId` | path | number | Y | 호텔 PK |
| `name` | body | string | Y | 객실명 |
| `capacity` | body | number | Y | 최대 인원 |
| `description` | body | string | N | 설명 |
| `images` | body | array | N | `{mimeType, imageBase64}[]` |

```shell
curl --request POST \
  --url "http://localhost:3000/api/hotels/1/rooms" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{
    "name": "디럭스 더블룸",
    "capacity": 2,
    "description": "시티뷰를 갖춘 넓은 더블룸입니다.",
    "images": [
      { "mimeType": "image/jpeg", "imageBase64": "/9j/4AAQSkZJRg..." }
    ]
  }'
```

**응답 (201 Created)**: 4.4의 항목 1개 형태

---

### 4.6 `GET /api/hotels/{hotelId}/rooms/search` — 예약 가능 객실 검색
인증 불필요.

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `hotelId` | path | number | Y | 호텔 PK |
| `checkIn` | query | string | Y | 체크인(포함) |
| `checkOut` | query | string | Y | 체크아웃(제외) |
| `guests` | query | number | Y | 인원수 |

```shell
curl --request GET \
  --url "http://localhost:3000/api/hotels/1/rooms/search?checkIn=2026-09-01&checkOut=2026-09-03&guests=2"
```

**응답 (200 OK)**
```json
{
  "results": [
    {
      "room": { "roomId": 1, "hotelId": 1, "name": "디럭스 더블룸", "capacity": 2 },
      "minPrice": 100000
    }
  ]
}
```

---

### 4.7 `GET /api/hotels/{hotelId}/rooms/{roomId}` — 객실 상세
인증 불필요.

```shell
curl --request GET \
  --url "http://localhost:3000/api/hotels/1/rooms/1"
```

**응답 (200 OK)**: 4.4의 항목 1개 형태

**응답 (404)**
```json
{
  "statusCode": 404,
  "message": "존재하지 않는 객실입니다.",
  "error": "Not Found"
}
```

---

### 4.8 `PUT /api/hotels/{hotelId}/rooms/{roomId}` — 객실 수정
인증 필요(Admin). `images`는 항상 전체 교체됩니다 — 기존 이미지를 유지하려면 요청 바디에 그대로 포함해서 다시 보내야 합니다. 요청/응답 형태는 4.5와 동일.

```shell
curl --request PUT \
  --url "http://localhost:3000/api/hotels/1/rooms/1" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{
    "name": "디럭스 더블룸",
    "capacity": 2,
    "description": "시티뷰를 갖춘 넓은 더블룸입니다.",
    "images": [
      { "mimeType": "image/jpeg", "imageBase64": "/9j/4AAQSkZJRg..." }
    ]
  }'
```

---

### 4.9 `DELETE /api/hotels/{hotelId}/rooms/{roomId}` — 객실 삭제
인증 필요(Admin). 연관된 이미지·예약 가능일도 함께 삭제됩니다.

```shell
curl --request DELETE \
  --url "http://localhost:3000/api/hotels/1/rooms/1" \
  --header "Authorization: Bearer <adminAccessToken>"
```

**응답 (200 OK)**
```json
{
  "success": true
}
```

---

### 4.10 `GET /api/hotels/{hotelId}/rooms/{roomId}/availability` — 예약 가능 여부·가격 조회
인증 불필요.

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `startDate` | query | string | Y | 조회 시작일(포함) |
| `endDate` | query | string | Y | 조회 종료일(포함) |

```shell
curl --request GET \
  --url "http://localhost:3000/api/hotels/1/rooms/1/availability?startDate=2026-08-20&endDate=2026-08-22"
```

**응답 (200 OK)**
```json
{
  "hotelId": 1,
  "roomId": 1,
  "startDate": "2026-08-20",
  "endDate": "2026-08-22",
  "isAvailable": true,
  "availabilities": [
    { "date": "2026-08-20", "isAvailable": true, "price": 100000 },
    { "date": "2026-08-21", "isAvailable": true, "price": 100000 }
  ]
}
```

---

## 5. BookingService API

### 5.1 `GET /api/bookings` — 전체 예약 목록
인증 필요(Admin).

```shell
curl --request GET \
  --url "http://localhost:3000/api/bookings" \
  --header "Authorization: Bearer <adminAccessToken>"
```

**응답 (200 OK)**
```json
{
  "bookings": [
    {
      "reservationId": 1,
      "userId": 1,
      "roomId": 1,
      "checkInDate": "2026-08-16",
      "checkOutDate": "2026-08-20",
      "totalAmount": 400000,
      "status": "PENDING_PAYMENT",
      "guestCount": 2,
      "hotelId": 1,
      "paymentDueAt": "2026-08-16T10:30:00Z",
      "lastPaymentAttemptStatus": "FAILED"
    }
  ]
}
```

**예약 항목 필드 (5.1~5.3, 5.5, 5.6 공통)**

| 필드 | 타입 | 설명 |
|---|---|---|
| `status` | string | 예약 상태 (아래 표) |
| `paymentDueAt` | string \| null | 🆕 결제 마감 시각(예약 생성 + 30분, ISO 8601). 이 시각이 지나면 결제할 수 없고 만료 배치가 `EXPIRED`로 바꿈 |
| `lastPaymentAttemptStatus` | string \| null | 🆕 가장 최근 결제 시도 상태 `REQUESTED`(결제창 진행 중) / `SUCCEEDED` / `FAILED`. 결제를 시도한 적 없으면 `null` |

| 예약 `status` | 의미 | 재고 |
|---|---|---|
| `PENDING_PAYMENT` | 결제 대기. 결제에 실패해도 `paymentDueAt` 전까지 재시도 가능 | 잡힘 |
| `RESERVED` | 결제 승인, 예약 확정 | 잡힘 |
| 🆕 `PAYMENT_FAILED` | 재시도 불가 실패 (금액 위변조, 최대 시도 5회 초과) | 반환 |
| 🆕 `EXPIRED` | 30분 안에 결제가 끝나지 않음 | 반환 |
| `CANCELLED` | 사용자 취소. 환불은 결제 쪽에서 진행 | 반환 |
| `COMPLETED` | 체크아웃 완료 | - |

---

### 5.2 `POST /api/bookings` — 예약 생성
인증 필요(User). hotel-service에 재고 확인+선점을 요청하고 `PENDING_PAYMENT`로 저장합니다. 🆕 `paymentDueAt`을 생성 시각 + 30분으로 채웁니다.

**요청 속성**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `roomId` | body | number | Y | 객실 PK |
| `hotelId` | body | number | Y | 호텔 PK |
| `checkInDate` | body | string | Y | 체크인 |
| `checkOutDate` | body | string | Y | 체크아웃 |
| `guestCount` | body | number | Y | 투숙 인원 |
| `poolGuestCount` | body | number | N | 수영장 이용 인원 |
| `loungeGuestCount` | body | number | N | 라운지 이용 인원 |

```shell
curl --request POST \
  --url "http://localhost:3000/api/bookings" \
  --header "Authorization: Bearer <accessToken>" \
  --header "Content-Type: application/json" \
  --data '{
    "roomId": 1,
    "hotelId": 1,
    "checkInDate": "2026-08-16",
    "checkOutDate": "2026-08-20",
    "guestCount": 2,
    "poolGuestCount": 0,
    "loungeGuestCount": 0
  }'
```

**응답 (201 Created)**: 5.1의 항목 1개 형태

**응답 (404) — 예약 불가**
```json
{
  "statusCode": 404,
  "message": "예약 불가능한 날짜가 포함되어 있습니다.",
  "error": "Not Found"
}
```

---

### 5.3 `GET /api/bookings/me` — 내 예약 목록
인증 필요(User).

```shell
curl --request GET \
  --url "http://localhost:3000/api/bookings/me" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**: 5.1과 동일한 형태(본인 예약만)

> 🆕 결제 결과 화면은 결제 승인(5.9) 뒤 이 API를 **1초 간격, 최대 10초** 재조회해서 `status`가 `RESERVED`(완료) / `PAYMENT_FAILED`·`EXPIRED`(실패)로 바뀌는지 확인합니다. 결제 승인 응답은 즉시 오지만, 예약 확정은 결제 결과 이벤트(6.6)로 보통 1초 안에 따라옵니다.

---

### 5.4 `GET /api/bookings/hotels/{hotelId}/stats` — 호텔별 오늘자 예약 지표
인증 필요(Admin).

```shell
curl --request GET \
  --url "http://localhost:3000/api/bookings/hotels/1/stats" \
  --header "Authorization: Bearer <adminAccessToken>"
```

**응답 (200 OK)**
```json
{
  "checkInsToday": 3,
  "checkOutsToday": 2,
  "occupiedRoomsToday": 5,
  "newReservationsToday": 4,
  "cancellationsToday": 1,
  "revenueToday": 1200000
}
```

> 점유율 분모(총 객실 수)는 포함되지 않음 — `GET /api/hotels/:hotelId/rooms` 결과와 같이 써야 함.

---

### 5.5 `GET /api/bookings/{userId}` — 특정 회원 예약 목록
인증 필요(Admin). 응답은 5.1과 동일한 형태.

```shell
curl --request GET \
  --url "http://localhost:3000/api/bookings/1" \
  --header "Authorization: Bearer <adminAccessToken>"
```

---

### 5.6 `PUT /api/bookings/{reservationId}` — 예약 취소
인증 필요(User). 요청 바디 없음. hotel-service에 재고 복구 + payment-service에 환불 요청.

> 🆕 환불은 결제 쪽에서 비동기로 진행됩니다. 이 API는 예약이 `CANCELLED`가 된 것까지만 응답하고, 환불 진행 상태(`REFUND_REQUESTED` → `REFUNDED` / `REFUND_FAILED`)는 결제 내역 API(6.3, 6.5)의 `status`로 확인합니다.

```shell
curl --request PUT \
  --url "http://localhost:3000/api/bookings/1" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**: 5.1의 항목 1개 형태(`status: "CANCELLED"`)

**응답 (409) — 이미 취소/완료**
```json
{
  "statusCode": 409,
  "message": "이미 취소되었거나 완료된 예약입니다.",
  "error": "Conflict"
}
```

---

### 5.7 `GET /api/bookings/{reservationId}/facilities` — 부대시설 이용 내역
인증 필요(User).

```shell
curl --request GET \
  --url "http://localhost:3000/api/bookings/1/facilities" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**
```json
{
  "reservationFacilities": [
    {
      "reservationFacilityId": 1,
      "reservationId": 1,
      "facilityId": 2,
      "guestCount": 2,
      "totalAmount": 40000,
      "facilityName": "실내수영장"
    }
  ]
}
```

---

### 5.8 🆕 `POST /api/bookings/{reservationId}/payment-attempts` — 결제 준비
인증 필요(User). 요청 바디 없음. 본인 예약만 가능합니다.

"결제하기"를 누를 때 호출합니다. booking-service가 예약을 검증한 뒤 **결제 시도(`payment_attempts`)를 새로 기록**하고, 토스 결제창에 넘길 주문번호와 금액을 돌려줍니다.

- 호출할 때마다 **새 시도와 새 `orderId`**가 만들어집니다. 재결제해도 토스 주문번호가 이전 시도와 충돌하지 않습니다.
- 금액은 **서버가 예약 정보로 계산한 값**만 씁니다. 프론트는 받은 `amount`를 그대로 토스 결제창에 넘깁니다.
- 멱등 키(`idempotency_key`)는 서버가 시도마다 만들어 결제 서버 호출에 씁니다. 프론트는 만들거나 보낼 필요가 없습니다.
- 검증: 본인 예약 / 예약 `status = PENDING_PAYMENT` / `paymentDueAt` 이전 / 이 예약의 결제 시도 **5회 미만**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `reservationId` | path | number | Y | 예약 PK |

```shell
curl --request POST \
  --url "http://localhost:3000/api/bookings/1/payment-attempts" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (201 Created)**
```json
{
  "orderId": "rsv1-9f2c4a7e1b3d",
  "amount": 400000,
  "orderName": "호텔 예약 #1",
  "paymentDueAt": "2026-08-16T10:30:00Z"
}
```

| 필드 | 설명 |
|---|---|
| `orderId` | 이번 시도의 주문번호(`payment_attempts.pg_order_id`). 토스 규칙에 맞춰 영문·숫자·`-`·`_` 6~64자 |
| `amount` | 결제 금액(원). 예약 `totalAmount` |
| `orderName` | 토스 결제창에 표시할 주문명 |
| `paymentDueAt` | 결제 마감 시각. 화면에 남은 시간 표시용 |

**실패 응답** (형식은 5.10)

| 상태 | `code` | 상황 |
|---|---|---|
| 403 | `NOT_RESERVATION_OWNER` | 본인 예약이 아님 |
| 404 | `RESERVATION_NOT_FOUND` | 예약이 없음 |
| 409 | `INVALID_RESERVATION_STATUS` | 예약이 `PENDING_PAYMENT`가 아님 (이미 결제·취소·만료 등) |
| 409 | `PAYMENT_DUE_EXPIRED` | `paymentDueAt`이 지남 |
| 409 | `MAX_PAYMENT_ATTEMPTS_EXCEEDED` | 이 예약의 결제 시도가 이미 5회 |

---

### 5.9 🆕 `POST /api/bookings/{reservationId}/payment-attempts/confirm` — 결제 승인
인증 필요(User). 본인 예약만 가능합니다.

토스 결제창이 성공 URL(`/reservation/payment/success`)로 돌려보내면, 거기 붙어 온 `paymentKey`·`orderId`·`amount`를 **그대로** 보냅니다. booking-service가 시도와 금액을 대조한 뒤 payment-service에 승인을 요청하고(멱등 키 포함), 결과를 바로 돌려줍니다.

- **금액이 5.8에서 받은 금액과 다르면 거절**합니다(위변조). 이 경우 재시도할 수 없고 예약이 `PAYMENT_FAILED`가 됩니다.
- **같은 `orderId`로 다시 호출하면 처음 결과를 그대로** 돌려줍니다. 성공 화면 새로고침, 중복 클릭에도 결제는 1건입니다.
- 결제 결과(승인·거절·확인 중)는 모두 **200**으로 내려가고 `result`로 구분합니다. 요청 자체가 잘못된 경우만 4xx입니다.
- **MOCK 모드**: 결제 서버가 `PAYMENT_PROVIDER=MOCK`이면 토스 결제창 없이 이 API를 바로 호출합니다. 이때 `paymentKey`는 `mock_{orderId}`로 보내고, 서버는 pg-mock-service로 승인합니다(부하 테스트용). 프론트는 `VITE_PAYMENT_MODE`를 서버와 같은 값으로 맞춥니다.

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `reservationId` | path | number | Y | 예약 PK |
| `paymentKey` | body | string | Y | 토스가 발급한 결제 키 (MOCK: `mock_{orderId}`) |
| `orderId` | body | string | Y | 5.8에서 받은 주문번호 |
| `amount` | body | number | Y | 5.8에서 받은 금액 |

```shell
curl --request POST \
  --url "http://localhost:3000/api/bookings/1/payment-attempts/confirm" \
  --header "Authorization: Bearer <accessToken>" \
  --header "Content-Type: application/json" \
  --data '{
    "paymentKey": "tgen_20260816100003abcd",
    "orderId": "rsv1-9f2c4a7e1b3d",
    "amount": 400000
  }'
```

**응답 (200 OK) — 승인**
```json
{
  "result": "APPROVED",
  "retryable": false,
  "message": "결제가 승인되었습니다."
}
```

**응답 (200 OK) — 거절 (재시도 가능)**
```json
{
  "result": "FAILED",
  "retryable": true,
  "code": "PAYMENT_DECLINED",
  "message": "카드 승인이 거절되었습니다. 다른 결제수단으로 다시 시도해 주세요."
}
```

| `result` | 의미 | 화면 처리 |
|---|---|---|
| `APPROVED` | 결제 승인 완료 | "결제 확정 처리 중" → 5.3 재조회로 `RESERVED` 확인 후 완료 화면 |
| `FAILED` + `retryable: true` | 카드 거절 등. 예약은 `PENDING_PAYMENT` 그대로 | "다시 결제하기" (5.8부터 다시, `paymentDueAt`까지) |
| `FAILED` + `retryable: false` | 재시도 불가 (5번째 시도 실패 등). 예약이 `PAYMENT_FAILED`, 재고 반환 | 재시도 불가 안내 |
| `UNKNOWN` | PG 응답 지연·타임아웃. 결제 서버가 토스 조회로 확정함 | "결제 확인 중", 결제 버튼 막기, 5.3 재조회 |
| `PROCESSING` | 같은 주문이 이미 처리 중 | `UNKNOWN`과 같음 |

`code` (`result: FAILED`일 때만)

| `code` | `retryable` | 상황 |
|---|---|---|
| `PAYMENT_DECLINED` | true | 카드 거절·잔액 부족 등 PG가 거절 |
| `MAX_PAYMENT_ATTEMPTS_EXCEEDED` | false | 5번째 시도까지 실패 → 예약 `PAYMENT_FAILED` |

**실패 응답** (형식은 5.10)

| 상태 | `code` | 상황 |
|---|---|---|
| 400 | (ValidationPipe 기본) | 필수 값 누락·형식 오류 |
| 403 | `NOT_RESERVATION_OWNER` | 본인 예약이 아님 |
| 404 | `PAYMENT_ATTEMPT_NOT_FOUND` | 이 예약에 해당 `orderId` 시도가 없음 |
| 409 | `AMOUNT_MISMATCH` | 금액이 5.8 응답과 다름 → 시도 `FAILED`, 예약 `PAYMENT_FAILED` (`retryable: false`) |
| 409 | `INVALID_RESERVATION_STATUS` | 예약이 `PENDING_PAYMENT`가 아님 |
| 409 | `PAYMENT_DUE_EXPIRED` | `paymentDueAt`이 지남 |

---

### 5.10 🆕 결제 API 실패 응답 형식 (5.8, 5.9)

기존 NestJS 기본 형식에 `code`(오류 종류)와 `retryable`(같은 예약으로 다시 결제할 수 있는지)을 더합니다. 프론트는 `code`로 안내 문구를 고르고, `message`는 그대로 보여줘도 됩니다.

```json
{
  "statusCode": 409,
  "error": "Conflict",
  "code": "PAYMENT_DUE_EXPIRED",
  "message": "결제 가능 시간이 지났습니다. 예약을 다시 진행해 주세요.",
  "retryable": false
}
```

> `code` 목록은 #37(LDP-25) 구현과 프론트 연결(PR #86) 과정에서 추가될 수 있습니다. 바뀌면 이 표를 먼저 고칩니다.

---

## 6. PaymentService API — 토스페이먼츠 연동 · 결제 VPC 분리 반영

> **변경 요약**(2026-10-08 회의 확정): 결제는 별도 VPC(prod)/별도 VM+Tailscale ACL(dev)로 분리됩니다. 메인→결제는 PrivateLink로 직접 호출, 결제→메인은 새 연결 없이 **SQS 이벤트**만 발행합니다. 환불도 결제 요청과 동일하게 SQS 사용. 외부 PG 웹훅은 api-gateway가 아니라 **결제 VPC/VM 자체 ALB+WAF**(또는 dev는 API Gateway+Lambda+SQS 웹훅 큐)로 직접 받습니다.

> 🆕 **결제 흐름 변경**(2026-10-13 합의): 사용자 결제는 **예약 쪽 API(5.8 결제 준비 → 토스 결제창 → 5.9 결제 승인)**로 진행합니다. 결제 시도 기록과 금액 검증을 booking-service가 맡기 때문입니다. 아래 6.3~6.5 조회 API는 그대로 씁니다.
>
> 결제 상태 `status` (6.3, 6.5 공통, 결제 DB `payments.status`)
>
> | 값 | 의미 |
> |---|---|
> | `PROCESSING` | 승인 요청 접수, PG 처리 중 |
> | `APPROVED` | 승인 완료 (2차의 `paid`) |
> | `FAILED` | PG 거절 |
> | `UNKNOWN` | PG 응답 지연·타임아웃 — 토스 조회로 `APPROVED`/`FAILED` 확정 |
> | `REFUND_REQUESTED` | 환불 요청, 처리 중 |
> | `REFUND_FAILED` | 환불 실패 — 대사 배치가 재시도 |
> | `REFUNDED` | 환불 완료 (2차의 `refunded`) |

### 6.1 ⚠️ `POST /api/payments` — 결제 요청 (제거 예정)
인증 필요(User).

> ⚠️ **제거 예정**: 2차 방식(pg-mock 즉시 승인)입니다. 프론트는 새 흐름(5.8 → 5.9)으로 바뀌고 있고(PR #86), 새 흐름이 develop에 반영되면 이 API를 제거합니다. 새로 쓰지 마세요. 부하 테스트도 5.8 → 5.9 MOCK 모드로 바꿉니다.

**요청 속성**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `reservationId` | body | number | Y | 예약 PK |
| `paymentMethod` | body | string | Y | 결제 수단(예: `CARD`) |

```shell
curl --request POST \
  --url "http://localhost:3000/api/payments" \
  --header "Authorization: Bearer <accessToken>" \
  --header "Content-Type: application/json" \
  --data '{
    "reservationId": 1,
    "paymentMethod": "CARD"
  }'
```

**응답 (201 Created)**
```json
{
  "paymentId": 1,
  "reservationId": 1,
  "approvalNumber": "12345678",
  "amount": 400000,
  "paymentMethod": "CARD",
  "status": "APPROVED",
  "paidAt": "2026-08-16T10:00:03Z",
  "userId": 1
}
```

**응답 (409) — 이미 결제됨**
```json
{
  "statusCode": 409,
  "message": "이미 결제된 예약입니다.",
  "error": "Conflict"
}
```

---

### 6.2 `POST {결제 VPC/VM 자체 엔드포인트}/api/payments/webhook` — PG 웹훅 수신
PG 서명(HMAC) 필요. ⚠️ **api-gateway를 거치지 않습니다.**

```shell
curl --request POST \
  --url "https://pay-webhook.<도메인>/api/payments/webhook" \
  --header "Content-Type: application/json" \
  --data '{
    "eventType": "PAYMENT.APPROVED",
    "paymentKey": "toss_xxx",
    "orderId": "1",
    "amount": 400000,
    "paymentMethod": "CARD",
    "approvalNumber": "12345678",
    "status": "DONE",
    "occurredAt": "2026-08-16T10:00:03Z",
    "signature": "<HMAC-SHA256 서명>"
  }'
```

**응답 (200 OK)**
```json
{
  "received": true
}
```

**응답 (400) — 서명 불일치**
```json
{
  "statusCode": 400,
  "message": "웹훅 서명이 유효하지 않습니다.",
  "error": "Bad Request"
}
```

---

### 6.3 `GET /api/payments/me` — 내 결제 목록
인증 필요(User).

```shell
curl --request GET \
  --url "http://localhost:3000/api/payments/me" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**
```json
{
  "payments": [
    {
      "paymentId": 1,
      "reservationId": 1,
      "approvalNumber": "12345678",
      "amount": 400000,
      "paymentMethod": "CARD",
      "status": "APPROVED",
      "paidAt": "2026-08-16T10:00:03Z",
      "userId": 1
    }
  ]
}
```

> `status`는 6장 머리의 7종입니다. 승인 전(`PROCESSING` 등) 결제는 `approvalNumber`, `paidAt`이 빈 문자열(`""`)로 내려옵니다.

---

### 6.4 `GET /api/payments/users/{userId}` — 특정 회원 결제 목록
인증 필요(Admin). 응답은 6.3과 동일한 형태.

```shell
curl --request GET \
  --url "http://localhost:3000/api/payments/users/1" \
  --header "Authorization: Bearer <adminAccessToken>"
```

---

### 6.5 `GET /api/payments/{paymentId}` — 결제 상세 조회
인증 필요(Admin).

```shell
curl --request GET \
  --url "http://localhost:3000/api/payments/1" \
  --header "Authorization: Bearer <adminAccessToken>"
```

**응답 (200 OK)**: 6.1의 응답과 동일한 형태

**응답 (404)**
```json
{
  "statusCode": 404,
  "message": "존재하지 않는 결제내역입니다.",
  "error": "Not Found"
}
```

---

### 6.6 서비스 간 이벤트 — SQS FIFO (REST 아님, 결제 → 메인 전용 통로)

payment-service는 결제 상태를 바꾸는 트랜잭션 안에서 `payment_outbox`에 이벤트를 기록하고, 발행기가 SQS FIFO로 보냅니다. booking-service는 받아서 `payment_result_inbox`에 기록한 뒤(같은 `eventId`는 한 번만 반영) 예약 상태를 바꿉니다. 🆕 이벤트 이름을 결제 DB·예약 DB 테이블에 정의된 4종으로 맞췄습니다.

| `eventType` | 발생 시점 | booking-service 처리 |
|---|---|---|
| `PAYMENT_APPROVED` | 결제 승인 | 예약 `PENDING_PAYMENT` → `RESERVED`, 시도 `SUCCEEDED` |
| `PAYMENT_FAILED` | 결제 거절 (`retryable` 포함) | 시도 `FAILED`. 재시도 불가면 예약 → `PAYMENT_FAILED`, 재고 반환 |
| `PAYMENT_REFUNDED` | 환불 완료 | 예약은 이미 `CANCELLED`. 환불 완료만 기록 |
| `PAYMENT_REFUND_FAILED` | 환불 실패 | 알람 (결제 쪽 대사 배치가 재시도) |

**페이로드 예시**
```json
{
  "eventId": "b3f1c2a0-7d4e-4c1a-9e2b-1f0a8c3d5e6f",
  "eventType": "PAYMENT_APPROVED",
  "reservationId": 1,
  "paymentId": 1,
  "orderId": "rsv1-9f2c4a7e1b3d",
  "amount": 400000,
  "retryable": false,
  "occurredAt": "2026-08-16T10:00:03Z"
}
```

| 항목 | 값 |
|---|---|
| FIFO 그룹 ID (`MessageGroupId`) | `reservationId` — 같은 예약의 이벤트는 순서대로 처리 |
| 중복 제거 ID (`MessageDeduplicationId`) | `eventId` (`payment_outbox.event_id`) |
| `orderId` | booking-service가 어느 결제 시도(`payment_attempts`)의 결과인지 찾는 데 씀. 환불 이벤트는 없을 수 있음 |

> 페이로드 필드는 #39(LDP-26) 구현 때 확정합니다. 웹훅 큐·결제결과 큐 각각 **DLQ(재시도 초과 큐)**를 둬서, 반복 실패한 메시지가 유실되지 않고 별도로 쌓이게 합니다.

---

## 7. ChatBotService API

### 7.1 `POST /api/chat-bots/messages` — 챗봇에게 메시지 전송
인증 불필요(토큰 선택). 토큰이 있으면 DynamoDB에 대화 이력 저장, 없으면 1회성. **IP당 분당 10회 제한.**

```shell
curl --request POST \
  --url "http://localhost:3000/api/chat-bots/messages" \
  --header "Content-Type: application/json" \
  --data '{
    "message": "강남역 근처 호텔 추천해줘"
  }'
```

**응답 (201 Created)**
```json
{
  "sessionId": "b3f1c2a0-...",
  "reply": "강남역 근처에는...",
  "createdAt": "2026-08-16T10:00:00Z"
}
```

**응답 (429) — 요청 제한 초과**
```json
{
  "statusCode": 429,
  "message": "ThrottlerException: Too Many Requests"
}
```

---

### 7.2 `GET /api/chat-bots/messages` — 내 대화 이력 조회
인증 필요(User).

```shell
curl --request GET \
  --url "http://localhost:3000/api/chat-bots/messages" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**
```json
{
  "messages": [
    { "role": "USER", "content": "강남역 근처 호텔 추천해줘", "createdAt": "2026-08-16T10:00:00Z" },
    { "role": "ASSISTANT", "content": "강남역 근처에는...", "createdAt": "2026-08-16T10:00:01Z" }
  ]
}
```

---

## 8. 상태 코드 전체 요약

| 상태 코드 | 의미 | 발생 상황 |
|---|---|---|
| 200 | OK | 조회·수정·취소 성공 |
| 201 | Created | 생성 성공(회원가입, 예약, 결제, 객실 등) |
| 400 | Bad Request | 입력값 유효성 검사 실패, 서명 불일치 |
| 401 | Unauthorized | 토큰 없음/만료, 비밀번호 불일치 |
| 403 | Forbidden | 본인 소유 아님, 관리자 권한 없음 |
| 404 | Not Found | 존재하지 않는 리소스(회원/호텔/객실/예약/결제) |
| 409 | Conflict | 이미 처리된 상태(중복 결제, 이미 취소된 예약), 🆕 결제 마감 경과·결제 시도 5회 초과·금액 불일치 |
| 429 | Too Many Requests | 챗봇 메시지 전송 제한(IP당 분당 10회) |
| 500 | Internal Server Error | 마이크로서비스 간 통신 장애 등 |
| 502 | Bad Gateway | PG 서버 호출/승인 실패 |

---

## 9. 후속 논의 항목
- 전역 예외 필터 도입 — 공통 규칙(`{error, code}`)과 실제 구현(`{statusCode, message, error}`) 불일치 해소
- ~~`/health/live`, `/health/ready` 전용 엔드포인트 추가~~ → 전 서비스 `GET /health`로 반영 완료(1장, LDP-29). liveness/readiness 분리는 필요해지면 검토
- 🆕 토스 결제위젯 연동 시 `customerKey`(고객 식별 키)를 5.8 응답에 추가할지 결정 (테스트 키 발급 후)
- 🆕 새 결제 흐름 반영 후 6.1 `POST /api/payments` 제거
- 결제 웹훅 수신 엔드포인트의 실제 공개 주소(dev: API Gateway+Lambda, prod: 결제 VPC ALB+WAF) 확정 후 6.2 URL 갱신
- 토스페이먼츠 실연동 후 `PaymentWebhookDto` 필드가 토스 실제 스펙에 맞게 변경될 수 있음
- 온프레미스 결제 VM의 Tailscale ACL 세부 태그 규칙 확정
