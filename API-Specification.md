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
- `GET /products`
- 카테고리가 붙은 경우
  - `GET /products?category={categoryId}`
  - 카테고리에 해당하는 상품을 조회한다.

### 상품 목록 검색
- `GET /products/search?keyword={keyword}`
- 검색 조건 query-string
  - `keyword` : 상품명
  - `free_delivery` : 배송료 무료 'Y', 유료 'N'

### 상품 상세정보 조회
- `GET /product/{productId}`
- 조회 시 상품 조회수도 증가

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