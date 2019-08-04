# cafe24-shoppingmall 작업계획서 및 정리🚘
### 이슈
* Test 할때 기본 데이터 삽입과 데이터 확인하려면
   * @Rollback으로는 테스트를 돌리고 난뒤 자신이 테이블에 들어있는 데이터를 직접 확인이 불가능하다. test 리소스에 스키마와 data sql을
설정 해놓고 DBConfig에서 test실행 시 스키마와 데이터 생성 후 돌리도록 설정
   * `장점` 일관된 테스트 결과를 항상 확인할 수 있고 다른 테스트와 연관짓기가 쉬움
   * `단점` 매 테스트 시마다 스키마와 데이터를 생성하기때문에 테스트 속도가 아주조금 느리다.  
#  
* 초기 개발시 Vo에 필드값이 바뀔경우가 많은데 그럴때 마다 getter와 setter을 항상 바꾸고 수정해줘야 되고 getter/setter의 상투적인 코드가 코드의 가독성을 망친다 -> lombok 라이브러리로 해결
#  
* Controller에서 필요한 파라미터이상으로 받도록 설정되어있는 경우는 어떻게?  
ex) UserVo에서 아이디를 찾을때 email과 phone만 있으면 되는데 UserVo전체를 넘겨주기엔 별로  
ex) UserController에서 Create할때 userVo의 key값은 넘길 필요가없다  
   * Vo안에 static 내부 클래스를 POST,GET,PUT,DELETE별로 생성하여 필요한 필드만 만들어줌(참고사항)
#  
* 각 테이블들의 정보의 data를 삭제할땐 어떤방식으로?
   * 테이블 정보 delete는 update로 구성되어있으며 테이블에 status필드를 두어서 활성화/비활성화 식으로 바꾸었다.
     on cascade의 경우 참조되어있는 필드를 전부삭제하기때문에 나중에 데이터베이스가 복잡해질수록 위험도는 훨씬 상승한다.
     update해주는것으로 데이터의 무결성또한 지킬수 있었다.(Product)
#
* Mybatis의 SqlSession 접근
  * 여러 정보를 수정해야 하는 UPDATE나 INSERT의 경우 DAO에서 여러번 호출하는 방식보다 한번의 접근에 List를 넘겨주어
    session안에서 바로 처리할 수 있도록 성능향상을 기대해보았다.
#
### ✔[exerd 변화과정 보러가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/EXERD-%EB%B3%80%ED%99%94%EA%B3%BC%EC%A0%95)
#
## 작업계획서
### 관리자 카테고리(AdminCateogoryController) - `/api/admin/category/{url}`
```
GET /api/admin/category/list -- 카테고리 전체 리스트 불러오기
GET /api/admin/category/list/{groupNo} -- 카테고리 하위 리스트 불러오기
GET /api/admin/category/{name} -- 카테고리 이름 중복체크

POST /api/admin/category -- 카테고리 추가
DELETE /api/user/category -- 카테고리 삭제
```
|METHOD|API 목록|URL|예상일정|예상소요시간|개발일정|개발시간|작업결과서
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|GET|카테고리 리스트 불러오기|/list|07.18|30m|07.18|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-CATEGORY-.-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0-API)|
|||/list/{groupNo}||||||
|GET|카테고리 이름 중복체크|/{name}|07.18|30m|07.18|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-CATEGORY-.-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%9D%B4%EB%A6%84-%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC-API)|
|POST|카테고리 추가|X|07.19|30m|07.19|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-CATEGORY-.-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%B6%94%EA%B0%80-API)|
|DELETE|카테고리 삭제|X|07.19|30m|07.19|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-CATEGORY-.-%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%82%AD%EC%A0%9C-API)|

* 카테고리 리스트 불러오기 - 두개의 메서드에서 하나의 메서드로 병합하고 pathvariable 여부로 상위카테고리를 가져올지 하위를 가져올지
 url로 결정
* 카테고리 이름 중복체크 - PathVariable을 한글로 받을시에 charset - utf-8 인코딩 문제
* 카테고리 추가 - 최상위카테고리와 하위카테고리 추가를 하나의 메서드로 병합하고 vo의 depth로 mybatis에서 따로 쿼리를 날려줌

#
### 관리자 상품(AdminProductController) - `/api/admin/product/{url}`
```
POST /api/admin/product -- 관리자 상품 등록

GET /api/admin/product -- 관리자 상품 목록 조회
GET /api/admin/product/{no} --관리자 상품 상세 정보 보기

PUT /api/admin/product -- 관리자 상품 상세 정보 수정

DELETE /api/admin/product -- 관리자 상품 삭제(update)
```
|METHOD|API 목록|URL|예상일정|예상소요시간|개발일정|개발시간|작업결과서
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|POST|관리자 상품 등록|X|07.21|1H|07.21|1.5H|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-PRODUCT-.-%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%83%81%ED%92%88-%EB%93%B1%EB%A1%9D-API)|
|GET|관리자 상품 목록 조회|X|07.21|1H|07.21|1.5H|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-PRODUCT-.-%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%83%81%ED%92%88-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C-API)|
|GET|관리자 상품 상세 정보 보기|/{no}|07.22|1H|07.22|1.5H|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-PRODUCT-.-%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%83%81%ED%92%88-%EC%83%81%EC%84%B8%EC%A0%95%EB%B3%B4-%EB%B3%B4%EA%B8%B0-API)|
|PUT|관리자 상품 상세 정보 수정|X|07.22|1H|07.22|1.5H|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-PRODUCT-.-%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%83%81%ED%92%88-%EC%83%81%EC%84%B8%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95-API)|
|DELETE|관리자 상품 삭제(update)|X|07.23|1H|07.23|1.5H|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-PRODUCT-.-%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%83%81%ED%92%88-%EC%82%AD%EC%A0%9C-API)|

