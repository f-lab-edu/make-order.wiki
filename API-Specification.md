## Member
### 회원 가입
- `POST /members`

### 로그인
- `POST /members/login`

### 로그아웃
- `POST /members/logout`

## Category
### 카테고리 목록 조회
- `GET /categories`

### 카테고리 조회
- `GET /categories/{categoryId}`
- 하위 카테고리가 있으면 하위 카테고리도 조회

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

## Order
### 주문
- `POST /orders`
- 상품 구입