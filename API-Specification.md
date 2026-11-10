# API 명세서 — Team04 호텔 예약 서비스

| 항목 | 내용 |
|------|------|
| 서비스 | AuthService, UserService, HotelService, BookingService, PaymentService, ChatBotService (NestJS MSA — api-gateway가 REST로 공개, 서비스 간은 gRPC) |
| 인증 | JWT Bearer 토큰(`Authorization: Bearer <accessToken>`). 리프레시 토큰은 httpOnly 쿠키(`refreshToken`/관리자는 `adminRefreshToken`)로 별도 발급. 인증 불필요: 회원가입/로그인/호텔·객실 조회/챗봇 메시지 전송(토큰은 선택) |
| Base URL (로컬) | `http://localhost:3000` |
| 데이터 형식 | JSON (`Content-Type: application/json`) |

이 문서는 [GitLab REST API 문서화 스타일가이드](https://docs.gitlab.com/development/documentation/restful_api_styleguide/)의 형식(요청 속성 표 → cURL 예시 → JSON 응답)을 따릅니다.

> **변경 이력**
> - 2026-11-10: 코드 대조 반영 — 🆕 내 예약 단건 조회 `GET /api/bookings/me/{reservationId}`(5.18), 🆕 내 결제 단건 조회 `GET /api/payments/me/{paymentId}`(6.7), 회원 예약·결제 목록 조건 · 페이지와 응답 `total`(5.3 · 5.5 · 6.3 · 6.4) — page 없이 부르면 최신순 앞쪽 100건까지 — LDP-241 #512 / 6.1 `POST /api/payments` 제거 반영(#189), 6.5 응답 형식 명시
> - 2026-11-09: 🆕 수영장 · 라운지 소인 인원 `poolChildGuestCount` · `loungeChildGuestCount`(5.2 · 대리 예약), 시설별 인원 상한 400 `FACILITY_GUEST_COUNT_EXCEEDED` — LDP-247 #519
> - 2026-11-05: 코드 대조 반영 — 🆕 관리자 지점·직급 권한(공통 규칙, LDP-176·178), 🆕 gRPC 호출 기한(공통 규칙, LDP-223), 객실 사진 `imageUrl` 고정 URL(4.4, LDP-224), 지점별 공지 `hotelId`(4.19, LDP-188), 챗봇 메시지 500자(7.1, LDP-212)
> - 2026-11-02: 카카오 로그인 리뷰 후속(LDP-205 #424) — 2.11 `SOCIAL_STATE_INVALID` retryable false, `SOCIAL_LOGIN_FAILED`는 인가 코드 오류만·카카오 설정 오류는 503 `SOCIAL_PROVIDER_UNAVAILABLE`, 회원 정보 확인 장애 503 `SOCIAL_LOGIN_UNAVAILABLE`, 🆕 404 `SOCIAL_ACCOUNT_NOT_FOUND`, 2.8 인가 주소에 `scope`, 2.10 가입 직전 이메일 재확인·동시 요청은 한 번만 가입
> - 2026-11-02: 🆕 카카오 로그인 — 인가 주소(2.8)·인가 코드 로그인(2.9)·추가 정보 입력 가입(2.10)·실패 코드(2.11), 로그인·가입·재발급 응답에 `socialProvider`(2.1), 카카오로 가입된 이메일로 이메일 가입 시 409 `SOCIAL_ACCOUNT_EXISTS`(2.1), 소셜 회원 비밀번호 변경 400 `SOCIAL_ACCOUNT_NO_PASSWORD`(2.7) — LDP-194 #402
> - 2026-10-23: 🆕 관리자 예약 목록 응답에 예약자 `guestName`·`guestEmail` (5.1) — LDP-150
> - 2026-10-23: 🆕 공지사항 API — 목록·상세(로그인 불필요), 작성·수정·삭제(관리자), 메인 DB `notices`(V12) (4.19) — LDP-147
> - 2026-10-23: 🆕 관리자 목록 조건·페이지 — 예약 목록 `page`·`size`·`hotelId`·`status`·`keyword`·`linkedTo`(5.1), 회원 목록 `page`·`size`·`keyword`(3.1), 응답에 `total`. 조건이 없으면 예전과 같은 전체 목록 — LDP-136
> - 2026-10-23: 🆕 api-gateway 요청 본문 최대 크기 20MB → 1MB, 넘으면 413 (공통 규칙·8장) — LDP-134
> - 2026-10-23: 🆕 결제 응답에 `refundedAt`(환불 완료 시각) 추가(6.3·6.5) — 예약 취소 결과 화면의 환불 진행 상황 표시용 — LDP-139
> - 2026-10-23: 🆕 끝난 예약 환불 재요청은 실패한 환불(`REFUND_FAILED`)을 다시 시도하지 않고 상태만 안내 — 손님 연타로 대사 배치 재시도 간격을 건너뛰지 않게(5.6) — LDP-137
> - 2026-10-23: 🆕 결제 대사 배치 보강 — 결제 상태 9종(`REFUND_MANUAL_REQUIRED`·`UNKNOWN_MANUAL_REQUIRED` 수동 처리 상태 추가, 6장), 재조회·환불 재시도 간격 늘리기(2분→최대 1시간)·결과 불명 24시간 기한, 환불 요청 대기열(`pending_refunds`)로 환불 요청 유실 방지, 끝난 예약에 취소를 다시 요청하면 환불 상태를 409 `code`로 안내(5.6), Outbox 발행 방식(6.6) — LDP-97 #236
> - 2026-10-22: 🆕 결제 응답에 `receiptUrl`(토스 영수증 주소) 추가, 간편결제는 `paymentMethod`를 `간편결제 · 토스페이`처럼 기록·승인 번호는 카드 결제만(6.3·6.5), 토스 결제위젯 연동 완료에 따라 `customerKey`는 비회원 키(ANONYMOUS)로 결정(9장) — LDP-124
> - 2026-10-21: 🆕 결제 대사 배치 구현 — 결과 불명(`UNKNOWN`) 결제를 PG 조회로 확정, 환불 실패(`REFUND_FAILED`) 자동 재시도(5.6·5.9·6장) — LDP-97 #179 / 토스 결제 조회(결제 번호 기준) 추가 — LDP-91 #173
> - 2026-10-21: 🆕 결제 마감 규칙 적용(회원 당일 체크인 +30분 / 이후 체크인 = 체크인 전날 자정 / 직원 예약 = 만든 날 자정 / 최소 30분, 5.1·5.2), 결제 대기 자동 만료 배치 구현(마감 지나면 `EXPIRED` + 재고 반환, 결제 확인 중이면 보류), 만료·취소 후 승인되면 자동 환불 — LDP-92 #174
> - 2026-10-21: 🆕 회원가입·탈퇴 중간 실패 처리 — 가입 503 `SIGNUP_FAILED`(프로필 되돌림)·`SIGNUP_COMPLETED_LOGIN_REQUIRED`(가입 완료, 로그인 필요)(2.1), 탈퇴 순서 변경·503 `WITHDRAW_INCOMPLETE`(재요청으로 마무리)(3.4) — LDP-96 #178
> - 2026-10-21: 🆕 회원 탈퇴 — 이용 예정 예약이 있으면 409 `HAS_UPCOMING_RESERVATIONS`, 예약 확인 불가 시 503, 성공 응답 예시를 실제 구현에 맞춤(3.4) — LDP-95 #177
> - 2026-10-20: 🆕 관리자 대리 예약(5.14)·직원 취소(5.15)·투숙 연장(5.16), 예약 응답에 `linkedReservationId`·`createdByAdminId`·`createdByAdminName`·`cancelledByAdminId`·`cancelReason`·`createdAt` 추가(5.1), 원래 예약 취소 시 연장 예약 함께 취소(5.6), 실패 코드(5.17) — LDP-90 #172
> - 2026-10-20: 🆕 승인 확인 중(`CONFIRMING`)이면 결제 준비·다른 시도의 승인을 409 `PAYMENT_CONFIRMING`으로 거절(5.8·5.9·5.10), `lastPaymentAttemptStatus`는 최신 시도가 아니어도 확인 중인 시도가 있으면 `CONFIRMING`(5.1) — LDP-85 #167
> - 2026-10-20: 🆕 객실 이미지 저장소(S3·MinIO) 전환 — 응답 `images[].imageBase64` → `imageUrl`(Presigned URL)·`objectKey`(4.4), 객실 등록은 사진을 받지 않음(4.5), 객실 수정 `images`는 `{ objectKey }[]`·실패 코드(4.8), 삭제 시 저장소 파일도 삭제(4.9), 사진 업로드 URL 발급(4.18) — LDP-88 #170
> - 2026-10-20: 🆕 호실 관리 API(4.12~4.17 — 호실 목록·추가·수정·점검), 예약 호실 배정(5.11)·배정 현황(5.12), 예약 응답에 `roomUnitId`·`roomNumber` 추가(5.1), 보유 수량 직접 입력 제거 — 보유 수량 = ACTIVE 호실 수(4.4·4.5·4.8), 호실 관리·배정 실패 코드(5.13) — LDP-89 #171
> - 2026-10-19: 객실 재고 구조 반영(4.4~4.11 — `totalCount`, 날짜별 `remainingCount`·`isSaleStopped`, 재고 처리 gRPC, LDP-62 #132), 결제 시도 `CONFIRMING` 추가(5.1·5.9, LDP-67 #129), 환불 흐름(5.6), 결제 실패 코드 `ALREADY_PAID`·503 `PAYMENT_SERVICE_UNAVAILABLE`·MOCK 거절 재현(5.9·5.10), 결제 결과 이벤트 페이로드 확정(6.6, LDP-26), 예약 응답의 빈 값 표기를 실제 구현(`""`)에 맞춤 — LDP-70 #138
> - 2026-10-14: 결제 준비·승인 API 추가(5.8, 5.9), 결제 API 실패 응답 형식(5.10), 예약 응답에 결제 필드 추가(5.1), 예약·결제 상태값 갱신, 6.1 `POST /api/payments` 제거 예정 표시, 6.6 결제 결과 이벤트 4종으로 정리, 헬스체크(1장) 실제 구현 반영 — 2026-10-13 백엔드·프론트 합의 기준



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
- 🆕 요청 본문(JSON·form)은 최대 **1MB**. 넘으면 413 (LDP-134). 객실 사진은 본문에 담지 않고 업로드 URL(4.18)로 저장소에 직접 올린다.
- 🆕 api-gateway는 서비스 호출에 기한을 둔다. 기본 **5초**, 결제 승인 30초 · 예약 취소 20초 · 챗봇 답변 55초 · 카카오 로그인 15초. 넘기면 각 API의 503(`*_SERVICE_UNAVAILABLE`)으로 응답한다 (LDP-223).

### 🆕 관리자 지점·직급 권한 (LDP-176 · LDP-178)
관리자 토큰에는 소속 지점(`hotelId`)과 직급(`adminRole`)이 들어 있고, 서버가 요청마다 검사한다. 화면에서 메뉴를 숨기는 것은 안내일 뿐이고 실제 차단은 서버가 한다.

| 직급 | 범위 | 할 수 있는 일 |
|---|---|---|
| `SUPER` 본사 | 전 지점 (`hotelId` 없음) | 전체 + 회원 상세 + 전체 공지 |
| `MANAGER` 지점 관리자 | 자기 지점 | 예약·호실 배정·호텔·객실·호실 + 자기 지점 공지 |
| `STAFF` 직원 | 자기 지점 | 예약·호실 배정 |

| 상태 | `code` | 상황 |
|---|---|---|
| 403 | `ADMIN_ROLE_FORBIDDEN` | 직급에 허용되지 않은 API (예: 직원이 공지 작성, 지점 관리자가 회원 상세 조회) |
| 403 | `ADMIN_HOTEL_FORBIDDEN` | 다른 지점의 데이터 (경로의 `hotelId`, 예약·결제의 지점, 공지 대상이 토큰 지점과 다름) |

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
  "role": "USER",
  "socialProvider": ""
}
```

> 🆕 `socialProvider` (LDP-194): 카카오로 가입한 회원이면 `"KAKAO"`, 이메일 가입 회원은 `""`. 로그인(2.2)·재발급(2.4)·카카오 로그인(2.9)·카카오 가입(2.10) 응답에도 같이 내려옵니다. 프론트는 `"KAKAO"`면 비밀번호 변경 메뉴를 숨깁니다.

**응답 (400) — 유효성 검사 실패**
```json
{
  "statusCode": 400,
  "message": ["email must be an email"],
  "error": "Bad Request"
}
```

**🆕 가입 도중 실패** (LDP-96) — 가입은 프로필(user-service) → 비밀번호(auth-service) → 로그인 토큰(Valkey) 순서로 서비스 여러 곳에 걸쳐 진행됩니다. 중간에 실패하면 아래 코드로 구분해 알려 줍니다 (실패 응답 형식은 5.10과 같음).

| `code` | 상태 | `retryable` | 상황 | 프론트 처리 |
|---|---|---|---|---|
| `SIGNUP_FAILED` | 503 | true | 비밀번호 저장 실패 — **만든 프로필을 되돌려** 남는 데이터가 없음 | "잠시 후 다시 시도해 주세요" → 같은 이메일로 다시 가입 가능 |
| `SIGNUP_COMPLETED_LOGIN_REQUIRED` | 503 | false | **가입은 완료**, 로그인 토큰 발급만 실패 | "가입이 완료됐어요. 로그인해 주세요" → 로그인 화면 (다시 가입하면 "이미 가입된 이메일") |
| (기존) 이메일 중복 등 | 400 | - | `"이미 가입된 이메일입니다."` (NestJS 기본 형식) | 기존대로 |
| 🆕 `SOCIAL_ACCOUNT_EXISTS` | 409 | false | 카카오로 가입된 이메일 (LDP-194) | "카카오 로그인을 이용해 주세요" → 카카오 로그인 버튼 안내 |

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

**🆕 응답 (400) — 카카오로 가입한 회원** (LDP-194): 비밀번호가 없어 바꿀 수 없음
```json
{
  "statusCode": 400,
  "error": "Bad Request",
  "code": "SOCIAL_ACCOUNT_NO_PASSWORD",
  "message": "카카오로 가입한 계정은 비밀번호가 없어 변경할 수 없습니다.",
  "retryable": false
}
```

---

### 2.8 🆕 `GET /api/auth/social/kakao/authorize-url` — 카카오 로그인 시작 (LDP-194)
인증 불필요. 카카오 인가 화면 주소를 돌려줍니다. 프론트는 받은 `url`로 이동합니다.

**흐름 한눈에 보기**
```
① 2.8 인가 주소 요청 → url로 이동 (state 쿠키 발급)
② 카카오 로그인·동의 → redirectUri?code=...&state=... 로 돌아옴
③ 2.9 code·state 전송
   ├ 연결된 회원 → 로그인 완료 (signupRequired: false)
   └ 처음 온 회원 → signupRequired: true + 가입 대기 토큰(10분)
④ (처음 온 회원만) 2.10 이름·전화번호 입력 → 가입 완료
```

**요청 속성**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `redirectUri` | query | string | Y | 카카오 로그인 후 돌아올 프론트 주소. 서버 환경변수 `KAKAO_REDIRECT_URIS`에 있는 것만 가능 (로컬 `http://localhost:5174/auth/kakao/callback`, 운영 `https://meomulm.click/auth/kakao/callback`) |

```shell
curl --request GET \
  --url "http://localhost:3000/api/auth/social/kakao/authorize-url?redirectUri=http://localhost:5174/auth/kakao/callback"
```

**응답 (200 OK)** + httpOnly 쿠키 `socialState`(10분)
```json
{
  "url": "https://kauth.kakao.com/oauth/authorize?client_id=...&redirect_uri=...&response_type=code&scope=profile_nickname%2Caccount_email&state=9f2c..."
}
```

- `state`는 서버(Valkey)에 10분 저장되고 한 번만 쓸 수 있습니다. 같은 값이 쿠키에도 들어가서, 이 브라우저에서 시작한 로그인인지 2.9에서 확인합니다 (다른 사람이 만든 로그인 링크로 그 사람 계정에 로그인되는 공격 방지).
- 카카오 앱 키(`KAKAO_CLIENT_ID`)가 없는 환경이면 503 `SOCIAL_LOGIN_DISABLED` — 카카오 로그인만 꺼지고 이메일 로그인은 그대로입니다.
- `scope=profile_nickname,account_email`로 닉네임·이메일 동의를 명시합니다 (카카오 콘솔 동의 항목과 같아야 함, LDP-205).

---

### 2.9 🆕 `POST /api/auth/social/kakao` — 카카오 인가 코드 로그인 (LDP-194)
인증 불필요. 카카오가 돌아올 주소에 붙여 준 `code`·`state`를 보냅니다. 2.8의 `socialState` 쿠키가 함께 가야 합니다(같은 사이트 요청이면 자동).

**요청 속성**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `code` | body | string | Y | 카카오 인가 코드 (몇 분 안에 만료, 한 번만 사용) |
| `state` | body | string | Y | 돌아온 주소의 `state` (쿠키 값과 같아야 함) |

```shell
curl --request POST \
  --url "http://localhost:3000/api/auth/social/kakao" \
  --cookie "socialState=9f2c..." \
  --header "Content-Type: application/json" \
  --data '{ "code": "abc123...", "state": "9f2c..." }'
```

**응답 (201) — 이미 연결된 회원**: 로그인과 같은 응답 + 리프레시 토큰 쿠키(`refreshToken`)
```json
{
  "signupRequired": false,
  "accessToken": "eyJhbGciOi...",
  "userId": 2,
  "email": "kakao-user@example.com",
  "name": "홍길동",
  "role": "USER",
  "socialProvider": "KAKAO"
}
```

**응답 (201) — 처음 온 회원**: 회원은 아직 만들지 않음, 쿠키 없음
```json
{
  "signupRequired": true,
  "signupToken": "Q2xhdWRl...",
  "email": "kakao-user@example.com",
  "name": "카카오닉네임"
}
```
→ 추가 정보 입력 화면으로 이동해 2.10을 호출합니다. `email`은 카카오 이메일(바꿀 수 없음), `name`은 이름 입력칸 기본값입니다.

- 카카오에서 **인증된 이메일**만 사용합니다. 같은 이메일로 이메일 가입한 회원이 있으면 **자동으로 합치지 않고** 409 `SOCIAL_EMAIL_IN_USE`로 거절합니다 (남의 계정에 연결되는 것 방지).

---

### 2.10 🆕 `POST /api/auth/social/signup` — 카카오 회원 가입 (추가 정보 입력, LDP-194)
인증 불필요. 2.9의 가입 대기 토큰 + 이름·전화번호로 회원을 만들고 카카오 계정을 연결합니다. 비밀번호는 만들지 않습니다.

**요청 속성**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `signupToken` | body | string | Y | 2.9의 가입 대기 토큰 (10분, 한 번만 사용) |
| `name` | body | string | Y | 이름 (1~50자) |
| `phoneNumber` | body | string | Y | 휴대폰 번호 (하이픈 포함/미포함) |

```shell
curl --request POST \
  --url "http://localhost:3000/api/auth/social/signup" \
  --header "Content-Type: application/json" \
  --data '{ "signupToken": "Q2xhdWRl...", "name": "홍길동", "phoneNumber": "010-1234-5678" }'
```

**응답 (201 Created)**: 회원가입(2.1)과 같은 형태 + 리프레시 토큰 쿠키, `socialProvider: "KAKAO"`

- 가입 버튼을 두 번 눌러 이미 연결됐으면 새로 만들지 않고 그 회원으로 로그인 응답을 돌려줍니다. 같은 토큰으로 요청이 동시에 오면 먼저 온 한 요청만 가입하고 나머지는 `SOCIAL_SIGNUP_EXPIRED`입니다 (LDP-205).
- 가입 직전에 이메일을 다시 확인합니다 — 대기 10분 사이 같은 이메일로 이메일 가입이 끝났으면 409 `SOCIAL_EMAIL_IN_USE` (LDP-205).
- 일시 장애(`retryable: true`)로 실패하면 가입 대기 토큰이 남은 시간만큼 유지돼 같은 화면에서 다시 누를 수 있습니다.
- 가입 중 실패는 2.1과 같은 `SIGNUP_FAILED`(만든 프로필 되돌림)·`SIGNUP_COMPLETED_LOGIN_REQUIRED`(가입 완료, 카카오로 다시 로그인)를 씁니다.

---

### 2.11 🆕 카카오 로그인 실패 코드 (2.8~2.10, LDP-194 · LDP-205)
실패 응답 형식은 5.10과 같습니다 (`{ statusCode, error, code, message, retryable }`).

| `code` | 상태 | `retryable` | 상황 | 프론트 처리 |
|---|---|---|---|---|
| `SOCIAL_STATE_INVALID` | 400 | false | state가 쿠키와 다르거나, 10분이 지났거나, 이미 사용됨 (같은 요청 재전송 불가) | "다시 시도해 주세요" → 로그인 화면에서 카카오 로그인부터 새로 |
| `SOCIAL_REDIRECT_URI_INVALID` | 400 | false | 서버에 등록되지 않은 `redirectUri` | 설정 오류 (개발자 확인) |
| `SOCIAL_EMAIL_REQUIRED` | 400 | true | 카카오 이메일 제공에 동의하지 않았거나 인증되지 않은 이메일 | "이메일 제공에 동의한 뒤 다시 시도해 주세요" |
| `SOCIAL_SIGNUP_EXPIRED` | 400 | false | 가입 대기 토큰 만료(10분)·이미 사용 | "카카오 로그인부터 다시 진행해 주세요" → 로그인 화면 |
| `SOCIAL_PROVIDER_UNSUPPORTED` | 400 | false | 지원하지 않는 로그인 방식 (지금은 카카오만) | - |
| `SOCIAL_LOGIN_FAILED` | 401 | true | 인가 코드가 틀렸거나 만료·이미 사용됨 (카카오 `invalid_grant`) | "카카오 로그인에 실패했습니다" → 다시 시도 |
| `SOCIAL_EMAIL_IN_USE` | 409 | false | 같은 이메일로 이메일 가입한 회원이 있음 | "이메일과 비밀번호로 로그인해 주세요" → 이메일 로그인 |
| `SOCIAL_ACCOUNT_EXISTS` | 409 | false | 그 이메일이 다른 카카오 계정으로 가입돼 있음 | "카카오 로그인을 이용해 주세요" |
| 🆕 `SOCIAL_ACCOUNT_NOT_FOUND` | 404 | false | 카카오 연결은 있는데 회원 프로필이 없음 (탈퇴가 중간에 멈춤, 서버 `[알람]` 로그) | "고객센터로 문의해 주세요" |
| `SOCIAL_LOGIN_DISABLED` | 503 | false | 이 환경에 카카오 앱 키가 없음 | 카카오 버튼 대신 이메일 로그인 안내 |
| `SOCIAL_PROVIDER_UNAVAILABLE` | 503 | true | 카카오 응답 없음(5초 초과)·카카오 장애, 또는 앱 키·시크릿·Redirect URI 설정 오류(그 밖의 카카오 4xx, 서버 `[알람]` 로그) | "잠시 후 다시 시도해 주세요" |
| `SOCIAL_LOGIN_UNAVAILABLE` | 503 | true | 연결된 회원 정보·가입 이메일 확인을 하지 못함 (user-service 장애) | "잠시 후 다시 시도해 주세요" |
| `AUTH_SERVICE_UNAVAILABLE` | 503 | true | auth-service·Valkey 장애 (LDP-198 규칙) | "잠시 후 다시 시도해 주세요" |

---

## 3. UserService API

### 3.1 `GET /api/users` — 회원 목록 조회
인증 필요(Admin). 🆕 조건·페이지 (LDP-136) — **아무 조건도 없으면 예전처럼 전체**(가입 순), `page`를 주면 그 페이지만(최근 가입 순).

| 쿼리 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `page` | number | X | 페이지 (1부터). 생략하면 페이지를 나누지 않음 |
| `size` | number | X | 한 페이지 개수 (기본 20, 최대 100) |
| `keyword` | string | X | 이름·이메일·연락처에 들어 있는 글자 (최대 100자) |

```shell
curl --request GET \
  --url "http://localhost:3000/api/users?page=1&size=20&keyword=홍길동" \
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
  ],
  "total": 1
}
```

> 🆕 `total` = 조건에 맞는 전체 회원 수 (페이지와 무관). 화면의 "전체 N명 · M페이지" 계산용. 조건이 잘못되면(예: `size=500`) 400.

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
인증 필요(User). 요청 바디 없음. `users`에서 제거되고 `deleted_user`로 이관, 비밀번호(자격증명)와 로그인 세션(리프레시 토큰)도 삭제됩니다.

🆕 **이용 예정 예약이 있으면 탈퇴를 거절합니다** (LDP-95, 10-19 결정). 아무것도 지우기 전에 확인하므로 거절되면 계정·예약이 그대로 남습니다. 예약을 먼저 취소(5.6)한 뒤 다시 탈퇴하면 됩니다.

| 이용 예정 예약 (하나라도 있으면 거절) | 탈퇴를 막지 않는 예약 |
|---|---|
| 결제 대기(`PENDING_PAYMENT`) 전부 | 취소·만료·결제 실패·이용 완료 |
| 예약 확정(`RESERVED`) 중 **체크아웃이 오늘(한국 날짜) 이후** — 체크아웃 당일 포함 | 체크아웃이 어제 이전인 예약 |

```shell
curl --request DELETE \
  --url "http://localhost:3000/api/users/me" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**
```json
{
  "message": "회원 탈퇴가 완료되었습니다."
}
```

**🆕 응답 (409) — 이용 예정 예약 있음** (실패 응답 형식은 5.10과 같음)
```json
{
  "statusCode": 409,
  "error": "Conflict",
  "code": "HAS_UPCOMING_RESERVATIONS",
  "message": "이용 예정 예약이 1건 있어 탈퇴할 수 없습니다. 예약을 먼저 취소해 주세요.",
  "retryable": false
}
```

| `code` | 상태 | `retryable` | 상황 |
|---|---|---|---|
| 🆕 `HAS_UPCOMING_RESERVATIONS` | 409 | false | 이용 예정 예약이 있음 → 프론트는 "예약을 먼저 취소해 주세요" 안내 + 내 예약(5.3)으로 이동 |
| 🆕 `BOOKING_SERVICE_UNAVAILABLE` | 503 | true | 예약 확인 불가(서버 간 통신 장애) — 확인 없이 지우지 않고 멈춤, 잠시 후 재시도 |
| 🆕 `WITHDRAW_INCOMPLETE` | 503 | true | 탈퇴 도중 멈춤(로그인 저장소·서버 간 통신 장애) — **같은 요청을 다시 보내면 남은 단계부터 끝까지 처리** (LDP-96) |

> 🆕 **지우는 순서** (LDP-96): 이용 예정 예약 확인 → 로그인 세션(Valkey) → 비밀번호 → 프로필(`deleted_user`로 이관)을 마지막에. 각 단계는 다시 실행해도 안전합니다(이미 지워졌으면 넘어감). 이미 탈퇴가 끝난 뒤 같은 요청이 다시 와도 200입니다.
| (기존) | 404 | - | 존재하지 않는 회원 (NestJS 기본 형식) |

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
      "totalCount": 10,
      "description": "시티뷰를 갖춘 넓은 더블룸",
      "images": [
        {
          "imageId": 1,
          "mimeType": "image/jpeg",
          "sortOrder": 0,
          "imageUrl": "https://meomulm.click/room-types/1/0f3c8a52-....jpg",
          "objectKey": "room-types/1/0f3c8a52-6c2e-4b8f-9d1a-2f7e5b3c9a10.jpg"
        }
      ]
    }
  ]
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `images[].imageUrl` | string | 🆕 사진 보기 주소. `<IMAGE_BASE_URL>/<objectKey>` **고정 URL**입니다(운영은 CloudFront, 온프레미스·로컬은 MinIO). `IMAGE_BASE_URL`이 없으면 Presigned URL(1시간 뒤 만료). 화면은 `<img src>`에 그대로 씁니다 (LDP-88, LDP-224) |
| `images[].objectKey` | string | 🆕 저장소 안 사진 경로 `room-types/{roomId}/{uuid}.{ext}`. 객실 수정(4.8) 때 기존 사진을 유지하려면 이 값을 그대로 다시 보냅니다 |
| `images[].sortOrder` | number | 노출 순서, 0이 대표 사진 |
| `totalCount` | number | **객실 타입별 보유 수량**. `rooms` 한 줄은 실제 방 1개가 아니라 객실 타입 1개이고, 같은 날짜에 이 수만큼 예약을 받습니다 (LDP-62). 🆕 = 그 객실 종류의 **ACTIVE 호실 수**이며 호실 추가·점검(4.14·4.16)으로만 바뀝니다 (LDP-89) |

---

### 4.5 `POST /api/hotels/{hotelId}/rooms` — 신규 객실 등록
인증 필요(Admin).

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `hotelId` | path | number | Y | 호텔 PK |
| `name` | body | string | Y | 객실명 |
| `capacity` | body | number | Y | 최대 인원 |
| `totalCount` | body | number | N | 🆕 **무시됨** (LDP-89). 보내도 오류는 나지 않지만 반영되지 않습니다 |
| `description` | body | string | N | 설명 |

> 🆕 **사진은 등록할 때 받지 않습니다** (LDP-88). 사진 경로에 객실 ID가 들어가서(`room-types/{roomId}/…`), 등록 → 응답의 `roomId`로 업로드 URL 발급(4.18) → 저장소에 업로드 → 객실 수정(4.8)의 `images`로 붙입니다. 관리자 화면은 이 순서를 자동으로 처리합니다.

> 객실을 등록해도 날짜별 판매 정보(4.10)는 만들어지지 않습니다. 지금은 시드(`backend/scripts/seed.ts`)가 오늘부터 365일치를 채웁니다.

> 🆕 새 객실 종류는 **보유 수량 0**으로 만들어집니다. 호실을 추가(4.14)해야 예약을 받을 수 있습니다 (LDP-89).

```shell
curl --request POST \
  --url "http://localhost:3000/api/hotels/1/rooms" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{
    "name": "디럭스 더블룸",
    "capacity": 2,
    "description": "시티뷰를 갖춘 넓은 더블룸입니다."
  }'
```

**응답 (201 Created)**: 4.4의 항목 1개 형태 (`images`는 빈 배열)

---

### 4.6 `GET /api/hotels/{hotelId}/rooms/search` — 예약 가능 객실 검색
인증 불필요. 최대 인원(`capacity`)이 `guests` 이상이고, `checkIn`부터 `checkOut` 전날까지 **모든 날짜가 "판매 중 + 남은 방 1개 이상"**인 객실만 돌려줍니다. 🆕 하루라도 매진이거나 판매 중지면 제외합니다 (LDP-62).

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
      "room": { "roomId": 1, "hotelId": 1, "name": "디럭스 더블룸", "capacity": 2, "totalCount": 10 },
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
인증 필요(Admin). `images`는 항상 전체 교체됩니다 — 기존 이미지를 유지하려면 요청 바디에 그대로 포함해서 다시 보내야 합니다(비우면 기존 사진이 모두 삭제됨). 응답은 4.4의 항목 1개 형태.

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `hotelId`·`roomId` | path | number | Y | 호텔·객실 종류 PK |
| `name` | body | string | Y | 객실명 |
| `capacity` | body | number | Y | 최대 인원 |
| `description` | body | string | N | 설명 |
| `images` | body | array | N | 🆕 `{ objectKey }[]` — 업로드 URL(4.18)로 올린 사진의 `objectKey`, 기존 사진은 4.4 응답의 `objectKey`. 배열 순서 = 노출 순서 (LDP-88) |

- 🆕 서버는 각 `objectKey`가 **이 객실 경로(`room-types/{roomId}/`)**인지, 저장소에 **실제로 올라갔는지** 확인합니다. 파일 형식은 저장소에 기록된 값을 씁니다.
- 🆕 새 목록에서 빠진 기존 사진은 저장소에서도 지웁니다.

🆕 `totalCount`(보유 수량)는 **보내도 무시**합니다 (LDP-89). 보유 수량은 ACTIVE 호실 수라 호실 추가(4.14)·점검(4.16)으로 바뀌고, 예약보다 적게 줄이는 경우는 점검 API가 409 `ROOM_UNIT_OVERBOOKING`으로 막습니다. (이전의 "보유 수량 축소 거절 404"는 없어졌습니다.)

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
      { "objectKey": "room-types/1/0f3c8a52-6c2e-4b8f-9d1a-2f7e5b3c9a10.jpg" }
    ]
  }'
```

**실패 응답**
| 상태 | 상황 | `message` 예 |
|---|---|---|
| 404 | 호텔·객실이 없음 | `존재하지 않는 객실입니다.` |
| 400 | 🆕 다른 객실·다른 경로의 사진 | `이 객실의 사진 경로가 아닙니다.` |
| 400 | 🆕 업로드 URL만 받고 올리지 않은 사진 | `업로드되지 않은 이미지입니다. 사진을 다시 올려 주세요.` |
| 400 | 🆕 JPG·PNG·WEBP가 아닌 파일 | `JPG·PNG·WEBP 이미지만 등록할 수 있습니다.` |

---

### 4.9 `DELETE /api/hotels/{hotelId}/rooms/{roomId}` — 객실 삭제
인증 필요(Admin). 연관된 이미지·예약 가능일도 함께 삭제됩니다. 🆕 저장소(S3·MinIO)의 사진 파일도 함께 지웁니다 (LDP-88).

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
인증 불필요. 🆕 날짜별로 **남은 방 수**와 **판매 중지 여부**를 따로 내려 줘서, 화면에서 "매진"과 "판매 중지"를 구분할 수 있습니다 (LDP-62).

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
  "isAvailable": false,
  "totalCount": 3,
  "availabilities": [
    { "date": "2026-08-20", "isAvailable": true,  "price": 100000, "remainingCount": 2, "isSaleStopped": false },
    { "date": "2026-08-21", "isAvailable": false, "price": 100000, "remainingCount": 0, "isSaleStopped": false },
    { "date": "2026-08-22", "isAvailable": false, "price": 100000, "remainingCount": 2, "isSaleStopped": true }
  ]
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `isAvailable` (최상위) | boolean | 조회 기간의 **모든 날짜**에 판매 정보가 있고 전부 예약 가능하면 `true` |
| `totalCount` | number | 🆕 객실 타입별 보유 수량 |
| `availabilities[].isAvailable` | boolean | 그 날짜 **예약 가능** = 판매 중 && 남은 방 > 0 (의미 변경) |
| `availabilities[].remainingCount` | number | 🆕 남은 방 수 = 보유 수량 − 예약된 수. 판매 중지여도 그대로 계산 |
| `availabilities[].isSaleStopped` | boolean | 🆕 관리자 판매 중지 여부 |

| 화면 표시 | 조건 |
|---|---|
| 예약 가능 (남은 방 N개) | `isAvailable: true` |
| **매진** | `isSaleStopped: false` + `remainingCount: 0` |
| **판매 중지** | `isSaleStopped: true` (남은 방이 있어도 새 예약 불가, 기존 예약은 유지) |
| 판매 정보 없음 | 그 날짜가 `availabilities`에 없음 |

---

### 4.11 🆕 서비스 간 재고 처리 — gRPC (REST 아님, booking-service·관리 기능 전용)

LDP-62부터 날짜별 재고는 **예약된 수(`booked_count`)**로 세고, `is_available`은 **관리자 판매 중지** 의미로만 씁니다. 예약·취소로는 판매 중지가 바뀌지 않습니다.

| RPC (`hotel.proto`) | 호출하는 곳 | 하는 일 |
|---|---|---|
| `ReserveRoomAvailability` | booking-service — 예약 생성(5.2) | 숙박 날짜 행을 잠그고(비관적 락) 모든 날짜가 판매 중 + 남은 방 1개 이상인지 확인 → 날짜별 `booked_count + 1`, 요금 합계 반환. 동시에 들어와도 성공 건수는 남은 방 수를 넘지 않음. 🆕 객실 종류 행은 공유 락으로 읽어, 호실 점검(4.16)과 동시에 일어나도 오버부킹이 생기지 않음 |
| `ReleaseRoomAvailability` (🆕) | booking-service — 예약 취소(5.6), 재시도 불가 결제 실패 | 날짜별 `booked_count − 1` (0이면 건너뜀). 판매 중지는 유지 |
| `SetRoomAvailability` (의미 변경) | 관리자 판매 중지/재개 (REST 미공개) | `is_available`만 변경, 예약 수는 그대로. 판매 중지해도 기존 예약은 유지되고 새 예약만 막힘 |

> 관리자 판매 중지 REST API는 아직 없습니다 (9장 후속 논의).

---

### 4.12 🆕 호실 관리 API — 공통 (LDP-89)

**호실** = 실제 방 한 칸(201호 등). **객실 종류**(4.4의 `rooms` 한 줄, `roomId`) 아래에 속합니다. 예약은 객실 종류의 재고만 잡고 **자동 배정하지 않으며**, 직원이 나중에 호실을 배정합니다(5.11).

- 모두 **관리자 전용** (관리자 토큰, 아니면 403)
- 실패 응답은 결제 API와 같은 형식 `{ statusCode, error, code, message, retryable }` (5.10). 코드 목록은 5.13
- API의 `roomId`는 지금처럼 **객실 종류** ID, 호실은 `roomUnitId`
- 호실 **삭제는 없습니다** — 점검 처리(4.16)로 대신해 배정 이력을 보존합니다
- 보유 수량(`totalCount`) = 그 객실 종류의 ACTIVE 호실 수

**호실 응답 형식 (RoomUnit)**
```json
{
  "roomUnitId": 1,
  "roomId": 1,
  "roomName": "디럭스 더블룸",
  "hotelId": 1,
  "roomNumber": "201",
  "floor": 2,
  "status": "ACTIVE"
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `roomUnitId` | number | 호실 PK |
| `roomId` | number | 객실 종류 ID |
| `roomName` | string | 객실 종류 이름 |
| `roomNumber` | string | 방 번호 (같은 지점 안에서 중복 불가) |
| `floor` | number \| null | 층. 없으면 `null` |
| `status` | string | `ACTIVE`(사용 중) / `OUT_OF_SERVICE`(점검) |

---

### 4.13 🆕 `GET /api/hotels/{hotelId}/rooms/{roomId}/units` — 객실 종류별 호실 목록
인증 필요(Admin). 방 번호 순.

```shell
curl --request GET \
  --url "http://localhost:3000/api/hotels/1/rooms/1/units" \
  --header "Authorization: Bearer <adminAccessToken>"
```

**응답 (200 OK)**: `{ "units": [RoomUnit, ...] }`

**응답 (404)**: `HOTEL_NOT_FOUND`, `ROOM_NOT_FOUND`(다른 지점의 객실 종류 포함)

---

### 4.14 🆕 `POST /api/hotels/{hotelId}/rooms/{roomId}/units` — 호실 추가
인증 필요(Admin). `ACTIVE`로 만들고, 객실 종류의 보유 수량이 **1 늘어납니다**.

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `roomNumber` | body | string | Y | 방 번호. 영문·숫자·하이픈 1~20자 (`201`, `B101`, `1201-A`) |
| `floor` | body | number | N | 층 (-10~200). 생략하면 없음 |

```shell
curl --request POST \
  --url "http://localhost:3000/api/hotels/1/rooms/1/units" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{ "roomNumber": "211", "floor": 2 }'
```

**응답 (201 Created)**: RoomUnit

**응답 (409)**: `ROOM_NUMBER_DUPLICATED` — 같은 지점에 같은 방 번호가 있음 (다른 객실 종류여도)

---

### 4.15 🆕 `PUT /api/hotels/{hotelId}/units/{roomUnitId}` — 호실 수정
인증 필요(Admin). 요청은 4.14와 같습니다. 방 번호·층만 바꾸고, 상태는 4.16으로 바꿉니다. `floor`를 빼면 층 정보가 지워집니다.

**응답 (200 OK)**: RoomUnit

**응답**: 404 `ROOM_UNIT_NOT_FOUND`(다른 지점 호실 포함), 409 `ROOM_NUMBER_DUPLICATED`

---

### 4.16 🆕 `PUT /api/hotels/{hotelId}/units/{roomUnitId}/status` — 점검 처리·해제
인증 필요(Admin).

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `status` | body | string | Y | `OUT_OF_SERVICE`(점검) 또는 `ACTIVE`(해제) |

```shell
curl --request PUT \
  --url "http://localhost:3000/api/hotels/1/units/1/status" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{ "status": "OUT_OF_SERVICE" }'
```

| 동작 | 보유 수량 | 거절 조건 |
|---|---|---|
| 점검 (`OUT_OF_SERVICE`) | −1 | ① 이 호실에 **앞으로 이용할 배정**(체크아웃이 오늘 이후인 결제 대기·예약 확정)이 있음 → 409 `ROOM_UNIT_HAS_ASSIGNMENTS` (먼저 다른 호실로 옮기기, 5.11) ② 오늘 이후 **어느 날이든** 그 객실 종류의 예약 수가 새 보유 수량보다 많음 → 409 `ROOM_UNIT_OVERBOOKING` |
| 해제 (`ACTIVE`) | +1 | 없음 |

**응답 (200 OK)**: RoomUnit

**응답 (409) 예시**
```json
{
  "statusCode": 409,
  "error": "Conflict",
  "code": "ROOM_UNIT_OVERBOOKING",
  "message": "이 호실을 점검하면 사용 가능한 방(2개)보다 이미 받은 예약(최대 3건)이 많아집니다.",
  "retryable": false
}
```

---

### 4.17 🆕 `GET /api/hotels/{hotelId}/units` — 지점 전체 호실 목록
인증 필요(Admin).

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `status` | query | string | N | `ACTIVE` / `OUT_OF_SERVICE` |
| `roomId` | query | number | N | 객실 종류로 거르기 |

```shell
curl --request GET \
  --url "http://localhost:3000/api/hotels/1/units?status=ACTIVE&roomId=1" \
  --header "Authorization: Bearer <adminAccessToken>"
```

**응답 (200 OK)**: `{ "units": [RoomUnit, ...] }`

---

### 4.18 🆕 `POST /api/hotels/{hotelId}/rooms/{roomId}/images/upload-url` — 객실 사진 업로드 URL 발급
인증 필요(Admin). 객실 사진을 저장소(dev MinIO · prod S3)에 **브라우저가 직접 올릴** Presigned URL을 발급합니다 (LDP-88). 버킷은 비공개이고, 사진 파일은 api-gateway·hotel-service를 거치지 않습니다.

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `hotelId`·`roomId` | path | number | Y | 호텔·객실 종류 PK. 사진 경로에 `roomId`가 들어갑니다 |
| `mimeType` | body | string | Y | `image/jpeg` / `image/png` / `image/webp` |
| `size` | body | number | Y | 파일 크기(byte), 5MB(5242880) 이하 |

```shell
curl --request POST \
  --url "http://localhost:3000/api/hotels/1/rooms/1/images/upload-url" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{ "mimeType": "image/jpeg", "size": 204800 }'
```

**응답 (201 Created)**
```json
{
  "uploadUrl": "http://<저장소>/room-images/room-types/1/0f3c8a52-....jpg?X-Amz-Signature=...",
  "objectKey": "room-types/1/0f3c8a52-6c2e-4b8f-9d1a-2f7e5b3c9a10.jpg",
  "expiresIn": 300
}
```

**사용 순서**
1. 이 API로 `uploadUrl`·`objectKey`를 받습니다. 경로(키)는 서버가 정합니다: `room-types/{roomId}/{uuid}.{ext}`
2. 브라우저가 `uploadUrl`로 파일을 **PUT**합니다. `Content-Type`과 파일 크기는 요청할 때 보낸 값과 **같아야** 합니다 — 서명에 들어가 있어 다르면 저장소가 403으로 거절합니다. 5분 뒤 만료.
   ```shell
   curl --request PUT --url "<uploadUrl>" --header "Content-Type: image/jpeg" --data-binary @room.jpg
   ```
3. 객실 수정(4.8)의 `images`에 `{ "objectKey": "..." }`로 넣습니다.

**실패 응답**
| 상태 | 상황 |
|---|---|
| 400 | JPG·PNG·WEBP가 아니거나 5MB 초과 |
| 403 | 관리자 권한 없음 |
| 404 | 호텔·객실이 없음 (`존재하지 않는 객실입니다.`) |

> 업로드 URL만 받고 객실 수정에 쓰지 않은 파일은 저장소에 남습니다 — 버킷 수명주기로 정리할 예정입니다 (인프라).

---

### 4.19 🆕 공지사항 API (LDP-147)

hotel-service가 소유합니다(메인 DB `notices`, V12). **조회는 로그인 없이**, 작성·수정·삭제는 **관리자만**(고객 토큰 403, 비로그인 401).

**공지 항목 필드**

| 필드 | 타입 | 설명 |
|---|---|---|
| `noticeId` | number | 공지 ID |
| `title` | string | 제목 (1~200자) |
| `body` | string | 본문 (1~10,000자). **일반 텍스트** — 화면은 HTML로 해석하지 말고 줄바꿈만 살려 표시(`white-space: pre-line`) |
| `category` | string | `NOTICE`(안내) / `EVENT`(이벤트) / `MAINTENANCE`(점검) — 화면에서 한글로 표시 |
| `isPinned` | boolean | 중요 공지 — 목록 맨 위 |
| 🆕 `hotelId` | number \| null | 대상 지점. `null`이면 전체 공지 (LDP-188, V14) |
| `createdByAdminId` | number \| null | 작성 직원. seed로 넣은 공지는 `null` |
| `createdAt` | string | 작성일 (ISO 8601) — 화면의 날짜 |
| `updatedAt` | string | 마지막 수정 시각 |

#### `GET /api/notices` — 공지 목록
인증 불필요. **중요 고정 먼저, 그다음 최신순.** `page`를 생략하면 전체.

| 쿼리 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `page` | number | X | 페이지 (1부터) |
| `size` | number | X | 한 페이지 개수 (기본 20, 최대 100). 메인 "새로운 소식"은 `page=1&size=3` |
| 🆕 `hotelId` | number | X | 주면 **그 지점 공지 + 전체 공지**만. 호텔 상세 "지점 소식"·공지 지점 필터에서 사용 |

```shell
curl --request GET --url "http://localhost:3000/api/notices?page=1&size=3"
```

**응답 (200 OK)**
```json
{
  "notices": [
    {
      "noticeId": 6,
      "title": "호텔 브랜드명이 \"머묾(MEOMULM)\"으로 바뀌었습니다",
      "body": "머무는 순간을 온전히 손님의 시간으로 만들겠다는 뜻을 담아 ...",
      "category": "NOTICE",
      "isPinned": true,
      "createdByAdminId": null,
      "createdAt": "2026-10-23T00:00:00.000Z",
      "updatedAt": "2026-10-23T00:00:00.000Z"
    }
  ],
  "total": 6
}
```

#### `GET /api/notices/{noticeId}` — 공지 상세
인증 불필요. 응답은 공지 항목 1개. 없으면 404 `NOTICE_NOT_FOUND`.

#### `POST /api/notices` — 공지 작성 (관리자)
작성 직원(`createdByAdminId`)은 토큰의 관리자로 기록됩니다. 제목·본문은 앞뒤 공백을 지운 뒤 검사합니다.

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `title` | string | O | 1~200자 |
| `body` | string | O | 1~10,000자 |
| `category` | string | O | `NOTICE` / `EVENT` / `MAINTENANCE` |
| `isPinned` | boolean | X | 생략하면 `false` |
| 🆕 `hotelId` | number \| null | X | 대상 지점. 본사: 생략하거나 `null`이면 전체 공지. 지점 관리자: 자기 지점으로 고정되고, 전체(`null`)나 다른 지점을 넣으면 403 |

```shell
curl --request POST \
  --url "http://localhost:3000/api/notices" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{ "title": "겨울 패키지 오픈", "body": "12월 한 달 ...", "category": "EVENT", "isPinned": true }'
```

**응답 (201 Created)**: 공지 항목 1개

#### `PUT /api/notices/{noticeId}` — 공지 수정 (관리자)
요청 바디는 작성과 같고 **모든 칸을 함께 보냅니다**(`isPinned`를 생략하면 고정 해제). 작성 직원·작성일은 그대로. 응답은 수정된 공지, 없으면 404.

#### `DELETE /api/notices/{noticeId}` — 공지 삭제 (관리자)
실제로 지웁니다. 응답 204 (본문 없음), 없으면 404.

**실패 응답** (5.10 형식)

| 상태 | `code` | 상황 |
|---|---|---|
| 400 | - | 제목·본문 길이, 분류 값이 잘못됨 (ValidationPipe 메시지 배열) |
| 401 / 403 | - | 작성·수정·삭제를 비로그인·고객 토큰으로 호출 |
| 403 | 🆕 `ADMIN_ROLE_FORBIDDEN` | 직원(`STAFF`)이 작성·수정·삭제 |
| 403 | 🆕 `ADMIN_HOTEL_FORBIDDEN` | 지점 관리자가 전체 공지·다른 지점 공지를 작성·수정·삭제 |
| 404 | `NOTICE_NOT_FOUND` | 없는 공지 |
| 404 | 🆕 `HOTEL_NOT_FOUND` | 없는 지점을 대상으로 지정 |
| 503 | `HOTEL_SERVICE_UNAVAILABLE` | hotel-service 연결 실패 |

> 첫 공지 6건은 seed가 `notices`가 비어 있을 때만 넣습니다(예전 `frontend/src/data/notices.ts` 내용, 날짜 그대로). 관리자가 공지를 고친 뒤 시드를 다시 실행해도 덮어쓰지 않습니다.

---

## 5. BookingService API

### 5.1 `GET /api/bookings` — 예약 목록 (관리자)
인증 필요(Admin). 🆕 조건·페이지 (LDP-136) — **아무 조건도 없으면 예전처럼 전체**. 최신순.

| 쿼리 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `page` | number | X | 페이지 (1부터). 생략하면 조건에 맞는 전체 |
| `size` | number | X | 한 페이지 개수 (기본 20, 최대 100) |
| `hotelId` | number | X | 지점 |
| `status` | string | X | 예약 상태, 쉼표로 여러 개 (예: 진행 중 = `PENDING_PAYMENT,RESERVED`) |
| `keyword` | string | X | 예약번호(숫자)·회원 이름·이메일·연락처·**방 번호** 일부 중 하나라도 맞으면. 회원은 user-service(최대 500명), 방 번호는 hotel-service 호실 목록에서 먼저 찾고 그 예약을 고른다 |
| `linkedTo` | number | X | 이 예약과 그 연장 예약만 — 연장 묶음은 같은 페이지에 없을 수 있어 따로 조회한다 |

```shell
curl --request GET \
  --url "http://localhost:3000/api/bookings?page=1&size=20&hotelId=1&status=PENDING_PAYMENT,RESERVED&keyword=홍길동" \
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
      "lastPaymentAttemptStatus": "FAILED",
      "roomUnitId": 3,
      "roomNumber": "203",
      "guestName": "홍길동",
      "guestEmail": "hong@example.com"
    }
  ],
  "total": 37
}
```

> 🆕 `guestName`·`guestEmail` (LDP-150): 예약자 이름·이메일 — 관리자 예약 목록에만 붙습니다. gateway가 응답의 회원을 user-service에서 **한 번에** 찾아 붙이고(페이지당 1번), 회원이 없거나(탈퇴 등) 회원 조회가 실패하면 빈 문자열입니다(목록은 그대로 응답). 화면은 회원 전체를 따로 불러올 필요가 없습니다.

> 🆕 `total` = 조건에 맞는 전체 예약 수 (페이지와 무관). 조건이 잘못되면(예: `size=500`, 없는 `status`) 400, 회원 검색·호실 조회·예약 조회 서비스 장애는 503 `USER_SERVICE_UNAVAILABLE`·`HOTEL_SERVICE_UNAVAILABLE`·`BOOKING_SERVICE_UNAVAILABLE`.

**예약 항목 필드 (5.1~5.3, 5.5, 5.6, 5.11, 5.14~5.16, 5.18 공통)**

| 필드 | 타입 | 설명 |
|---|---|---|
| `status` | string | 예약 상태 (아래 표) |
| `paymentDueAt` | string | 🆕 결제 마감 시각(ISO 8601). 🆕 규칙(LDP-92): 회원·**오늘 체크인** = 생성 + 30분 / 회원·**내일 이후 체크인** = 체크인 전날 밤 자정(한국 시간) / **직원이 만든 예약**(5.14·5.16) = 만든 날 밤 자정 / 어느 경우든 최소 30분. 이 시각이 지나면 결제할 수 없고, 만료 배치(1분 간격)가 `EXPIRED`로 바꾸고 재고를 돌려놓음. 값이 없으면 빈 문자열 `""` |
| `lastPaymentAttemptStatus` | string | 🆕 가장 최근 결제 시도 상태 (아래 표). 결제를 시도한 적 없으면 빈 문자열 `""` |
| `roomUnitId` | number \| null | 🆕 배정된 호실(4.12). **배정 전 `null`** (LDP-89) |
| `roomNumber` | string | 🆕 배정된 방 번호. 배정 전 빈 문자열 `""` |
| `linkedReservationId` | number \| null | 🆕 연장 예약이면 **맨 처음 원래 예약** 번호(5.16). 아니면 `null` (LDP-90) |
| `createdByAdminId` | number \| null | 🆕 대리 예약·연장 예약을 만든 직원. 손님 본인 예약이면 `null` |
| `createdByAdminName` | string | 🆕 만든 직원 이름 (예약 당시 이름). 없으면 `""` |
| `cancelledByAdminId` | number \| null | 🆕 취소한 직원(5.15). 손님 취소·자동 만료·미취소면 `null` |
| `cancelReason` | string | 🆕 직원 취소 사유. 없으면 `""` |
| `createdAt` | string | 🆕 예약 생성 일시 (ISO 8601) — 대리 예약 "생성 날짜" 표시용 |

| `lastPaymentAttemptStatus` | 의미 | 결제 버튼 |
|---|---|---|
| `REQUESTED` | 결제 준비(5.8)만 하고 승인 요청은 안 보냄 — 토스 결제창에서 닫기 등. **돈 안 빠짐** | 열기 |
| 🆕 `CONFIRMING` | 승인 요청(5.9)을 보냈는데 결과 확인 중 — PG 응답 지연·타임아웃, 결제 서버 호출 실패 등. **돈이 빠졌을 수도 있음** | **막기** ("결제 결과를 확인하고 있어요") |
| `SUCCEEDED` | 승인 완료 (예약 확정은 `status = RESERVED`로 확인) | - |
| `FAILED` | 승인 실패 | `status`가 `PENDING_PAYMENT`면 열기 |

> 🆕 `CONFIRMING`(LDP-67): 예약의 시도 중 **하나라도** 확인 중이면 최신 시도가 아니어도 `CONFIRMING`으로 내립니다(LDP-85). 이때 결제 준비(5.8)·다른 시도의 승인(5.9)은 서버도 409 `PAYMENT_CONFIRMING`으로 거절합니다. DB에는 저장하지 않고 응답을 만들 때 계산합니다 — 시도 상태가 `REQUESTED`이고 승인 요청 시각(`payment_attempts.confirm_requested_at`)이 **10분 이내**면 `CONFIRMING`. 10분이 지나도 결과가 확정되지 않으면 다시 `REQUESTED`로 내려가 재결제를 허용합니다(결과를 PG 조회로 확정하는 대사 배치가 아직 없어서). 그 사이 이중 승인이 나도 결제 서버가 `ALREADY_PAID`로 자동 취소합니다(5.9).

| 예약 `status` | 의미 | 재고 |
|---|---|---|
| `PENDING_PAYMENT` | 결제 대기. 결제에 실패해도 `paymentDueAt` 전까지 재시도 가능 | 잡힘 (예약 수 +1) |
| `RESERVED` | 결제 승인, 예약 확정 | 잡힘 (예약 수 +1) |
| 🆕 `PAYMENT_FAILED` | 재시도 불가 실패 (금액 위변조, 최대 시도 5회 초과) | 반환 (예약 수 −1) |
| 🆕 `EXPIRED` | 결제 마감(`paymentDueAt`)까지 결제가 끝나지 않음 — 만료 배치가 1분 간격으로 처리. 마감 순간 결제 확인 중(`CONFIRMING`)이면 결과를 기다렸다가 처리, 만료 뒤 승인이 도착하면 자동 환불 (LDP-92) | 반환 (예약 수 −1) |
| `CANCELLED` | 사용자 취소. 환불은 결제 쪽에서 진행 | 반환 (예약 수 −1) |
| `COMPLETED` | 체크아웃 완료 | - |

---

### 5.2 `POST /api/bookings` — 예약 생성
인증 필요(User). hotel-service에 재고 확인+선점을 요청하고(4.11 `ReserveRoomAvailability`) `PENDING_PAYMENT`로 저장합니다. 🆕 숙박 날짜(체크인~체크아웃 전날)가 모두 **판매 중 + 남은 방 1개 이상**이어야 하며, 예약하면 날짜별 예약 수가 1씩 늘어납니다 — 같은 객실 타입도 보유 수량만큼 같은 날 예약할 수 있습니다(LDP-62). 🆕 `paymentDueAt`을 생성 시각 + 30분으로 채웁니다.

**요청 속성**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `Idempotency-Key` | header | string | N | 🆕 예약 시도마다 화면이 만드는 키(영문·숫자·`-`·`_` 1~64자). 503 뒤 다시 보낼 때 같은 키면 새로 만들지 않고 처음 예약을 돌려줌. 같은 키로 객실·날짜가 다르면 409 `IDEMPOTENCY_KEY_REUSED`, 형식이 틀리면 400 `INVALID_IDEMPOTENCY_KEY` (LDP-240) |
| `roomId` | body | number | Y | 객실 PK |
| `hotelId` | body | number | Y | 호텔 PK |
| `checkInDate` | body | string | Y | 체크인 |
| `checkOutDate` | body | string | Y | 체크아웃 |
| `guestCount` | body | number | Y | 투숙 인원 |
| `poolGuestCount` | body | number | N | 수영장 성인 이용 인원 |
| `loungeGuestCount` | body | number | N | 라운지 성인 이용 인원 |
| `poolChildGuestCount` | body | number | N | 🆕 수영장 소인(36개월~16세) 이용 인원 (LDP-247) |
| `loungeChildGuestCount` | body | number | N | 🆕 라운지 소인(36개월~16세) 이용 인원 (LDP-247) |

> 🆕 시설별 성인 + 소인 인원은 `guestCount`를 넘을 수 없습니다. 넘으면 400 (대리 예약은 `FACILITY_GUEST_COUNT_EXCEEDED`). 36개월 미만은 무료이며 입력하지 않습니다.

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

**응답 (404) — 예약 불가** (매진·판매 중지·판매 정보 없는 날짜가 하나라도 포함)
```json
{
  "statusCode": 404,
  "message": "예약 불가능한 날짜가 포함되어 있습니다.",
  "error": "Not Found"
}
```

---

### 5.3 `GET /api/bookings/me` — 내 예약 목록
인증 필요(User). 최신순. 🆕 상태 조건·페이지 (LDP-241) — **page를 주지 않으면 최신순 앞쪽 `size`건(기본·최대 100)까지만** 돌려줍니다. 잘렸는지는 `total`로 압니다.

| 쿼리 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `status` | string | X | 🆕 예약 상태, 쉼표로 여러 개 (예: 결제 대기 = `PENDING_PAYMENT`, 취소 가능 = `PENDING_PAYMENT,RESERVED`) |
| `page` | number | X | 🆕 페이지 (1부터). 생략하면 최신순 앞쪽 `size`건 |
| `size` | number | X | 🆕 한 페이지 개수 (page를 주면 기본 20, 생략하면 기본 100, 최대 100) |

```shell
curl --request GET \
  --url "http://localhost:3000/api/bookings/me?status=PENDING_PAYMENT&page=1&size=20" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**: 5.1과 동일한 형태(본인 예약만, `bookings` + `total`)

