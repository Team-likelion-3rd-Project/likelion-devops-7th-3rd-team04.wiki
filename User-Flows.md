# User Flows

> **기준:** 3차 저장소 `frontend`의 라우트(`frontend/src/App.tsx`, `frontend/src/admin/AdminApp.tsx`)와 API 호출 코드(`frontend/src/api/*`). 2차 최종 코드(`c6356bd`)를 #34에서 이전한 것이라 분석 내용이 그대로 유효합니다. · 작성 2026-10-08 (#21) · 현행화 2026-10-13 (#59) · 2026-10-22 (가입·탈퇴 오류, 토스 결제위젯, 예약 관리, 401 자동 재발급, 영수증) · 2026-11-10 (화면별 API를 현재 코드에 맞춤 — 레거시 `POST /api/payments` 제거 #189, 내 예약·결제 단건 조회·페이지 #512, 요청 제한·`trust proxy`)
> **표시:** 🔒 로그인 필요 · 🛡️ 관리자 전용 · ⚠️ 3차에서 바뀌거나 개선할 부분
> **함께 보기:** API 요청·응답 형식은 [API Specification](API-Specification), 데이터 구조와 결제 흐름은 [ERD](ERD#결제-흐름과-테이블)
> 결제는 3차 흐름(결제 준비 → 토스 결제위젯 또는 MOCK → 승인 → SQS로 예약 확정)으로 바뀌었습니다 (PR #86, #240). 4는 2차 기록이고, 현재 흐름은 [4-2](#4-2-결제-3차-목표-토스--결제-분리)를 보세요.

## 목차
1. [화면 지도](#화면-지도)
2. [화면 목록](#화면-목록)
3. [회원가입 · 로그인](#1-회원가입--로그인)
4. [호텔 둘러보기 (비회원)](#2-호텔-둘러보기-비회원)
5. [객실 검색 · 예약 생성](#3-객실-검색--예약-생성)
6. [결제](#4-결제-현재-모의-결제)
7. [결제 대기 예약 다시 결제](#5-결제-대기-예약-다시-결제)
8. [내 예약 확인 · 취소](#6-내-예약-확인--취소)
9. [결제 내역](#7-결제-내역)
10. [회원 정보 · 비밀번호 · 탈퇴](#8-회원-정보--비밀번호--탈퇴)
11. [챗봇](#9-챗봇)
12. [관리자](#10-관리자)
13. [공통 예외 처리](#공통-예외-처리)
14. [성능 테스트 시나리오와의 연결](#성능-테스트-시나리오와의-연결)
15. [3차 개선 포인트](#3차-개선-포인트)
16. [확인 필요 (팀 결정)](#확인-필요-팀-결정)

---

## 화면 지도

```mermaid
flowchart TD
  MAIN["메인 /"] --> HOTELS["호텔 목록 /hotels"]
  MAIN --> PHILO["브랜드 소개 /philosophy/:slug"]
  MAIN --> NOTICE["공지 /notices ⚠️ 빈 화면"]
  HOTELS --> HDETAIL["호텔 상세 /hotels/:hotelId"]
  HDETAIL --> STAY["객실 소개 /hotels/:hotelId/stay"]
  HDETAIL --> WATERS["부대시설 /hotels/:hotelId/waters"]
  STAY --> RDETAIL["객실 상세 /hotels/:hotelId/rooms/:roomId"]

  MAIN --> RES["① 예약 조건 /reservation"]
  RES --> RSEL["② 객실 선택 /reservation/rooms"]
  RSEL --> ROPT["③ 옵션·요금 /reservation/options"]
  ROPT -- "🔒 예약 생성" --> RDONE["④ 예약 완료 /reservation/complete/:id"]
  RDONE -- "결제하기" --> PAY{{"결제 모달"}}
  PAY --> PAYDONE{{"결제 완료 모달"}}
  PAYDONE --> PAYLIST

  subgraph ACCOUNT["🔒 마이페이지 (AccountLayout 사이드바)"]
    MY["회원 정보 /mypage"]
    PW["비밀번호 변경 /mypage/password"]
    WD["회원 탈퇴 /mypage/withdraw"]
    RLIST["예약 내역 /mypage/reservations"]
    RDET["예약 상세 /mypage/reservations/:id"]
    PAYLIST["결제 내역 /mypage/payments"]
    PEND["결제 대기 /mypage/payments/pending"]
    PDET["결제 상세 /mypage/payments/:id"]
  end
  RLIST --> RDET
  RDET -- "결제하기 / 취소" --> PAY
  PEND -- "결제하기" --> PAY
  PAYLIST --> PDET
  PDET --> RDET

  LOGIN["로그인 /login"] <--> SIGNUP["회원가입 /signup"]
  CHAT(["챗봇 위젯 · 모든 고객 화면"])
```

관리자 화면(`/admin/*`)은 고객 화면과 레이아웃과 라우트가 완전히 분리되어 있습니다. [10. 관리자](#10-관리자)에서 다룹니다.

**요청 경로 (3차 기준)**

| 환경 | 화면 | API |
|---|---|---|
| 온프레미스 (개발 환경) | 클러스터에 배포하지 않고 **개발자 PC에서 `npm run dev`** (`localhost:5173`, 온프레미스 설계 §8) | 브라우저는 `localhost:5173/api`로 호출하고, **Vite 개발 서버 `/api` 프록시**가 Tailscale로 `http://k8s-control-plane.<tailnet>.ts.net:30080`(Traefik → api-gateway)에 전달. 같은 출처라 로그인 쿠키(SameSite=Lax)가 동작 (#70) |
| AWS (운영) | `example.com` → CloudFront → **S3 정적 호스팅** | `api.example.com` → ALB → 워커 노드 api-gateway. 화면에서 `/api`를 어떻게 부를지(CloudFront `/api/*` 경로 추가 또는 빌드 시 API 주소 지정)는 결정 중 |

API 주소는 빌드할 때 `VITE_API_URL`로 정해져요(비어 있으면 같은 출처 `/api`).

## 화면 목록

### 고객 (27개 라우트 + 챗봇 위젯)

| 구분 | 경로 | 컴포넌트 | 로그인 | 호출 API |
|---|---|---|---|---|
| 메인 | `/` | MainPage | - | - |
| 브랜드 소개 | `/philosophy/:slug` | PhilosophyPage | - | - (정적) |
| 호텔 목록 | `/hotels` | HotelsPage | - | `GET /api/hotels` (사진은 프론트 `data/hotels.ts`) |
| 호텔 상세 | `/hotels/:hotelId` | HotelDetailPage | - | `GET /api/hotels`, `GET /api/notices?hotelId=` (지점 소식) |
| 객실 소개 | `/hotels/:hotelId/stay` | HotelStayPage | - | `GET /api/hotels/:hotelId/rooms` |
| 객실 상세 | `/hotels/:hotelId/rooms/:roomId` | RoomDetailPage | - | `GET /api/hotels/:hotelId/rooms/:roomId` |
| 부대시설 | `/hotels/:hotelId/waters` | HotelWatersPage | - | - ⚠️ 규정 하드코딩 |
| 공지 | `/notices` | NoticesPage | - | `GET /api/notices` (지점 필터 `hotelId`) |
| 예약 조건 | `/reservation` | ReservationPage | - | - |
| 객실 선택 | `/reservation/rooms` | RoomSelectionPage | - | `GET /api/hotels/:hotelId/rooms/search` |
| 옵션·요금 | `/reservation/options` | ReservationOptionsPage | 🔒 (예약 버튼) | `GET .../rooms/:roomId`, `GET .../availability`, `POST /api/bookings` |
| 예약 완료 | `/reservation/complete/:reservationId` | ReservationCompletePage | 🔒 | `GET /api/bookings/me/:id`, `GET /api/bookings/:id/facilities`, 결제 모달(`POST /api/bookings/:id/payment-attempts` → `.../confirm`) |
| 회원 정보 | `/mypage` | MyPage | 🔒 | `GET·PUT /api/users/me` |
| 비밀번호 변경 | `/mypage/password` | ChangePasswordPage | 🔒 | `PATCH /api/auth/password` |
| 회원 탈퇴 | `/mypage/withdraw` | WithdrawPage | 🔒 | `DELETE /api/users/me` |
| 예약 내역 | `/mypage/reservations` | ReservationHistoryPage | 🔒 | `GET /api/bookings/me?page=&size=` |
| 예약 상세 | `/mypage/reservations/:reservationId` | ReservationDetailPage | 🔒 | `GET /api/bookings/me/:id`, `PUT /api/bookings/:id`(취소), 결제 모달(`POST /api/bookings/:id/payment-attempts` → `.../confirm`) |
| 결제 내역 | `/mypage/payments` | PaymentsPage | 🔒 | `GET /api/payments/me?page=&size=` |
| 결제 대기 | `/mypage/payments/pending` | PaymentsPendingPage | 🔒 | `GET /api/bookings/me?status=PENDING_PAYMENT`, 결제 모달(`POST /api/bookings/:id/payment-attempts` → `.../confirm`) |
| 결제 상세 | `/mypage/payments/:paymentId` | PaymentDetailPage | 🔒 | `GET /api/payments/me/:id`, `GET /api/bookings/me/:id` |
| 로그인 | `/login` | LoginPage | - | `POST /api/auth/login` |
| 회원가입 | `/signup` | SignupPage | - | `POST /api/auth/register` |
| 결제 결과 | `/reservation/payment/success` | PaymentSuccessPage | 🔒 | 결제 승인·상태 조회 |
| 결제 실패·취소 | `/reservation/payment/fail` | PaymentFailPage | 🔒 | - |
| 카카오 콜백 | `/auth/kakao/callback` | KakaoCallbackPage | - | `POST /api/auth/social/kakao` |
| 카카오 회원가입 | `/auth/kakao/signup` | KakaoSignupPage | - | `POST /api/auth/social/signup` |
| 없는 주소 | `*` | NotFoundPage | - | - |
| 챗봇 (위젯) | 모든 고객 화면 | ChatWidget | 선택 | `POST /api/chat-bots/messages` |

### 관리자 (10개 라우트)

| 구분 | 경로 | 컴포넌트 | 호출 API |
|---|---|---|---|
| 관리자 로그인 | `/admin/login` | AdminLoginPage | `POST /api/auth/admin/login` |
| 대시보드 | `/admin` | AdminDashboardPage | `GET /api/hotels`, `GET /api/hotels/:id/rooms`, `GET /api/bookings/hotels/:id/stats` |
| 회원 목록 | `/admin/users` | AdminUsersPage | `GET /api/users` |
| 회원 상세 | `/admin/users/:userId` | AdminUserDetailPage | `GET /api/users/:userId` |
| 호텔 목록 | `/admin/hotels` | AdminHotelsPage | `GET /api/hotels` |
| 호텔 상세 | `/admin/hotels/:hotelId` | AdminHotelDetailPage | 호텔·객실·통계 조회, `POST /api/hotels/:id/rooms`(객실 등록) → 사진 있으면 `POST .../rooms/:roomId/images/upload-url` → 저장소 PUT → `PUT .../rooms/:roomId`(사진 붙이기) |
| 객실 상세 | `/admin/hotels/:hotelId/rooms/:roomId` | AdminRoomDetailPage | 객실·가용성 조회, `PUT`(수정, 새 사진은 업로드 URL → 저장소 PUT), `DELETE`(삭제), 호실 `GET/POST .../rooms/:roomId/units`·`PUT .../units/:id`·`PUT .../units/:id/status` |
| 호실 배정 | `/admin/room-assignments` | AdminRoomAssignmentsPage | `GET /api/hotels`, `GET /api/hotels/:id/rooms`, `GET /api/hotels/:id/unit-assignments`, `PUT /api/bookings/:id/room-unit` |
| 공지 관리 | `/admin/notices` | AdminNoticesPage | `GET·POST·PUT·DELETE /api/notices` |
| 예약 관리 | `/admin/reservations` | AdminReservationsPage | `GET /api/bookings`(전체), `POST /api/bookings/admin`(대리 예약), `POST /api/bookings/:id/admin-cancel`(직원 취소), `POST /api/bookings/:id/extensions`(투숙 연장), 회원·호텔·객실 조회 |

---

## 1. 회원가입 · 로그인

```
로그인 /login -> 이메일·비밀번호 입력 -> POST /api/auth/login -> 메인 /
회원가입 /signup -> 정보 입력 -> POST /api/auth/register -> (자동 로그인) 메인 /
앱 시작(새로고침) -> 로그인한 적 있으면 POST /api/auth/refresh (쿠키) -> 로그인 상태 복구
                 -> 로그인한 적 없으면 요청하지 않고 비로그인으로 진행 (#467)
로그아웃 (헤더) -> POST /api/auth/logout -> 메인 /
```
- **전제 조건:** 없음
- **토큰 관리:**
  - Access Token은 메모리에만 저장해요. 그래서 새로고침하면 사라져요.
  - Refresh Token은 httpOnly 쿠키에 있어요. 앱이 시작될 때 이 쿠키로 조용히 재발급받아 로그인 상태를 복구해요.
- **예외 흐름:**
  - 이메일·비밀번호가 틀리면 로그인 화면에 오류 메시지를 보여줘요.
  - 이미 가입된 이메일이면 회원가입 화면에 오류 메시지를 보여줘요.
  - 가입은 끝났는데 로그인 토큰만 못 받으면(`SIGNUP_COMPLETED_LOGIN_REQUIRED`) 로그인 화면으로 보내고 "가입이 완료됐어요. 로그인해 주세요."를 보여줘요. 가입 자체가 실패하면(`SIGNUP_FAILED`) 같은 이메일로 다시 가입할 수 있어요 (#223).
  - Refresh 쿠키가 없거나 만료됐으면 비로그인 상태로 계속 진행해요.
- 로그인하면 로그인 전에 보던 화면으로 돌아가요. 없으면 메인(`/`)으로 가요 (PR #89).

### 1-2. 카카오 로그인 (LDP-194 · LDP-195)

```
로그인·회원가입 화면 -> 카카오로 시작하기 -> GET /api/auth/social/kakao/authorize-url -> 카카오 로그인·동의
  -> /auth/kakao/callback -> POST /api/auth/social/kakao
     -> 이미 연결된 회원: 로그인 -> 보던 화면으로 복귀
     -> 처음 온 회원: /auth/kakao/signup -> 이름·전화번호 입력 -> POST /api/auth/social/signup -> 로그인
```
- **로그인 화면 거치기:** 카카오 주소에 `prompt=login`을 붙여요. 공용 PC에서 앞사람 카카오 로그인이 남아 있어도 그 계정으로 바로 들어가지 않게 하기 위해서예요.
- **비밀번호 변경:** 카카오 회원은 비밀번호가 없어서 마이페이지 메뉴를 숨기고, 주소로 직접 들어오면 안내를 보여줘요.
- **예외 흐름:**
  - 카카오에서 취소하거나 코드가 없으면 콜백 화면에 안내와 로그인 화면 링크를 보여줘요.
  - 실패 코드는 [API 명세 2.11](API-Specification)에 따라 로그인 화면에 안내해요.
  - 같은 이메일의 일반 회원은 자동으로 연결하지 않고 안내해요 (`SOCIAL_EMAIL_IN_USE`).
  - 가입은 끝났는데 토큰만 못 받으면 로그인 화면에서 카카오로 다시 로그인하라고 안내해요.

## 2. 호텔 둘러보기 (비회원)

```
메인 / -> 호텔 목록 /hotels -> 호텔 상세 /hotels/:hotelId
  -> 객실 소개 /stay (GET /api/hotels/:hotelId/rooms) -> 객실 상세 /rooms/:roomId (GET .../rooms/:roomId)
  -> 부대시설 /waters
```
- **전제 조건:** 없음 (로그인 불필요)
- **예외 흐름:**
  - 존재하지 않는 `hotelId`면 HotelLayout에서 처리해요.
  - 객실 API가 실패하면 화면에 오류 문구를 보여줘요.
- ✅ 호텔 목록·상세 정보는 API(`GET /api/hotels`)로 받아와요 (PR #105). 사진만 프론트 파일(`data/hotels.ts`)에 있어요.

## 3. 객실 검색 · 예약 생성

```
① 예약 조건 /reservation -> 호텔·체크인/아웃·객실별 인원 선택
② 객실 선택 /reservation/rooms -> GET /api/hotels/:hotelId/rooms/search?checkIn&checkOut&guests -> 객실 선택
③ 옵션·요금 /reservation/options -> GET .../rooms/:roomId, GET .../availability(날짜별 요금)
   -> 수영장·라운지 이용 인원 선택 -> 🔒 예약하기 -> POST /api/bookings
④ 예약 완료 /reservation/complete/:reservationId (예약 상태 PENDING_PAYMENT)
```
- **전제 조건:**
  - ①~③은 로그인 없이 볼 수 있어요.
  - ③에서 **예약하기** 버튼을 누를 때 로그인이 필요해요.
- **데이터 전달:**
  - 검색 조건은 URL 쿼리로 다음 화면에 넘겨요.
  - ④로 갈 때는 예약·호텔·객실 정보를 `navigate state`로 함께 넘겨요. 그래서 ④에서 다시 조회하지 않아도 돼요.
- **예외 흐름:**
  - 검색 조건 없이 ②나 ③에 직접 들어오면 ① `/reservation`으로 되돌려요.
  - 체크인/아웃 날짜를 고르지 않으면 다음 단계로 갈 수 없어요.
  - 예약 가능한 객실이 없거나 검색 API가 실패하면 ②에 안내나 오류 문구를 보여줘요.
  - 로그인하지 않은 상태로 예약하기를 누르면 로그인 화면으로 이동하고, 로그인하면 고르던 조건 그대로 돌아와요 (PR #89).
  - 예약 생성 API가 실패하면 서버 메시지를 그대로 보여줘요. 예: 그 사이에 재고가 없어진 경우
  - ④를 새로고침하면 `state`가 없으므로 `GET /api/bookings/me/:id`(예약 단건, #512)로 다시 조회해요.

## 4. 결제 (현재: 모의 결제)

> 2차 기록이에요. 3차에서는 [4-2](#4-2-결제-3차-목표-토스--결제-분리) 흐름으로 바뀌었어요.

```
예약 완료 ④ 또는 예약 상세 -> 결제하기 -> 결제 모달(결제수단 선택) -> POST /api/payments
  -> 결제 완료 모달 -> 결제 내역 /mypage/payments (예약 상태 RESERVED)
```
- **전제 조건:** 🔒 로그인 필요, 예약 상태가 `PENDING_PAYMENT`
- **예외 흐름:**
  - 결제수단을 고르지 않으면 "결제수단을 선택해주세요." 메시지를 보여줘요.
  - 결제 API가 실패하면 모달 안에 오류 메시지를 보여주고, 다시 시도할 수 있어요.
  - 모달을 닫거나 Esc를 누르면 결제가 취소되고 예약은 `PENDING_PAYMENT`로 남아요. [5. 결제 대기](#5-결제-대기-예약-다시-결제)에서 다시 결제할 수 있어요.
- ⚠️ 결제 응답이 오면 화면은 바로 `RESERVED`로 바꿔요. 실제 예약 상태 변경은 서버에서 동기로 처리돼요.

### 4-2. 결제 (3차 목표: 토스 + 결제 분리)

「백엔드 메인 - 결제 분리 흐름」 기준이에요. 사용자 화면에서 달라지는 점만 정리했어요.

> ✅ **구현됨** — 결제 준비·결과 화면(#82, PR #86), 토스 결제위젯(#232, PR #240), 결제 마감 표시(LDP-92 #226). 화면 상세는 [UI Screens P-01](UI-Screens#p-01-결제-모달--p-02-결제-결과--p-03-결제-실패취소)
>
> 실제 흐름: 결제하기 → `POST /api/bookings/:id/payment-attempts`(결제 준비) → TOSS면 결제위젯(결제 수단·약관) → 토스 결제창 → `/reservation/payment/success` 에서 `.../payment-attempts/confirm`(승인) → 결과 / MOCK이면 위젯 없이 바로 승인

```
결제하기 -> (booking) 결제 시도 생성: 주문번호·금액 -> 토스 결제위젯(사용자 인증)
  -> 토스 성공 URL로 복귀(paymentKey·orderId·amount) -> 승인 요청 -> 화면에 "결제 완료"(동기 응답)
  -> 예약 확정 RESERVED는 SQS 이벤트로 보통 1초 안에 반영
```
- **새로 필요한 화면 처리:**
  - 토스 **성공/실패 리다이렉트 URL** 화면이 필요해요. 쿼리로 `paymentKey`, `orderId`, `amount`를 받아요.
  - 결제는 완료됐지만 예약이 아직 `PENDING_PAYMENT`인 **"확정 처리 중"** 상태를 보여줘야 해요. 이벤트가 반영될 때까지의 짧은 구간이에요.
  - 결제 대기 화면에 **만료 시각**(`payment_due_at`, 예약 후 30분)을 보여줘야 해요.
  - 예약 상태 `PAYMENT_FAILED`, `EXPIRED`의 표시 문구가 필요해요.
- **예외 흐름:**
  - 카드 거절이면 예약은 그대로 두고 30분 안에 다시 결제할 수 있어요.
  - 금액 위변조나 시도 횟수 초과면 `PAYMENT_FAILED`가 되고 재고가 반환돼요.
  - 승인 응답이 타임아웃되면 결과를 모르는 상태예요. "처리 중"으로 보여주고, 서버가 토스 조회로 결과를 확정해요.
  - 30분 동안 결제가 없으면 `EXPIRED`가 되고 재고가 반환돼요.
  - (현재) 결제 마감은 서버가 정해요(LDP-92): 당일 체크인은 30분, 내일 이후 체크인은 전날 자정, 직원이 만든 예약은 만든 날 밤 자정. 화면은 "N월 N일 자정(밤 12시)까지 (N시간 남음)"으로 보여줘요.
  - (현재) 이전 결제를 서버가 확인 중이면(409 `PAYMENT_CONFIRMING`) 결제 버튼을 막고 "결제 승인을 확인하고 있습니다"를 보여줘요.

## 5. 결제 대기 예약 다시 결제

```
마이페이지 사이드바 "결제대기"(개수 뱃지) -> 결제 대기 /mypage/payments/pending
  -> GET /api/bookings/me?status=PENDING_PAYMENT -> 결제하기 -> 결제 모달 -> 목록에서 제거 -> 결제 완료 모달
```
- **전제 조건:** 🔒 로그인 필요
- **예외 흐름:**
  - 결제 대기 예약이 없으면 "결제 대기 중인 예약이 없습니다."를 보여줘요.
  - 조회에 실패하면 "일시적으로 … 잠시 후 다시 시도해주세요."를 보여줘요.

## 6. 내 예약 확인 · 취소

```
예약 내역 /mypage/reservations (GET /api/bookings/me?page=) -> 예약 상세 /mypage/reservations/:id (GET /api/bookings/me/:id)
  -> [PENDING_PAYMENT] 결제하기 / 예약 취소
  -> [RESERVED] 예약 취소 -> 확인 모달 -> PUT /api/bookings/:id -> CANCELLED
```
- **전제 조건:** 🔒 로그인 필요, 본인 예약만 볼 수 있어요. 다른 사람의 예약 시설 내역을 조회하면 403이에요.
- **취소 가능 상태:** `PENDING_PAYMENT`, `RESERVED`만 취소 버튼이 보여요.
- **예외 흐름:**
  - 취소 API가 실패하면 모달에 오류 메시지를 보여줘요.
  - `CANCELLED`, `COMPLETED` 예약은 버튼 없이 조회만 할 수 있어요.
- ⚠️ 3차: 취소하면 예약은 바로 `CANCELLED`가 되고, 환불은 결제 쪽에서 진행돼요. 환불 결과는 SQS로 돌아와요. "환불 진행 중"과 "환불 완료" 표시가 필요해요.

## 7. 결제 내역

```
결제 내역 /mypage/payments (GET /api/payments/me) -> 결제 상세 /mypage/payments/:paymentId
  -> 연결된 예약 상세 /mypage/reservations/:reservationId
  -> (토스 결제) 영수증 보기 -> 토스 영수증 페이지 새 창 (receiptUrl)
```
- **전제 조건:** 🔒 로그인 필요
- **예외 흐름:** 조회에 실패하면 오류 문구를 보여줘요.
- 간편결제(토스페이 등)는 승인번호가 없어서 결제 상세에 승인번호 줄을 보여주지 않아요. MOCK 결제는 영수증 주소가 없어 `영수증 보기` 버튼이 없어요 (#255).

## 8. 회원 정보 · 비밀번호 · 탈퇴

```
회원 정보 /mypage -> GET /api/users/me -> 수정 -> PUT /api/users/me
비밀번호 변경 /mypage/password -> PATCH /api/auth/password -> 로그아웃 -> /login ("새 비밀번호로 다시 로그인")
회원 탈퇴 /mypage/withdraw -> DELETE /api/users/me -> /login ("탈퇴가 완료되었습니다")
```
- **전제 조건:** 🔒 로그인 필요
- **예외 흐름:**
  - 비밀번호 변경이 실패하면(예: 현재 비밀번호 불일치) 서버 메시지를 보여줘요.
  - 탈퇴하면 회원 정보는 `deleted_user`로 옮겨지고, 자격증명은 삭제돼요.
  - 이용 예정 예약(결제 대기·예약 확정)이 있으면 탈퇴할 수 없어요(`HAS_UPCOMING_RESERVATIONS`, `내 예약 보기` 링크). 예약 확인이 안 되면(`BOOKING_SERVICE_UNAVAILABLE`) 탈퇴를 멈추고 계정은 그대로예요.
  - 탈퇴가 중간에 멈추면(`WITHDRAW_INCOMPLETE`) 로그인 상태를 유지하고 `탈퇴 다시 시도` 버튼으로 남은 단계부터 마무리해요 (#223).

## 9. 챗봇

```
모든 고객 화면 우측 위젯 -> 질문 입력 -> POST /api/chat-bots/messages -> 응답 표시
```
- **전제 조건:**
  - 로그인은 선택이에요. 로그인 상태면 토큰을 함께 보내서 대화가 사용자 세션에 이어져요(DynamoDB).
  - 비로그인 상태로도 질문할 수 있어요.
- **제한:** IP당 분당 10회 (`@Throttle`), 🆕 메시지 최대 500자 (LDP-212). 400자부터 남은 글자 수를 보여주고, 500자에 닿으면 안내해요. 대화 기록 조회 `GET /api/chat-bots/messages`는 로그인이 필요해요.
- **예외 흐름:**
  - 요청 제한(429)에 걸리면 "잠시 후 다시" 안내를 보여줘요.
  - 그 밖의 오류는 오류 메시지로 응답해요.
- ⚠️ 3차 장애 시나리오: AI 서비스가 내려갔을 때 위젯이 어떻게 보일지 정해야 해요.

## 10. 관리자

```
/admin 접근 -> AdminGuard: 관리자 토큰 없음 -> POST /api/auth/admin/refresh 시도 -> 실패 시 /admin/login
관리자 로그인 /admin/login -> POST /api/auth/admin/login -> 원래 가려던 화면(from) 또는 대시보드 /admin
대시보드 -> 회원 목록 /admin/users -> 회원 상세 /admin/users/:userId
        -> 호텔 목록 /admin/hotels -> 호텔 상세(통계·객실 목록, 객실 등록) -> 객실 상세(가용성 조회, 수정, 삭제, 호실 추가·수정·점검)
        -> 호실 배정 /admin/room-assignments -> 지점·기간 선택 -> 호실×날짜 표 -> 미배정 예약 선택 -> 비어 있는 호실 골라 배정 (변경·해제)
        -> 예약 관리 /admin/reservations -> 예약 목록(지점·상태·검색)
             -> 대리 예약 만들기: 회원·지점·객실 종류·날짜·인원 -> POST /api/bookings/admin -> 손님 앱 결제 대기에 나타남
             -> 취소: 사유 입력 -> POST /api/bookings/:id/admin-cancel -> 결제됐으면 전액 환불, 연결된 연장도 함께 취소
             -> 연장(예약 확정만): 새 체크아웃·같은 호실 유지 -> POST /api/bookings/:id/extensions -> 손님이 결제해야 확정

객실 사진 올리기 (LDP-88): 사진 선택(미리보기) -> 저장 -> 업로드 URL 발급 -> 브라우저가 저장소(MinIO·S3)에 직접 PUT -> 객실 수정 images[{objectKey}]
```
- **전제 조건:** 🛡️ 관리자 계정. 고객 토큰과는 별도의 토큰 저장소(`adminAuth`)를 써요.
- **예외 흐름:**
  - 관리자 API가 401을 받으면 한 번만 재발급을 시도해요. 그래도 실패하면 로그인 화면으로 보내요.
  - 객실을 삭제하면 사진(저장소 파일 포함)과 날짜별 재고도 함께 삭제돼요.
  - 사진은 JPG·PNG·WEBP, 장당 5MB까지예요. 새 객실은 먼저 등록한 뒤 사진을 올리고, 사진만 실패하면 "객실은 등록됐지만 사진을 올리지 못했습니다" 안내가 나와요.
  - 예약은 자동으로 호실에 배정되지 않아요. 직원이 호실 배정 화면에서 같은 객실 종류의 비어 있는 호실에 배정해요. 배정된 예약이 있는 호실은 점검 처리할 수 없어요(먼저 다른 호실로 옮기기).
  - 직원이 만든 예약(대리 예약·연장)의 결제 마감은 만든 날 밤 자정이에요. 손님 예약 상세에는 "호텔 직원이 대신 예약했어요", "예약 #N의 투숙 연장", "호텔에서 취소: 사유"로 보여요 (#224).
- 관리자 로그인도 고객 로그인처럼 **원래 가려던 화면으로 돌아가요.**
- 🆕 **지점·직급별 범위 (LDP-176·178·184):**

| 직급 | 지점 | 메뉴 |
|---|---|---|
| 본사 관리자 (`SUPER`) | 전 지점 | 전체 |
| 지점 관리자 (`MANAGER`) | 자기 지점 고정 | 유저 관리 제외 |
| 직원 (`STAFF`) | 자기 지점 고정 | 대시보드 · 예약 관리 · 호실 배정 |

  메뉴에 없는 주소나 다른 지점 주소로 직접 들어오면 403 안내 카드를 보여줘요. 실제 차단은 서버가 해요.
- 🆕 **지점별 공지 (LDP-188):** 본사는 대상(전체 또는 지점)을 골라 작성해요. 지점 관리자는 자기 지점으로 고정되고, 본사 공지는 읽기만 해요.
- **객실 사진 seed (#246, PR #250):** `db-seed`가 객실 종류마다 사진 2장(`backend/scripts/seed-images/`)을 저장소에 올리고 `room_images`에 연결해요. 이미 사진이 있는 객실은 건너뛰고, `S3_BUCKET`이 없으면 사진 seed를 하지 않아요.

---

## 공통 예외 처리

| 상황 | 처리 | 위치 |
|---|---|---|
| **401** 인증 만료 | Refresh Token으로 재발급 후 같은 요청을 한 번 다시 보냄 → 그래도 401이면 `/login`(관리자는 `/admin/login`)으로 이동. 고객 API는 `authorizedFetch`가 자동 처리해서 15분이 지나도 화면이 튕기지 않아요 (#253, PR #254). 동시에 여러 요청이 401이면 재발급은 한 번만 해요 | `gateway.ts` `authorizedFetch`, `adminApi.ts` |
| **429** 요청 제한 | 실패로 보여주지 않고 자동 재시도 (누적 대기 시간 한도까지) | `gateway.ts` `fetchWithRateLimitRetry` |
| 5xx · 네트워크 오류 | 화면별 오류 문구 ("일시적으로 … 잠시 후 다시 시도해주세요") | 각 페이지 |
| 403 | 본인 데이터가 아닐 때 (예: 다른 사람의 예약 시설 내역) | booking API |
| 🆕 403 관리자 | 직급·지점 범위 밖 (`ADMIN_ROLE_FORBIDDEN` · `ADMIN_HOTEL_FORBIDDEN`) → 코드별 안내 | 관리자 화면 |
| 🆕 없는 주소 | 404 카드 + 호텔 둘러보기 · 홈으로 | `NotFoundPage` (PR #326) |
| 🆕 화면 오류 | 안내 화면으로 대체, 주소가 바뀌면 복구 | `ErrorBoundary` + `ErrorPage` (PR #326) |
| 잘못된 직접 접근 | 예약 단계 화면에 조건 없이 들어오면 `/reservation`으로 되돌림 | 예약 흐름 화면 |

⚠️ 401만 로그아웃으로 이어지고, 429와 5xx는 로그아웃시키지 않도록 구분되어 있어요(`ApiError.status`). 화면 렌더링 오류는 Error Boundary가 받아요 (PR #326).

## 성능 테스트 시나리오와의 연결

TECHNICAL MEETING(2026-10-08, #14)에서 정한 시나리오와 이 문서의 흐름을 연결했어요.

| 시나리오 | 비율 | 사용자 흐름 | API |
|---|---|---|---|
| A. 둘러보기 (비회원) | 60% | [2. 호텔 둘러보기](#2-호텔-둘러보기-비회원) | `GET /api/hotels` → `/:hotelId` → `/:hotelId/rooms` → `/rooms/:roomId/availability` |
| B. 검색 | 15% | [3. ②객실 선택](#3-객실-검색--예약-생성) | `GET /:hotelId/rooms/search` → 객실 상세 |
| C. 예약과 결제 | 10% | [1. 로그인](#1-회원가입--로그인) → [3](#3-객실-검색--예약-생성) → [4](#4-결제-현재-모의-결제) | 로그인 → 가용성 조회 → `POST /api/bookings` → `POST /api/bookings/:id/payment-attempts` → `.../confirm` (MOCK) |
| D. 내 예약 확인 | 10% | [6](#6-내-예약-확인--취소), [7](#7-결제-내역) | `GET /api/bookings/me` → `GET /api/payments/me` (#512 이후 첫 페이지 20건 · 단건 조회) |
| E. 챗봇 | 5% | [9. 챗봇](#9-챗봇) | `POST /api/chat-bots/messages` → `GET /api/chat-bots/messages` |

**실제 화면과 다른 점**
- **시나리오 A:** 호텔 목록·상세가 API 조회로 바뀌어(PR #105) 실제 화면도 `GET /api/hotels`를 호출해요.
- **시나리오 E:** 챗봇은 **부하 테스트에서 뺐어요** ([성능 테스트](성능-테스트) v1.1).
- 실제 측정(1~4차)은 흐름 A 65% · B 15% · C 10% · D 10%로 돌렸어요 ([성능 테스트](성능-테스트)).

**요청 제한 (api-gateway, 현재 코드 기준 — 2차에서 이전)**

| 대상 | 제한 | 위치 |
|---|---|---|
| 모든 API (기본값) | IP당 60초에 100회 | `api-gateway.module.ts` `ThrottlerModule` |
| 챗봇 메시지 전송 `POST /api/chat-bots/messages` | IP당 60초에 10회 | `chat-bot.controller.ts` `@Throttle` |
| 토큰 재발급 `POST /api/auth/refresh`, `/admin/refresh` | IP당 10초에 20회 | `auth.controller.ts` `@Throttle` |

- 부하 테스트를 한 대의 PC(같은 IP)에서 돌리면 이 제한 때문에 **대부분 429가 날 수 있어요.** 그래서 기본 한도를 환경변수 `THROTTLE_LIMIT`으로 바꿀 수 있게 했고, 부하 테스트 날에만 테스트 브랜치에서 30000으로 올려요 ([성능 테스트](성능-테스트) 선행 조건).
- 프론트는 429를 자동으로 재시도하지만, k6 같은 도구는 그대로 실패로 기록해요.
- ✅ api-gateway는 프록시 신뢰 설정(`trust proxy`, `trust-proxy.ts`)으로 `X-Forwarded-For`에서 실제 사용자 IP를 꺼내 횟수를 세요. ALB의 IP로 세지 않아요.
- 요청 수는 Valkey에 모아 세므로 api-gateway Pod가 여러 개여도 한도는 그대로예요.

## 3차 개선 포인트

| # | 내용 | 관련 흐름 |
|---|---|---|
| 1 | ✅ 호텔 목록·상세 하드코딩(`data/hotels.ts`)을 API 조회로 전환 (PR #105) | 2, 성능 A |
| 2 | ✅ 토스 결제위젯, 성공/실패 URL, "확정 처리 중"·결제 마감 표시 (PR #86, #240) | 4-2, 5 |
| 3 | ✅ 취소 후 "환불 진행 중 / 완료" 표시 (PR #280, #294, #302) | 6 |
| 4 | ✅ 로그인 후 원래 화면으로 복귀, 예약하기에서 비로그인이면 로그인 화면으로 이동 (PR #89) | 1, 3 |
| 5 | ✅ Error Boundary와 공통 오류 화면 (PR #326). Backend·AI 서비스 장애 때 화면 점검은 FE6에서 진행 | 공통, 9 |
| 6 | ✅ 공지 화면 구현 (PR #298), 지점별 공지 (PR #386) | 화면 지도 |
| 7 | 이용·환불 규정 하드코딩을 데이터로 관리할지 검토 (2차 설계의 `policies`) | 2 |

## 확인 필요 (팀 결정)

정해지면 이 문서에 반영합니다. 3차 Frontend 수정은 진행하면서 새 Issue로 처리합니다.

| # | 정할 내용 | 누구와 | 바뀌는 곳 |
|---|---|---|---|
| 1 | ✅ 성능 테스트의 요청 제한 → `THROTTLE_LIMIT` 환경변수, 테스트 브랜치에서만 30000 + WAF rate limit 예외(#471) | 성능 테스트 담당(#19) · Backend | [성능 테스트와의 연결](#성능-테스트-시나리오와의-연결) |
| 2 | ✅ ALB 뒤에서 실제 사용자 IP로 계산 → `trust proxy` 적용(`trust-proxy.ts`) | Backend · Cloud | 요청 제한 표 |
| 3 | ✅ 시나리오 A는 프론트를 API 호출로 바꿔 해결(PR #105), E(챗봇)는 부하 테스트에서 제외 | 성능 테스트 담당 | 성능 테스트 연결 표 |
| 4 | ✅ 3차 저장소로 이전 완료 (#34, 2026-10-12) | 팀 전체 | 문서 기준 갱신 (#59) |
| 5 | ✅ 결제 작업 M2 진행, 토스 **결제위젯(주문서형)** 확정 (2026-10-13). 상세 API는 Wiki API 명세 기준 | Backend | [4-2](#4-2-결제-3차-목표-토스--결제-분리) |
| 6 | ✅ 공지사항 구현 (PR #298). 규정 화면은 보류 | 팀 전체 | 화면 지도, 개선 포인트 6·7 |
