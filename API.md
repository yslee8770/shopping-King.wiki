# 쇼핑몰 API 명세서

## 1. 장바구니 API

| API 이름             | URL                          | Method | 요청 파라미터                  | 응답 상태 코드 | 응답 예시                      |
|---------------------|------------------------------|--------|-------------------------------|----------------|-------------------------------|
| 장바구니 목록 조회    | `/cart/list/{memberId}`      | GET    | `memberId`: 조회할 회원 ID     | 200 OK         | `List<CartResponseDto>`        |
| 장바구니에 상품 추가  | `/cart/add/{memberId}/{productId}` | POST | `memberId`: 회원 ID, `productId`: 상품 ID | 200 OK | `List<CartResponseDto>`        |
| 장바구니에서 상품 삭제| `/cart/delete`               | DELETE | `productsIds`: 상품 ID 리스트 | 204 No Content | -                             |

## 2. 카테고리 API

| API 이름             | URL                          | Method | 요청 파라미터                  | 응답 상태 코드 | 응답 예시                      |
|---------------------|------------------------------|--------|-------------------------------|----------------|-------------------------------|
| 카테고리 전체 조회    | `/category/list`             | GET    | -                             | 200 OK         | `List<CategoryDto>`            |
| 카테고리 상세 조회   | `/category/detail/{categoryId}` | GET | `categoryId`: 카테고리 ID    | 200 OK         | `CategoryDto`                  |
| 카테고리 변경        | `/category/change`           | PUT    | `CategoryDto`: 카테고리 정보  | 200 OK         | `CategoryDto`                  |
| 카테고리 삭제        | `/category/delete/{categoryId}` | DELETE | `categoryId`: 카테고리 ID   | 204 No Content | -                             |

## 3. 주문 API

| API 이름             | URL                          | Method | 요청 파라미터                  | 응답 상태 코드 | 응답 예시                      |
|---------------------|------------------------------|--------|-------------------------------|----------------|-------------------------------|
| 주문 생성            | `/order/add`                 | POST   | `List<OrderDto>`: 주문 정보 리스트 | 200 OK    | `List<OrderDto>`               |
| 주문 목록 조회       | `/order/list/{memberId}`     | GET    | `memberId`: 회원 ID            | 200 OK         | `List<OrderDto>`               |
| 주문 상세 조회       | `/order/detail/{orderId}`    | GET    | `orderId`: 주문 ID             | 200 OK         | `OrderDto`                     |
| 주문 상태 변경       | `/order/changeOrderStatus/{orderId}/{orderStatus}` | PATCH | `orderId`: 주문 ID, `orderStatus`: 주문 상태 | 200 OK | `OrderDto`                     |
| 주문 수량 변경       | `/order/changeQuantity/{orderId}/{quantity}` | PATCH | `orderId`: 주문 ID, `quantity`: 변경할 수량 | 200 OK | `OrderDto`                     |
| 주문 취소            | `/order/cancel/{orderId}`    | DELETE | `orderId`: 주문 ID             | 204 No Content | -                             |

## 4. 상품 API

| API 이름             | URL                          | Method | 요청 파라미터                  | 응답 상태 코드 | 응답 예시                      |
|---------------------|------------------------------|--------|-------------------------------|----------------|-------------------------------|
| 상품 목록 조회       | `/product/list`              | GET    | `ProductRequestDto`: 상품 조회 조건 | 200 OK | `List<ProductDto>`             |
| 상품 상세 조회       | `/product/detail/{productId}`| GET    | `productId`: 상품 ID           | 200 OK         | `ProductDto`                   |
| 상품 등록            | `/product/add`               | POST   | `ProductDto`: 상품 정보        | 201 Created    | `ProductDto`                   |
| 상품 변경            | `/product/change`            | PUT    | `ProductDto`: 상품 정보        | 200 OK         | `ProductDto`                   |
| 상품 삭제            | `/product/delete/{productId}`| DELETE | `productId`: 상품 ID           | 204 No Content | -                             |