> 🆕 `total` = 조건에 맞는 전체 예약 수 (페이지와 무관). 결제 대기 건수만 필요하면 `status=PENDING_PAYMENT&page=1&size=1`의 `total`을 씁니다(마이페이지 결제 대기 배지). 조건이 잘못되면(예: `size=500`, 없는 `status`) 400, 예약 서비스 장애는 503 `BOOKING_SERVICE_UNAVAILABLE`.

> 🆕 결제 결과 화면은 결제 승인(5.9) 뒤 **예약 단건 조회(5.18)**를 **1초 간격, 최대 10초** 재조회해서 `status`가 `RESERVED`(완료) / `PAYMENT_FAILED`·`EXPIRED`(실패)로 바뀌는지 확인합니다(LDP-241 전에는 이 목록 전체를 다시 불렀음). 결제 승인 응답은 즉시 오지만, 예약 확정은 결제 결과 이벤트(6.6)로 보통 1초 안에 따라옵니다. 🆕 목록 화면에서는 `lastPaymentAttemptStatus = CONFIRMING`인 예약의 결제 버튼을 막습니다(5.1).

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

> **점유율 = `occupiedRoomsToday` ÷ 호실 수** (LDP-254 #536)
> - `occupiedRoomsToday`: 오늘 밤 숙박 중(체크인 ≤ 오늘 < 체크아웃)인 **확정(`RESERVED`) 예약 건수**. 예약 1건 = 호실 1개라서, 같은 객실 종류의 예약도 각각 세고 호실 미배정 예약도 셉니다. 취소 · 결제 대기 예약은 방을 차지하지 않으므로 빼요.
> - 분모(호실 수)는 이 응답에 없음 — `GET /api/hotels/:hotelId/rooms`의 객실 종류별 **`totalCount`(ACTIVE 호실 수, 점검 중 제외) 합계**를 씁니다. 객실 종류 수(목록 길이)로 나누면 안 됩니다.
> - #536 전에는 분자를 객실 종류 수(`COUNT(DISTINCT roomId)`), 분모를 객실 종류 목록 길이로 계산해, 종류 4개 · 호실 20개인 지점에서 예약 1건이 25%로 보였습니다.

---

### 5.5 `GET /api/bookings/{userId}` — 특정 회원 예약 목록
인증 필요(Admin). 응답은 5.1과 동일한 형태(`bookings` + `total`). 🆕 쿼리 `status`·`page`·`size`는 5.3과 같고, page를 주지 않으면 최신순 앞쪽 100건까지입니다 (LDP-241). 지점 관리자·직원에게는 자기 지점 예약만 돌려줍니다 (LDP-178).

```shell
curl --request GET \
  --url "http://localhost:3000/api/bookings/1?page=1&size=20" \
  --header "Authorization: Bearer <adminAccessToken>"
```

---

### 5.6 `PUT /api/bookings/{reservationId}` — 예약 취소
인증 필요(User). 요청 바디 없음. 예약을 `CANCELLED`로 바꾼 뒤(조건부 — `PENDING_PAYMENT`·`RESERVED`일 때만) hotel-service에 재고 반환(4.11 `ReleaseRoomAvailability`, 날짜별 예약 수 −1, 판매 중지는 유지) + payment-service에 환불 요청.

> 🆕 **연쇄 취소** (LDP-90): 원래 예약을 취소하면 연결된 연장 예약(5.16)도 함께 취소되고 각각 환불됩니다. 연장 예약만 취소하면 연장 예약만 취소되고 원래 예약은 유지됩니다. 직원 취소(5.15)도 같은 규칙입니다.

> 🆕 환불은 결제 쪽에서 비동기로 진행됩니다. 이 API는 예약이 `CANCELLED`가 된 것까지만 응답하고, 환불 진행 상태는 결제 내역 API(6.3, 6.5)의 `status`로 확인합니다. 재고 반환·환불 요청이 실패해도 취소 자체는 성공으로 응답합니다.
>
> 🆕 **환불 요청 유실 방지** (LDP-97): 취소와 "환불 필요"(`pending_refunds`) 기록을 한 트랜잭션으로 묶고, 취소 직후 결제 서비스에 한 번 바로 요청합니다. 실패하면(결제 서버 응답 없음·기한 15초 초과) 환불 요청 워커가 30초부터 두 배씩(최대 1시간) 간격으로 전달될 때까지 다시 요청합니다.

**🆕 환불 흐름** (LDP-28)

| 단계 | 결제 `status` | 설명 |
|---|---|---|
| 1 | `APPROVED` → `REFUND_REQUESTED` | 승인된 결제가 있을 때만. 결제가 없으면(결제 전 취소) 아무것도 하지 않음 |
| 2 | PG 취소 요청 | 토스 결제 취소 API (MOCK이면 pg-mock-service) |
| 3 | → `REFUNDED` / `REFUND_FAILED` | 결과를 결제 결과 이벤트(6.6 `PAYMENT_REFUNDED` / `PAYMENT_REFUND_FAILED`)로도 전달 |

- 환불 멱등 키는 **예약 ID로 항상 같은 값**을 만들어 씁니다. 취소가 재시도되거나 두 번 들어와도 환불은 1번만 됩니다(결제 DB UNIQUE + 토스 `Idempotency-Key`).
- `REFUND_FAILED`는 결제 서버의 환불(gRPC `RefundPayment`)을 **같은 환불 키로 다시 호출하면** 재시도됩니다. 자동 재시도는 🆕 **대사 배치**(LDP-97)가 2분부터 두 배씩(최대 1시간) 간격을 늘려 합니다 — 10번 실패하면 `REFUND_MANUAL_REQUIRED`로 옮겨 자동 재시도를 멈춥니다(운영자가 PG 콘솔에서 수동 환불, 알림 없이 상태로만 남김).

```shell
curl --request PUT \
  --url "http://localhost:3000/api/bookings/1" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**: 5.1의 항목 1개 형태(`status: "CANCELLED"`)

**🆕 응답 (409·503) — 이미 끝난 예약에 다시 취소 요청 = 환불 상태 안내** (LDP-97)

예약이 이미 `CANCELLED`·`EXPIRED`·`PAYMENT_FAILED`이면 결제 쪽 환불 상태를 확인해 5.10 형식(`code`·`retryable` 포함)으로 알려 줍니다. 아직 환불을 시작하지 않은 승인 결제(`APPROVED`)면 이 요청으로 환불을 시작합니다. 🆕 실패로 남은 환불(`REFUND_FAILED`)은 이 요청으로 다시 시도하지 **않고** 상태만 알려 줍니다 — 손님이 연달아 눌러도 PG 호출이 늘지 않고, 재시도는 대사 배치가 간격을 늘려 가며 합니다 (LDP-137).

| 결제 쪽 상태 | 상태 | `code` | `retryable` | `message` |
|---|---|---|---|---|
| `REFUND_MANUAL_REQUIRED` | 409 | `REFUND_MANUAL_REQUIRED` | false | 자동 환불이 완료되지 않았습니다. 결제사(토스페이먼츠) 또는 고객센터로 문의해 주세요. |
| `REFUNDED` | 409 | `ALREADY_REFUNDED` | false | 이미 취소되고 환불이 완료된 예약입니다. |
| `REFUND_REQUESTED`·`REFUND_FAILED` | 409 | `REFUND_IN_PROGRESS` | true | 환불을 처리하고 있습니다. 잠시 후 다시 확인해 주세요. |
| 결제 없음(결제 전 취소 등) | 409 | `ALREADY_CANCELLED` | false | 이미 취소되었거나 완료된 예약입니다. |
| 결제 서버 호출 실패 | 503 | `PAYMENT_SERVICE_UNAVAILABLE` | true | 환불 상태를 확인할 수 없습니다. 잠시 후 다시 시도해 주세요. |

```json
{
  "statusCode": 409,
  "error": "Conflict",
  "code": "REFUND_MANUAL_REQUIRED",
  "message": "자동 환불이 완료되지 않았습니다. 결제사(토스페이먼츠) 또는 고객센터로 문의해 주세요.",
  "retryable": false
}
```

> 지금 프론트 화면에는 끝난 예약의 취소 버튼이 없을 수 있습니다. 수동 처리 상태 안내 위치(결제 상세 등)는 9장 후속 논의.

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
| 409 | 🆕 `PAYMENT_CONFIRMING` | 이전 시도가 승인 확인 중(5.1 `CONFIRMING`) — 결과가 나오거나 10분이 지나면 다시 가능 (`retryable: true`, LDP-85) |

---

### 5.9 🆕 `POST /api/bookings/{reservationId}/payment-attempts/confirm` — 결제 승인
인증 필요(User). 본인 예약만 가능합니다.

토스 결제창이 성공 URL(`/reservation/payment/success`)로 돌려보내면, 거기 붙어 온 `paymentKey`·`orderId`·`amount`를 **그대로** 보냅니다. booking-service가 시도와 금액을 대조한 뒤 payment-service에 승인을 요청하고(멱등 키 포함), 결과를 바로 돌려줍니다.

- **금액이 5.8에서 받은 금액과 다르면 거절**합니다(위변조). 이 경우 재시도할 수 없고 예약이 `PAYMENT_FAILED`가 됩니다.
- **같은 `orderId`로 다시 호출하면 처음 결과를 그대로** 돌려줍니다. 성공 화면 새로고침, 중복 클릭에도 결제는 1건입니다.
- 결제 결과(승인·거절·확인 중)는 모두 **200**으로 내려가고 `result`로 구분합니다. 요청 자체가 잘못된 경우만 4xx입니다.
- **MOCK 모드**: 결제 서버가 `PAYMENT_PROVIDER=MOCK`이면 토스 결제창 없이 이 API를 바로 호출합니다. 이때 `paymentKey`는 `mock_{orderId}`로 보내고, 서버는 pg-mock-service로 승인합니다(부하 테스트용). 프론트는 `VITE_PAYMENT_MODE`를 서버와 같은 값으로 맞춥니다. 🆕 **거절 재현**: `paymentKey`를 `mock_fail_{orderId}`처럼 `mock_fail_`로 시작하게 보내면 카드 거절(`PAYMENT_DECLINED`)로 처리됩니다(실패 화면 테스트용).
- 🆕 승인을 요청하기 직전에 승인 요청 시각을 기록합니다. 결과가 확정되기 전까지 예약 응답의 `lastPaymentAttemptStatus`가 `CONFIRMING`으로 나갑니다(5.1).

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `reservationId` | path | number | Y | 예약 PK |
| `paymentKey` | body | string | Y | 토스가 발급한 결제 키 (MOCK: `mock_{orderId}`, 거절 재현: `mock_fail_{orderId}`) |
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
| `UNKNOWN` | PG 응답 지연·타임아웃, 결제 서버 호출 실패. 결과 이벤트가 오면 확정. 🆕 2분 넘게 결과가 없으면 대사 배치(LDP-97)가 PG에 결제 번호로 조회해 승인·실패로 확정하고 같은 결과 이벤트를 보냄. 🆕 확정 못 하면 간격을 늘려(최대 1시간) 다시 조회하고, 24시간이 지나면 `UNKNOWN_MANUAL_REQUIRED`(수동 확인)로 옮김 | "결제 확인 중", 결제 버튼 막기(5.1 `CONFIRMING`), 5.3 재조회 |
| `PROCESSING` | 같은 주문이 이미 처리 중 | `UNKNOWN`과 같음 |

`code` (`result: FAILED`일 때만)

| `code` | `retryable` | 상황 |
|---|---|---|
| `PAYMENT_DECLINED` | true | 카드 거절·잔액 부족 등 PG가 거절 |
| `MAX_PAYMENT_ATTEMPTS_EXCEEDED` | false | 5번째 시도까지 실패 → 예약 `PAYMENT_FAILED` |
| 🆕 `ALREADY_PAID` | false | 같은 예약에 이미 승인된 결제가 있음(동시 결제·재결제로 이중 승인). 이번 승인은 결제 서버가 **즉시 PG 취소**하고, 예약은 기존 결제 기준으로 유지 → "이미 결제가 완료된 예약입니다", 5.3 재조회 |

**실패 응답** (형식은 5.10)

| 상태 | `code` | 상황 |
|---|---|---|
| 400 | (ValidationPipe 기본) | 필수 값 누락·형식 오류 |
| 403 | `NOT_RESERVATION_OWNER` | 본인 예약이 아님 |
| 404 | `PAYMENT_ATTEMPT_NOT_FOUND` | 이 예약에 해당 `orderId` 시도가 없음 |
| 409 | `AMOUNT_MISMATCH` | 금액이 5.8 응답과 다름 → 시도 `FAILED`, 예약 `PAYMENT_FAILED` (`retryable: false`) |
| 409 | `INVALID_RESERVATION_STATUS` | 예약이 `PENDING_PAYMENT`가 아님 |
| 409 | `PAYMENT_DUE_EXPIRED` | `paymentDueAt`이 지남 |
| 409 | 🆕 `PAYMENT_CONFIRMING` | **다른** 시도가 승인 확인 중 — 승인 요청을 보내지 않음(이중 승인 방지). 같은 `orderId` 재호출은 허용 (LDP-85) |
| 🆕 503 | `PAYMENT_SERVICE_UNAVAILABLE` | 예약 서버 연결 실패 등 서버 간 통신 장애 (`retryable: true`) — 잠시 후 같은 요청을 다시 보내면 됨(같은 `orderId`는 결제 1건만 생성) |

> 5.8(결제 준비)도 서버 간 통신 장애 시 같은 503 `PAYMENT_SERVICE_UNAVAILABLE`을 돌려줍니다.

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

**🆕 `code` 전체 목록** (LDP-25 구현 기준 확정)

| `code` | 상태 | `retryable` | 나오는 곳 |
|---|---|---|---|
| `RESERVATION_NOT_FOUND` | 404 | false | 5.8, 5.9 |
| `NOT_RESERVATION_OWNER` | 403 | false | 5.8, 5.9 |
| `INVALID_RESERVATION_STATUS` | 409 | false | 5.8, 5.9 |
| `PAYMENT_DUE_EXPIRED` | 409 | false | 5.8, 5.9 |
| `MAX_PAYMENT_ATTEMPTS_EXCEEDED` | 409 | false | 5.8 (5.9에서는 200 + `result: FAILED`) |
| 🆕 `PAYMENT_CONFIRMING` | 409 | true | 5.8, 5.9 — 이전 결제 승인 확인 중 (LDP-85) |
| `PAYMENT_ATTEMPT_NOT_FOUND` | 404 | true | 5.9 |
| `AMOUNT_MISMATCH` | 409 | false | 5.9 |
| `PAYMENT_SERVICE_UNAVAILABLE` | 503 | true | 5.8, 5.9 |
| `PAYMENT_DECLINED`, `ALREADY_PAID` | 200 (`result: FAILED`) | true / false | 5.9 응답 본문 |

> 코드가 추가·변경되면 이 표를 먼저 고칩니다.

---

### 5.11 🆕 `PUT /api/bookings/{reservationId}/room-unit` — 예약 호실 배정·변경·해제
인증 필요(Admin). 예약에 호실을 배정합니다. 이미 배정돼 있으면 바꾸고, `null`이면 해제합니다 (LDP-89).

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `reservationId` | path | number | Y | 예약 PK |
| `roomUnitId` | body | number \| null | Y | 배정할 호실. **`null` = 배정 해제**. 필드를 아예 빼면 400 (실수로 해제되지 않게) |

```shell
curl --request PUT \
  --url "http://localhost:3000/api/bookings/12/room-unit" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{ "roomUnitId": 1 }'
```

**응답 (200 OK)**: 5.1 예약 항목 (`roomUnitId`·`roomNumber` 채워짐)

| 규칙 | 어기면 |
|---|---|
| 예약이 결제 대기(`PENDING_PAYMENT`)·예약 확정(`RESERVED`) | 409 `INVALID_RESERVATION_STATUS` |
| 호실이 예약과 **같은 객실 종류·같은 지점**이고 `ACTIVE` | 409 `ROOM_UNIT_NOT_ASSIGNABLE` |
| 같은 호실·겹치는 기간(체크인 < 상대 체크아웃 && 체크아웃 > 상대 체크인)에 다른 배정 없음 | 409 `ROOM_UNIT_ASSIGNMENT_CONFLICT` |
| 두 직원이 동시에 같은 호실을 배정하면 **하나만 성공** (호실별 DB 잠금, 최대 5초 대기) | 나머지는 409 `ROOM_UNIT_ASSIGNMENT_CONFLICT`, 잠금 대기 초과면 409 `ROOM_UNIT_BUSY`(`retryable: true`) |

> 체크아웃 날짜와 다음 손님 체크인 날짜가 같은 날이면 겹치지 않습니다 (11/3 체크아웃 → 같은 방 11/3 체크인 가능).
> 취소·만료·결제 실패된 예약에 남은 배정은 호실을 막지 않습니다.

---

### 5.12 🆕 `GET /api/hotels/{hotelId}/unit-assignments` — 기간별 호실 배정 현황
인증 필요(Admin). 호실마다 기간과 겹치는 배정 예약과, **아직 배정 안 된 예약**(직원이 배정할 목록)을 돌려줍니다 (LDP-89). 주소는 hotels 아래지만 배정 정보라 5장에 둡니다.

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `startDate` | query | string | Y | 시작일(포함), `YYYY-MM-DD` |
| `endDate` | query | string | Y | 종료일(포함). 시작일부터 **최대 31일** |
| `roomId` | query | number | N | 객실 종류로 거르기 |

```shell
curl --request GET \
  --url "http://localhost:3000/api/hotels/1/unit-assignments?startDate=2026-11-01&endDate=2026-11-07&roomId=1" \
  --header "Authorization: Bearer <adminAccessToken>"
```

**응답 (200 OK)**
```json
{
  "hotelId": 1,
  "startDate": "2026-11-01",
  "endDate": "2026-11-07",
  "units": [
    {
      "roomUnitId": 1, "roomNumber": "201", "floor": 2,
      "roomId": 1, "roomName": "디럭스 더블룸", "hotelId": 1, "status": "ACTIVE",
      "assignments": [
        {
          "reservationId": 12, "checkInDate": "2026-11-01", "checkOutDate": "2026-11-03",
          "reservationStatus": "RESERVED", "userId": 7, "guestName": "홍길동"
        }
      ]
    }
  ],
  "unassigned": [
    { "reservationId": 15, "roomId": 1, "checkInDate": "2026-11-02", "checkOutDate": "2026-11-04",
      "reservationStatus": "PENDING_PAYMENT", "userId": 9, "guestName": "김철수" }
  ]
}
```

- `units`에는 점검 중 호실도 포함됩니다 (`status`로 구분)
- `assignments`·`unassigned`에는 **결제 대기·예약 확정** 예약만 (취소·만료·결제 실패·완료 제외). 숙박 기간이 조회 기간과 하루라도 겹치면 포함
- `guestName`은 회원 정보에서 조회합니다. 조회에 실패하면 빈 문자열 `""`(목록은 그대로 보임)
- 400: 날짜 형식 오류, 종료일 < 시작일, 31일 초과 (`INVALID_DATE_RANGE`)

---

### 5.13 🆕 호실 관리·배정 실패 코드 (4.12~4.17, 5.11, 5.12)

응답 형식은 5.10과 같습니다.

| `code` | 상태 | `retryable` | 상황 |
|---|---|---|---|
| `HOTEL_NOT_FOUND` | 404 | false | 호텔이 없음 |
| `ROOM_NOT_FOUND` | 404 | false | 객실 종류가 없음 (다른 지점 것 포함) |
| `ROOM_UNIT_NOT_FOUND` | 404 | false | 호실이 없음 (다른 지점 호실 포함) |
| `RESERVATION_NOT_FOUND` | 404 | false | 예약이 없음 |
| `ROOM_NUMBER_DUPLICATED` | 409 | false | 같은 지점에 같은 방 번호 |
| `ROOM_UNIT_OVERBOOKING` | 409 | false | 점검하면 예약 수가 보유 수량을 넘음 |
| `ROOM_UNIT_HAS_ASSIGNMENTS` | 409 | false | 점검하려는 호실에 미래 배정이 있음 |
| `ROOM_UNIT_NOT_ASSIGNABLE` | 409 | false | 다른 객실 종류·다른 지점 호실이거나 점검 중 |
| `ROOM_UNIT_ASSIGNMENT_CONFLICT` | 409 | false | 같은 호실·겹치는 기간에 다른 배정 있음 |
| `ROOM_UNIT_BUSY` | 409 | true | 다른 직원이 같은 호실을 배정하는 중 (잠시 후 재시도) |
| `INVALID_RESERVATION_STATUS` | 409 | false | 취소·만료·결제 실패·완료된 예약에 배정 |
| `INVALID_DATE_RANGE` | 400 | false | 배정 현황 기간 오류 (5.12) |
| (ValidationPipe) | 400 | - | 방 번호·층·상태·날짜 형식 (`code` 없이 NestJS 기본 형식) |
| `HOTEL_SERVICE_UNAVAILABLE`, `BOOKING_SERVICE_UNAVAILABLE` | 503 | true | 서버 간 통신 장애 |

---

### 5.14 🆕 `POST /api/bookings/admin` — 관리자 대리 예약 생성
인증 필요(Admin). 직원이 **회원 명의로** 예약을 만듭니다 (LDP-90). 예약은 회원만 할 수 있습니다(비회원 없음).

- 결제는 **손님이 앱에서** 합니다 — 직원이 만든 예약도 손님의 내 예약(5.3)에 결제 대기로 나타나고, 결제(5.8·5.9)하면 확정됩니다
- 결제 마감(`paymentDueAt`) = **생성한 날 밤 자정**(한국 시간). 자정까지 30분이 안 남았으면 생성 + 30분
- 재고·금액 계산은 손님 예약(5.2)과 같고, 만든 직원(`createdByAdminId`, `createdByAdminName`)이 기록됩니다

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `userId` | body | number | Y | 예약할 회원 (없으면 404 `USER_NOT_FOUND`) |
| `roomId`, `hotelId`, `checkInDate`, `checkOutDate`, `guestCount` | body | | Y | 5.2와 같음 |
| `poolGuestCount`, `loungeGuestCount`, `poolChildGuestCount`, `loungeChildGuestCount` | body | number | N | 5.2와 같음 |
| `Idempotency-Key` | header | string | N | 🆕 5.2와 같음. 키는 예약 대상 회원 기준으로 구분 (LDP-243) |

```shell
curl --request POST \
  --url "http://localhost:3000/api/bookings/admin" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{ "userId": 7, "roomId": 1, "hotelId": 1, "checkInDate": "2026-11-01", "checkOutDate": "2026-11-03", "guestCount": 2 }'
```

**응답 (201 Created)**: 5.1 예약 항목 (`status: "PENDING_PAYMENT"`, `createdByAdminId`·`createdByAdminName` 채워짐)

---

### 5.15 🆕 `POST /api/bookings/{reservationId}/admin-cancel` — 직원 취소
인증 필요(Admin). 결제 대기·예약 확정 예약을 **모두** 취소할 수 있습니다 (LDP-90).

- 손님 취소(5.6)와 같은 경로로 재고 반환, 결제됐으면 **전액 환불**
- 취소한 직원(`cancelledByAdminId`)·사유(`cancelReason`) 기록
- 원래 예약이면 연결된 **연장 예약도 같은 사유로 함께 취소**

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `cancelReason` | body | string | Y | 1~255자 자유 입력 (손님 요청, 노쇼, 중복 예약 등). 앞뒤 공백은 지움 |

```shell
curl --request POST \
  --url "http://localhost:3000/api/bookings/12/admin-cancel" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{ "cancelReason": "손님 전화 요청" }'
```

**응답 (200 OK)**: 5.1 예약 항목 (`status: "CANCELLED"`, `cancelledByAdminId`·`cancelReason` 채워짐)

---

### 5.16 🆕 `POST /api/bookings/{reservationId}/extensions` — 투숙 연장 예약 생성
인증 필요(Admin). 예약 확정(`RESERVED`)된 예약의 **체크아웃부터 새 예약을 이어 붙입니다** (LDP-90).

- 새 예약: 같은 회원·같은 객실 종류·같은 인원, 체크인 = 연장할 예약의 체크아웃, 체크아웃 = 요청 값. 편의시설은 포함하지 않음
- 결제는 손님이 앱에서, 결제 마감은 대리 예약(5.14)과 같은 규칙. 만든 직원 기록
- `linkedReservationId` = **맨 처음 원래 예약**. 연장의 연장은 **가장 최근 연장 예약 번호로 요청**하면 그 체크아웃부터 이어 붙이고, 연결은 원래 예약으로 합니다 → 원래 예약을 취소하면 연장분이 모두 함께 취소됨
- `keepSameRoomUnit`(기본 `true`): 연장할 예약에 배정된 호실이 연장 기간에 비어 있으면 **같은 호실로 배정**, 다른 배정이 있거나 점검 중이면 **미배정**(`roomUnitId: null`)으로 만들고 직원이 배정(5.11)

| 속성 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `reservationId` | path | number | Y | 연장할 예약 (연장의 연장이면 가장 최근 연장 예약) |
| `checkOutDate` | body | string | Y | 새 체크아웃 `YYYY-MM-DD` (연장할 예약의 체크아웃보다 뒤) |
| `keepSameRoomUnit` | body | boolean | N | 같은 호실 배정 시도 (기본 `true`) |

```shell
curl --request POST \
  --url "http://localhost:3000/api/bookings/12/extensions" \
  --header "Authorization: Bearer <adminAccessToken>" \
  --header "Content-Type: application/json" \
  --data '{ "checkOutDate": "2026-11-05", "keepSameRoomUnit": true }'
```

**응답 (201 Created)**: 5.1 예약 항목 (새 연장 예약, `linkedReservationId` 채워짐)

---

### 5.17 🆕 관리자 예약 실패 코드 (5.14~5.16)

응답 형식은 5.10과 같습니다.

| `code` | 상태 | `retryable` | 상황 |
|---|---|---|---|
| `USER_NOT_FOUND` | 404 | false | 지정한 회원이 없음 (5.14) |
| `RESERVATION_NOT_FOUND` | 404 | false | 예약이 없음 (5.15, 5.16) |
| `INVALID_RESERVATION_STATUS` | 409 | false | 이미 취소·만료·실패·완료된 예약 취소 / 예약 확정이 아닌 예약 연장 |
| `ROOM_NOT_AVAILABLE` | 409 | false | 매진·판매 중지·판매 정보 없는 날짜 포함 (5.14, 5.16) |
| `FACILITY_NOT_AVAILABLE` | 409 | false | 호텔에 없는 편의시설 선택 (5.14) |
| `INVALID_EXTENSION_DATES` | 400 | false | 연장 체크아웃이 기존 체크아웃과 같거나 빠름 |
| `INVALID_BOOKING_DATES` | 400 | false | 체크아웃이 체크인보다 이르거나 같음 (5.14) |
| `INVALID_CANCEL_REASON` | 400 | false | 취소 사유가 비었거나 255자 초과 |
| (ValidationPipe) | 400 | - | 필수 값 누락·날짜 형식·사유 길이 (`code` 없이 NestJS 기본 형식) |
| `USER_SERVICE_UNAVAILABLE`, `HOTEL_SERVICE_UNAVAILABLE`, `BOOKING_SERVICE_UNAVAILABLE` | 503 | true | 서버 간 통신 장애 |

> 결제 마감이 지난 결제 대기 예약은 만료 배치가 자동으로 `EXPIRED`로 바꾸고 재고를 돌려놓습니다 (LDP-92, 5.1).

---

### 5.18 🆕 `GET /api/bookings/me/{reservationId}` — 내 예약 단건 조회
인증 필요(User). 본인 예약 한 건을 목록(5.3)과 같은 형태(결제 시도 상태·방 번호 포함)로 돌려줍니다. 결제 확정 대기 화면·예약 상세·예약 완료 화면이 목록 전체 대신 씁니다 (LDP-241 #512).

```shell
curl --request GET \
  --url "http://localhost:3000/api/bookings/me/1" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**: 5.1의 항목 1개 형태

**응답 (404) — 없는 예약 또는 다른 회원의 예약** (실패 응답 형식은 5.10과 같음)
```json
{
  "statusCode": 404,
  "error": "Not Found",
  "code": "RESERVATION_NOT_FOUND",
  "message": "존재하지 않는 예약입니다.",
  "retryable": false
}
```

> 다른 회원의 예약도 403이 아니라 404로 답해 예약 번호가 있는지 알 수 없게 합니다. 예약 서비스 장애는 503 `BOOKING_SERVICE_UNAVAILABLE`.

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
> | `UNKNOWN` | PG 응답 지연·타임아웃 — 🆕 대사 배치가 PG 조회(결제 번호)로 `APPROVED`/`FAILED` 확정 (LDP-97) |
> | `REFUND_REQUESTED` | 환불 요청, 처리 중 |
> | `REFUND_FAILED` | 환불 실패 — 🆕 대사 배치가 같은 환불 키로 간격을 늘려(2분→최대 1시간) 자동 재시도 중 (LDP-97, 5.6) |
> | `REFUNDED` | 환불 완료 (2차의 `refunded`) |
> | 🆕 `REFUND_MANUAL_REQUIRED` | 환불을 10번 시도해도 실패(또는 환불 키 없음) → 자동 재시도 중단, 운영자가 PG 콘솔에서 수동 환불 (LDP-97) |
> | 🆕 `UNKNOWN_MANUAL_REQUIRED` | 결과 불명 결제를 24시간 안에 확정하지 못함 → 자동 조회 중단, 운영자가 PG 콘솔에서 확인 (LDP-97) |

### 6.1 ~~`POST /api/payments` — 결제 요청~~ (제거됨)

> **제거됨** (#189, 2026-10-20): 2차 방식(pg-mock 즉시 승인)은 api-gateway에서 지웠습니다. 결제는 예약 쪽 API **5.8 결제 준비 → (토스 결제창) → 5.9 결제 승인**으로만 진행합니다. 부하 테스트도 5.8 → 5.9 MOCK 모드를 씁니다. 결제 응답 형식은 6.5를 보세요.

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
인증 필요(User). 최신순. 🆕 조건·페이지 (LDP-241) — **page를 주지 않으면 최신순 앞쪽 `size`건(기본·최대 100)까지만** 돌려줍니다.

| 쿼리 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `reservationId` | number | X | 🆕 이 예약의 결제만. 실패·재시도 결제가 있으면 여러 건일 수 있어 목록으로 돌려줌 — 환불 상태 표시용 |
| `page` | number | X | 🆕 페이지 (1부터). 생략하면 최신순 앞쪽 `size`건 |
| `size` | number | X | 🆕 한 페이지 개수 (page를 주면 기본 20, 생략하면 기본 100, 최대 100) |

```shell
curl --request GET \
  --url "http://localhost:3000/api/payments/me?page=1&size=20" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**
```json
{
  "payments": [
    {
      "paymentId": 1,
      "reservationId": 1,
      "approvalNumber": "",
      "amount": 400000,
      "paymentMethod": "간편결제 · 토스페이",
      "status": "APPROVED",
      "paidAt": "2026-08-16T10:00:03Z",
      "userId": 1,
      "receiptUrl": "https://dashboard.tosspayments.com/receipt/redirection?transactionId=...",
      "refundedAt": ""
    }
  ],
  "total": 1
}
```

> `status`는 6장 머리의 9종입니다. 승인 전(`PROCESSING` 등) 결제는 `approvalNumber`, `paidAt`이 빈 문자열(`""`)로 내려옵니다.

> 🆕 `total` = 조건에 맞는 전체 결제 수 (페이지와 무관). 조건이 잘못되면 400, 결제 서비스 장애는 503 `PAYMENT_SERVICE_UNAVAILABLE`.

| 필드 | 설명 |
|---|---|
| `paymentMethod` | 🆕 토스 결제 수단. 카드면 `카드`, 간편결제면 `간편결제 · 토스페이`처럼 어느 간편결제인지까지 (LDP-124). MOCK은 `CARD` |
| `approvalNumber` | 카드 승인 번호. **카드 결제에만 있고** 간편결제(토스페이 등)는 토스 응답에 카드 정보가 없어 빈 문자열 |
| `receiptUrl` | 🆕 토스 영수증 주소 — 결제·취소 내역 확인용(새 창으로 열기). 환불 뒤에도 같은 주소. MOCK·승인 전 결제는 빈 문자열 (LDP-124) |
| `refundedAt` | 🆕 환불 완료 시각 (ISO 8601) — 취소 결과 화면의 "환불일시". 환불 전이면 빈 문자열 (LDP-139) |

---

### 6.4 `GET /api/payments/users/{userId}` — 특정 회원 결제 목록
인증 필요(Admin). 응답은 6.3과 동일한 형태(`payments` + `total`). 🆕 page를 주지 않으면 최신순 앞쪽 100건까지입니다 (LDP-241).

| 쿼리 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `reservationIds` | string | X | 🆕 이 예약들의 결제만, 쉼표로 여러 개 (최대 100개 — 관리자 예약 목록이 지금 페이지의 예약만 조회) |
| `page` | number | X | 🆕 페이지 (1부터) |
| `size` | number | X | 🆕 한 페이지 개수 (page를 주면 기본 20, 생략하면 기본 100, 최대 100) |

```shell
curl --request GET \
  --url "http://localhost:3000/api/payments/users/1?reservationIds=12,15" \
  --header "Authorization: Bearer <adminAccessToken>"
```

> 지점 관리자·직원에게는 자기 지점 예약의 결제만 돌려줍니다 (LDP-178). 결제에는 지점 정보가 없어 그 회원의 지점 예약 번호로 거릅니다.

---

### 6.5 `GET /api/payments/{paymentId}` — 결제 상세 조회
인증 필요(Admin). 지점 관리자·직원은 자기 지점 예약의 결제만 볼 수 있습니다 (LDP-178). 손님은 6.7을 씁니다.

```shell
curl --request GET \
  --url "http://localhost:3000/api/payments/1" \
  --header "Authorization: Bearer <adminAccessToken>"
```

**응답 (200 OK)**: 6.3의 `payments` 항목 1개와 동일한 형태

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
| `PAYMENT_APPROVED` | 결제 승인 | 예약 `PENDING_PAYMENT` → `RESERVED`, 시도 `SUCCEEDED`. 🆕 예약이 이미 끝났으면(취소·만료·결제 실패) `pending_refunds`에 남기고 환불 요청 워커가 자동 환불 (LDP-97) |
| `PAYMENT_FAILED` | 결제 거절 (`retryable` 포함) | 시도 `FAILED`. 재시도 불가면 예약 → `PAYMENT_FAILED`, 재고 반환 |
| `PAYMENT_REFUNDED` | 환불 완료 | 예약은 이미 `CANCELLED`. 환불 완료만 기록 |
| `PAYMENT_REFUND_FAILED` | 환불 실패 | 기록만 (결제 쪽 대사 배치가 간격을 늘려 재시도, 10번 실패하면 결제 상태 `REFUND_MANUAL_REQUIRED` — 예약 쪽으로 따로 이벤트를 보내지 않음) |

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

**🆕 페이로드 필드** (LDP-26 구현 기준 확정, `libs/common/src/sqs/sqs.ts`의 `PaymentResultEvent`)

| 필드 | 타입 | 설명 |
|---|---|---|
| `eventId` | string (UUID) | `payment_outbox.event_id`. 중복 제거 ID이자 `payment_result_inbox.event_id`(UNIQUE) |
| `eventType` | string | 위 4종 |
| `reservationId` | number | 예약 ID (FIFO 그룹) |
| `paymentId` | number | 결제 DB `payments.paymentId` |
| `orderId` | string | 결제 시도 주문번호. **환불 이벤트에는 없을 수 있음** |
| `amount` | number | 결제 금액 |
| `retryable` | boolean | `PAYMENT_FAILED`에서 재시도 가능 여부 (나머지는 `false`) |
| `occurredAt` | string | 발생 시각 (ISO 8601) |

**🆕 전달·처리 규칙**

| 구간 | 규칙 |
|---|---|
| 기록 | 결제 상태 변경과 `payment_outbox` INSERT를 **한 트랜잭션**으로 (결과는 저장됐는데 이벤트가 사라지는 일 방지) |
| 발행 | 🆕 발행기가 0.5초마다 미발행 행을 짧은 트랜잭션에서 맡고(`locked_until` lease 30초) 바로 커밋 → **트랜잭션 밖에서** `SendMessageBatch`(최대 10건)로 전송 → 성공한 행만 `published_at` 기록. 같은 예약에 앞선 미발행 이벤트가 있으면 가져가지 않아 결제 서버가 여러 대여도 예약별 순서 유지. 보내지 못한 건은 3초 뒤 다시 (LDP-97) |
| 수신 | booking-service가 롱 폴링으로 받아 `payment_result_inbox` 기록 + 예약·시도 상태 변경을 한 트랜잭션으로. 성공한 메시지만 큐에서 삭제. 🆕 만료·취소된 예약에 승인이 오면 환불은 직접 부르지 않고 같은 트랜잭션에 `pending_refunds`만 남김 → 환불 요청 워커가 요청 (결제 서버가 느려도 수신이 밀리지 않음, LDP-97) |
| 중복 | 같은 `eventId`가 다시 오면 inbox UNIQUE로 건너뜀 |
| 실패 | 처리 실패 시 지우지 않음 → 30초 뒤 재전송, **5번** 받아도 실패하면 DLQ(`payment-result-dlq.fifo`)로 이동 |
| 로컬 | ElasticMQ(SQS 호환)로 같은 큐 이름·설정 사용 (`docker-compose.yml`의 `elasticmq`) |

> 웹훅 큐·결제결과 큐 각각 **DLQ(재시도 초과 큐)**를 둬서, 반복 실패한 메시지가 유실되지 않고 별도로 쌓이게 합니다.

---

### 6.7 🆕 `GET /api/payments/me/{paymentId}` — 내 결제 단건 조회
인증 필요(User). 본인 결제 한 건을 돌려줍니다. 결제 상세 화면이 결제 목록 전체 대신 씁니다 (LDP-241 #512). 관리자용 6.5는 소유자를 확인하지 않아 손님이 쓸 수 없습니다.

```shell
curl --request GET \
  --url "http://localhost:3000/api/payments/me/1" \
  --header "Authorization: Bearer <accessToken>"
```

**응답 (200 OK)**: 6.3의 `payments` 항목 1개와 동일한 형태

**응답 (404) — 없는 결제 또는 다른 회원의 결제** (실패 응답 형식은 5.10과 같음)
```json
{
  "statusCode": 404,
  "error": "Not Found",
  "code": "PAYMENT_NOT_FOUND",
  "message": "존재하지 않는 결제내역입니다.",
  "retryable": false
}
```

> 다른 회원의 결제도 404로 답합니다. 결제 서비스 장애는 503 `PAYMENT_SERVICE_UNAVAILABLE`. 예약 하나의 결제(실패·재시도 포함)를 모두 보려면 6.3 `?reservationId=`를 씁니다.

---

## 7. ChatBotService API

### 7.1 `POST /api/chat-bots/messages` — 챗봇에게 메시지 전송
인증 불필요(토큰 선택). 토큰이 있으면 DynamoDB에 대화 이력 저장, 없으면 1회성. **IP당 분당 10회 제한.** 🆕 `message`는 **최대 500자**, 넘으면 400 (LDP-212).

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
| 409 | Conflict | 이미 처리된 상태(중복 결제, 이미 취소된 예약), 🆕 결제 마감 경과·결제 시도 5회 초과·금액 불일치, 🆕 방 번호 중복·점검 거절·호실 배정 충돌 (5.13), 🆕 끝난 예약 취소 재요청 시 환불 상태 안내 (5.6) |
| 🆕 413 | Payload Too Large | 요청 본문 1MB 초과 (공통 규칙) |
| 429 | Too Many Requests | 챗봇 메시지 전송 제한(IP당 분당 10회) |
| 500 | Internal Server Error | 마이크로서비스 간 통신 장애 등 |
| 502 | Bad Gateway | PG 서버 호출/승인 실패 |
| 🆕 503 | Service Unavailable | 결제 준비·승인 중 서버 간 통신 장애 (`PAYMENT_SERVICE_UNAVAILABLE`, 재시도 가능), 🆕 호실 관리·배정 중 통신 장애 (5.13), 🆕 환불 상태 확인 실패 (5.6) |

---

## 9. 후속 논의 항목
- 전역 예외 필터 도입 — 공통 규칙(`{error, code}`)과 실제 구현(`{statusCode, message, error}`) 불일치 해소
- ~~`/health/live`, `/health/ready` 전용 엔드포인트 추가~~ → 전 서비스 `GET /health`로 반영 완료(1장, LDP-29). liveness/readiness 분리는 필요해지면 검토
- ~~🆕 토스 결제위젯 연동 시 `customerKey`(고객 식별 키)를 5.8 응답에 추가할지 결정~~ → 프론트가 비회원 키(`ANONYMOUS`)로 연동해(#240) 5.8 응답에 추가하지 않음. 저장 카드·회원별 결제 수단이 필요해지면 다시 검토
- ~~🆕 새 결제 흐름 반영 후 6.1 `POST /api/payments` 제거~~ → #189에서 제거 (6.1)
- 결제 웹훅 수신 엔드포인트의 실제 공개 주소(dev: API Gateway+Lambda, prod: 결제 VPC ALB+WAF) 확정 후 6.2 URL 갱신
- 토스페이먼츠 실연동 후 `PaymentWebhookDto` 필드가 토스 실제 스펙에 맞게 변경될 수 있음
- 온프레미스 결제 VM의 Tailscale ACL 세부 태그 규칙 확정
- ~~🆕 대사 배치 — `UNKNOWN` 결제를 토스 조회로 확정, `REFUND_FAILED` 자동 재시도~~ → LDP-97에서 구현 (5.6·5.9·6장 반영)
- 🆕 토스 웹훅 도입 후 대사 배치 기준 완화(예: 10분 이상 된 건, 5분 간격) — 웹훅 DLQ·오류 알람을 먼저 갖춘 뒤 (LDP-97 후속)
- 🆕 수동 처리 상태(`REFUND_MANUAL_REQUIRED`·`UNKNOWN_MANUAL_REQUIRED`)를 PG 콘솔에서 처리한 뒤 DB 상태를 정리하는 절차 (LDP-97 후속)
- 🆕 프론트의 환불 상태 안내 위치 — 끝난 예약에는 취소 버튼이 없어 5.6 재요청 응답을 볼 수 없음. 결제 상세(6.5)에서 수동 처리 상태를 안내할지 (LDP-97 후속)
- ~~🆕 만료 배치 — `paymentDueAt`이 지난 `PENDING_PAYMENT` → `EXPIRED` + 재고 반환~~ → LDP-92에서 구현 (1분 간격, 결제 확인 중 보류, 만료 후 승인 시 자동 환불)
- 🆕 관리자 판매 중지 REST API 공개 여부 (현재 gRPC `SetRoomAvailability`만 있음, 4.11)
- ~~🆕 관리자 대시보드 점유율 분모: 객실 수 대신 보유 수량(`totalCount`) 합계 사용 (5.4)~~ → LDP-254(#536)에서 반영
- ~~🆕 4.8 보유 수량 축소 거절이 404로 나가는 것 → 409로 바꿀지~~ → LDP-89에서 보유 수량 직접 입력이 없어져 해당 없음 (축소는 점검 API의 409 `ROOM_UNIT_OVERBOOKING`)
- 🆕 호실 점검(4.16)의 "미래 배정 확인"은 gateway가 점검 직전에 booking-service에 묻는 방식이라, 확인과 점검 사이 아주 짧은 순간에 같은 호실 배정이 끼어들 수 있음 — 생기면 배정 현황(5.12)에 점검 중 호실의 배정으로 보이므로 직원이 옮기면 됨. 오버부킹(예약 수 > 방 수)은 DB 잠금으로 막혀 있음 (LDP-89)
- ~~🆕 관리자 대시보드 점유율: 호실 배정 기준(배정된 호실 수 / ACTIVE 호실 수)으로 바꿀지 (5.4)~~ → LDP-254(#536)에서 **확정 예약 건수 ÷ ACTIVE 호실 수**로 결정 (호실 미배정 예약도 방을 차지하므로 배정 기준은 쓰지 않음)