* 제일 고민이 됬던부분은 옵션쪽 부분이었다 동기방식과 비동기방식중 결정했던건 관리자가 상품등록을 할때 cafe24 관리자 모드와 비슷하게 옵션을 선택하면 프론트에서 옵션을 배합해주고 (이미지 또한) 리스트형식으로 만들어 ProductVo에 포함하여 같이 backend로 보내준다.

* 상품삭제의 경우 원래 table에서는 delete로 였지만 table에 status필드를 두어서 활성화/비활성화 식으로 바꾸었다.
    on cascade의 경우 참조되어있는 필드를 전부삭제하기때문에 나중에 데이터베이스가 복잡해질수록 위험도는 훨씬 상승한다.
    update해주는것으로 데이터의 무결성또한 지킬수 있었다.(Product)
#
### 관리자 유저(AdminProductController) - `/api/admin/user/{url}`
```
GET /api/admin/user -- 관리자 유저 리스트 불러오기

DELETE /api/admin/user/{no} -- 관리자 유저 삭제
```
|METHOD|API 목록|URL|예상일정|예상소요시간|개발일정|개발시간|작업결과서
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|GET|관리자 유저 리스트 불러오기|X|07.24|1H|07.24|1.5H|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-USER-.-%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%9C%A0%EC%A0%80-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)|
|DELETE|관리자 유저 삭제|/{no}|07.24|1H|07.24|1.5H|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-USER-.-%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%9C%A0%EC%A0%80-%EC%82%AD%EC%A0%9C%ED%95%98%EA%B8%B0)|

* User table의 경우에도 삭제에 대해서 delete 하는것이아니라 status필드를 두고 update로 활성화/비활성화 식으로 바꾸었다.

#
### 관리자 주문(AdminOrderController) - `/api/admin/order/{url}`
```
GET /api/admin/order -- 관리자 주문 내역 불러오기
GET /api/admin/order/{no} -- 관리자 주문 상세 내역 보기

PUT /api/admin/order -- 관리자 주문 수정하기
```
|METHOD|API 목록|URL|예상일정|예상소요시간|개발일정|개발시간|작업결과서
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|GET|관리자 상품 주문 내역 불러오기|X|07.24|1H|07.24|1.5H|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-ORDER-.-%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%83%81%ED%92%88-%EC%A3%BC%EB%AC%B8-%EB%82%B4%EC%97%AD-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0-API)|
|GET|관리자 주문 상세 내역 보기|/{no}|07.24|1H|07.24|1.5H|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-ORDER-.-%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%A3%BC%EB%AC%B8-%EC%83%81%EC%84%B8%EB%82%B4%EC%97%AD-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0-API)|
|PUT|관리자 주문 수정하기|X|07.25|1H|07.25|1.5H|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/ADMIN-ORDER-.-%EA%B4%80%EB%A6%AC%EC%9E%90-%EC%A3%BC%EB%AC%B8-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0-API)|

*

#

### 회원(UserController) - `/api/user/{url}`
```
GET /api/user/{id} -- 아이디 중복체크
GET /api/user/find/id -- 회원아이디찾기
GET /api/user/find/password -- 비밀번호찾기

POST /api/user -- 회원가입
POST /api/user/login -- 로그인

PUT /api/user -- 회원정보수정
```
|METHOD|API 목록|URL|예상일정|예상소요시간|개발일정|개발시간|작업결과서
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|GET|아이디 중복체크|/{id}|07.16|30m|07.16|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-.-%EC%95%84%EC%9D%B4%EB%94%94-%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC-API)| 
|GET|회원 아이디 찾기|/find/id|07.16|30m|07.16|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-.-%ED%9A%8C%EC%9B%90%EC%95%84%EC%9D%B4%EB%94%94%EC%B0%BE%EA%B8%B0-API)|
|GET|회원 비밀번호 찾기|/find/password|07.16|30m|07.16|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-.-%ED%9A%8C%EC%9B%90%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8%EC%B0%BE%EA%B8%B0-API)|
|POST|회원가입|X|07.17|30m|07.17|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-.-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85-API)|  
|POST|로그인|/login|07.17|30m|07.17|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-.-%EB%A1%9C%EA%B7%B8%EC%9D%B8-API)|
|PUT|회원정보수정|X|07.17|30m|07.17|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-.-%ED%9A%8C%EC%9B%90%EC%A0%95%EB%B3%B4%EC%88%98%EC%A0%95-API)|  
* 회원가입 - 400status 추가
* mybatis configuration - setting name="mapUnderscoreToCamelCase" value="true" 추가  
  ex) reg_date -> regDate로 자동변환

