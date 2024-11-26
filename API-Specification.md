## Member
### 회원 가입
- `POST /members`
- REQUEST
```json
{
    "email": "abc1234@hanmail.net",
    "password": "ghdrlfehd1!2@",
    "name": "홍길동",
    "phone":"010-1234-3333"
}
```
- RESPONSE
```json
{
    "message": "Success",
    "statusCode": 200
}
```

### 로그인
- `POST /members/login`
- REQUEST
```json
{
    "email": "abc1234@hanmail.net",
    "password": "ghdrlfehd1!2@"
}
```
- RESPONSE
```json
{
    "message": "Success",
    "statusCode": 200,
    "data": {
        "accessToken": "eyJ0eXAiOiJKOiJIUzI1NiJ9.eyJJZGVudGlmaWVyIjoNzMyNjE5NTQxfQ.WYi5VMNE2RzhgDjFAZpBCXXl7QRnRBST",
        "memberInfo": {
            "email": "abc1234@hanmail.net",
            "name": "홍길동",
            "phone": "010-1234-3333"
        }
    }
}
```

### 로그아웃
- `POST /members/logout`

## Product
### 상품 목록
- `GET /products?category={categoryId}&keyword={keyword}&freeDelivery={freeDelivery}&size={size}&page={page}`
- 검색 조건 및 페이징 정보는 query-string으로 받는다.
  - `category` : 카테고리 ID
  - `keyword` : 상품명
  - `freeDelivery` : 배송료 무료 'Y', 유료 'N'
  - `size` : 페이지 사이즈
  - `page` : 페이지 번호 (0부터 시작)
- REQUEST URL 예시
  - `/api/products?category=2&keyword=기모&freeDelivery=Y&size=4&page=0`
- RESPONSE
```json
{
    "message": "Success",
    "statusCode": 200,
    "data": {
        "products": [
            {
                "productId": 46,
                "categoryName": "남성의류",
                "name": "(본격한파준비)따뜻한 겨울점퍼/기모아이템 한정수량 최대특가 UPTO 77%",
                "price": 16320,
                "isFreeDelivery": true,
                "deliveryFee": 0,
                "score": 4.30,
                "viewCnt": 635,
                "regDt": "2024-11-26T05:25:06"
            },
            {
                "productId": 47,
                "categoryName": "유아동의류",
                "name": "18+10% 폴로클럽 주니어 겨울 기모 신상 단독특가 SALE 조거팬츠/맨투맨/반집업/방한내의",
                "price": 27900,
                "isFreeDelivery": true,
                "deliveryFee": 0,
                "score": 4.44,
                "viewCnt": 23,
                "regDt": "2024-11-26T05:25:06"
            },
            {
                "productId": 48,
                "categoryName": "유아동의류",
                "name": "기모 뽀송 레깅스 남아 쫄바지 아동복 유아복 5~15호 여아 주니어 17호 19호",
                "price": 9900,
                "isFreeDelivery": false,
                "deliveryFee": 2500,
                "score": 4.00,
                "viewCnt": 200,
                "regDt": "2024-11-26T05:25:06"
            },
            {
                "productId": 50,
                "categoryName": "유아동의류",
                "name": "18+10% 키스포 주니어 기모 데일리룩 조거팬츠 트레이닝팬츠 맨투맨 후드티셔츠",
                "price": 12900,
                "isFreeDelivery": true,
                "deliveryFee": 0,
                "score": 5.00,
                "viewCnt": 101,
                "regDt": "2024-11-26T05:25:06"
            }
        ],
        "totalPageSize": 3,
        "pageSize": 4,
        "pageNumber": 0,
        "totalCount": 12
    }
}
```

### 상품 등록
- `POST /products`
- 관리자만 등록 가능

### 상품 수정
- `PUT /products`
- 관리자만 수정 가능

## Order
### 주문
- `POST /orders`
- 상품 구입
- REQUEST
```json
{
    "memberId": "abc1234@hanmail.net",
    "rcpntName": "홍길동",
    "rcpntAddress": "부산시 동래구 사직동",
    "rcpntPhone": "010-1234-4444",
    "comments": "부재시 경비실에 맡겨주세요.",
    "orderProducts": [
        {
            "productId": 45,
            "quantity": 33
        },
        {
            "productId": 63,
            "quantity": 3
        }
    ]
}
```
- RESPONSE
```json
{
    "message": "Success",
    "statusCode": 200,
    "data": {
        "orderId": 1,
        "paymentPrice": 474660
    }
}
```
### 결제
- `POST /orders/payments`
- 결제 완료 시
- REQUEST
  - `methodCd` (C00 : 신용카드, P00 : 카카오페이, P01 : 네이버페이, P02 : 페이코)
```json
{
    "orderId": 1,
    "methodCd": "P01",
    "paymentPrice": 474660
}
```
- RESPONSE
```json
{
    "message": "Success",
    "statusCode": 200
}
```
## Category
### 카테고리 목록 조회
- `GET /categories`

### 카테고리 조회
- `GET /categories/{categoryId}`
- 하위 카테고리가 있으면 하위 카테고리도 조회

## Review
### 리뷰 등록
- `POST /reviews`

### 리뷰 목록 조회
- `GET /reviews?productId={productId}`
  - 해당 상품의 리뷰 목록 조회
- `GET /reviews`
  - 회원이 작성한 리뷰 목록 조회

### 리뷰 조회
- `GET /reviews/{reviewId}`
- 특정 리뷰 상세 조회