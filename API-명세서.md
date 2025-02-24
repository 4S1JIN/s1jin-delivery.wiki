### 인증
| 기능 | Method | URL |
|------|------|------|
| 회원가입 | POST | /api/sign-up |
| 회원 추가 | POST | /api/admin/sign-up |
| 로그인 | POST | /api/sing-in |
| 토큰 재발급 | POST | /api/sign-refresh |

### 유저
| 기능 | Method | URL |
|------|------|------|
| 유저 마이페이지 조회 | GET | /api/members/me |
| 유저 마이페이지 수정 | PUT | /api/memebers/me |
| 유저 리뷰내역 | GET | /api/members/me/reviews |
| 유저 주소목록 조회 | GET | /api/memebers/address |
| 유저 주소목록 추가 | POST | /api/members/address |
| 유저 주소목록 수정 | PUT | /api/members/address/{address_id} |
| 유저 주소목록 삭제 | DELETE | /api/members/me|
| 회원 탈퇴 | DELETE | /api/members/me |

### 주문
| 기능 | Method | URL |
|------|------|------|
| 비대면 주문 요청 | POST | /api/customer/orders|
| 요청 주문 수락(Owner 권한) | POST | /api/owner/orders/{orderId}|
| 대면 주문 | POST | /api/owner/orders|
| 주문 생성(Manager 권한) | POST | /api/manager/orders|
| 주문 취소 | POST | /api/orders/{order_id}/cancel|
| 주문 상세 조회 | GET | /api/orders/{order_id}|
| 회원 주문 내역 조회 | GET | /api/orders|
| 가게 주문 내역 검색(Owener 권한) | GET | /api/owner/orders|
| 조건 주문 내역 검색(Manager 권한) | GET | /api/manager/orders|
| 주문 삭제(Manager 권한)| DELETE | /api/manager/{order_id}|

### 가게
| 기능 | Method | URL |
|------|------|------|
| 가게 목록 조회 | GET | /api/shops|
| 가게 상세 조회 | GET | /api/shops/{shop_id}|
| 가게 등록 | POST | /api/shops|
| 가게 수정 | PUT | /api/shops/{shop_id}|
| 가게 삭제 | DELETE | /api/shops/{shop_id}|
| 가게 검색 | GET | /api/shops/search?keyword|

### 메뉴
| 기능 | Method | URL |
|------|------|------|
| 메뉴 목록 조회 | GET | /api/menus?shopId={shop_id}|
| 메뉴 상세 조회 | GET | /api/menus/{menu_id}|
| 메뉴 등록 | POST | /api/menus|
| 메뉴 수정 | PUT | /api/menus/{menu_id}|
| 메뉴 삭제 | DELETE | /api/menus/{menu_id}|
| 메뉴 검색 | GET | /api/menus/{menu_id}/search?keyword|

### 결제
| 기능 | Method | URL |
|------|------|------|
| 고객 결제 내역 조회 | GET | /api/customer/payments |
| 고객 결제 상세 조회| GET | /api/customer/payments/{payment_id} |
| 고객 결제 요청 | POST | /api/customer/payments |
| 고객 결제 취소 | PUT | /api/customer/payments/{payment_id} |
| 주인 결제 내역 조회 | GET | /api/owner/payments/shops{shop_id} |
| 주인 결제 상세 조회| GET | /api/owner/payments/{payment_id} |
| 주인 결제 취소 | PUT | /api/owner/payments/{payment_id} |
| 관리자 결제 내역 조회 | GET | /api/admin/payment |
| 관리자 결제 내역 검색 | GET | /api/admin/payment/search |
| 관리자 결제 상세 조회| GET | /api/admin/payments/{payment_id} |
| 관리자 결제 삭제 | DELETE | /api/admin/payments/{payment_id} |


### 리뷰
| 기능 | Method | URL |
|------|------|------|
| 리뷰 등록 | POST | /api/orders/{order_id}/reviews |
| 특정 리뷰 조회 | GET | /api/orders/{order_id}/reviews/{review_id} |
| 리뷰 수정 | PUT | /api/orders/{order_id}/reviews/{review_id} |
| 리뷰 삭제 | DELETE | /api/orders/{order_id}/reviews/{review_id} |
| 특정 가게 리뷰 목록 조회 | GET | /api/shops/{shop_id}/reviews |

### 관리자
| 기능 | Method | URL |
|------|------|------|
| 유저 목록 조회 | GET | /api/admin/members |
| 관리자 유저 권한 변경 | PUT | /api/admin/members/{member_id} |