#

### 상품(ProductController) - `/api/product/{url}`
```
GET /api/product -- 유저 상품 리스트 불러오기 API
GET /api/product/{no} -- 유저 상품 상세 정보 조회 API
```
|METHOD|API 목록|URL|예상일정|예상소요시간|개발일정|개발시간|작업결과서
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|GET|유저 상품 리스트 불러오기|X|07.26|30m|07.26|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/PRODUCT-.-%EC%9C%A0%EC%A0%80-%EC%83%81%ED%92%88-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0-API)| 
|GET|유저 상품 상세 정보 조회|/{no}|07.26|30m|07.26|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/PRODUCT-.-%EC%9C%A0%EC%A0%80-%EC%83%81%ED%92%88-%EC%83%81%EC%84%B8-%EC%A0%95%EB%B3%B4-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0-API)| 

* 테이블을 수정하고 나서는 별다른 문제점이 없었다.
  리스트를 불러오는 메서드안에 `required=false`의 여러 파라미터를 기반으로 처음에는 모든 상품 리스트를 가져오고 그 뒤에 유저가 검색하거나 원하는 카테고리 등 다양한 옵션을 선택했을때 mybatis 안에서 동적 query로 다양한 조건에 맞는 list가 나오도록 설계해 보았다.
  category의 경우 상위카테고리를 선택했을땐 같은 groupNo이되 하위 카테고리(선택된 category보다 낮은 depth)를 다 가져오도록 해 놓았다.
#

### 장바구니(CartController) - `/api/cart/{url}`
```
GET /api/cart -- 장바구니에 상품추가 API
GET /api/cart/{no} -- 장바구니 리스트 불러오기 API

PUT /api/cart -- 장바구니 상품 수량 수정 API

DELETE /api/cart -- 장바구니 상품 삭제 API
```
|METHOD|API 목록|URL|예상일정|예상소요시간|개발일정|개발시간|작업결과서
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|GET|장바구니에 상품추가|X|07.27|30m|07.27|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-CART-.-%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EC%83%81%ED%92%88%EC%B6%94%EA%B0%80-API)|
|GET|장바구니 리스트 불러오기|X|07.27|30m|07.27|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-CART-.-%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0-API)|
|PUT|장바구니 상품 수량 수정|X|07.28|30m|07.28|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-CART-.-%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EC%83%81%ED%92%88-%EC%88%98%EB%9F%89-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0-API)|
|DELETE|장바구니 상품 삭제|X|07.28|30m|07.28|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-CART-.-%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88-%EC%83%81%ED%92%88-%EC%82%AD%EC%A0%9C%ED%95%98%EA%B8%B0-API)|

* 장바구니의 경우 참조를 하고있는 테이블이 없어 DELETE 시에 update로 status를 바꿔주지않고 바로 delete하는 방식으로 설계하였다.
#

### 주문(OrderController) - `/api/order/{url}`
```
POST /api/order -- 상품주문 API

GET /api/order -- 상품 주문 내역 API
GET /api/order/{no} -- 상품 상세 주문 내역 API

PUT /api/order -- 상품 주문 수정하기 API
```
|METHOD|API 목록|URL|예상일정|예상소요시간|개발일정|개발시간|작업결과서
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|POST|상품주문|X|07.27|30m|07.27|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-ORDER-.-%EC%83%81%ED%92%88-%EC%A3%BC%EB%AC%B8-API)|
|GET|상품 주문 내역|X|07.27|30m|07.27|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-ORDER-.-%EC%83%81%ED%92%88-%EC%A3%BC%EB%AC%B8-%EB%82%B4%EC%97%AD-API)|
|GET|상품 상세 주문 내역|X|07.28|30m|07.28|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-ORDER-.-%EC%83%81%ED%92%88-%EC%83%81%EC%84%B8-%EC%A3%BC%EB%AC%B8-%EB%82%B4%EC%97%AD-API)|
|PUT|상품 주문 수정하기|X|07.28|30m|07.28|30m|[가기](https://github.com/2BSJ/cafe24-shoppingmall/wiki/USER-ORDER-.-%EC%83%81%ED%92%88-%EC%A3%BC%EB%AC%B8-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0-API)|

* 주문의 경우 한번의 주문에 처리되는 로직이 많아 생각할 것이 많은 컨트롤러 였다. 지금은 주문부터~상품재고차감까지 트랜잭션 없이 구현해 놓았지만 프론트서버를 구현하면서 트랜잭션까지 구현해볼 계획이다.

<img src='https://github.com/2BSJ/cafe24-shoppingmall/blob/master/Readme%20image/swagger-admin.png'>  
<img src='https://github.com/2BSJ/cafe24-shoppingmall/blob/master/Readme%20image/swagger-user.png'>