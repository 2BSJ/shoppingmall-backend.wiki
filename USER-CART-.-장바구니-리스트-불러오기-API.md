## getCartList(장바구니 리스트 가져오기)
### URL
```
GET http://cafe24-shoppingmall.com/api/cart/{no}
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|Long userNo | 장바구니 불러올 유저 no|

### Response Example
**200 Status** **상품목록 조회 성공 하였을때**
```java
Status = 200
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
   Body = {
"result" : "success",
"message" : null,
"data" : [ {
"no" : 1,
"amount" : 3,
"nonMemberNo" : 0,
"optionNo" : 1,
"memberNo" : 1,
"value" : "빨강/S",
"optionPrice" : 2000,
"name" : "나이키 저스트두잇 티셔츠",
"price" : 56000
}, {
"no" : 2,
"amount" : 2,
"nonMemberNo" : 0,
"optionNo" : 2,
"memberNo" : 1,
"value" : "빨강/M",
"optionPrice" : 2000,
"name" : "나이키 저스트두잇 티셔츠",
"price" : 56000
} ]
}
```
**400 Status**
```java
          Status = 400
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "fail",
  "message" : "장바구니 리스트 불러오기가 실패했습니다.",
  "data" : null
}
```

### 실제동작코드
**CartController.java**
```java
//장바구니 리스트 불러오기
@ApiOperation(value="장바구니 리스트 불러오기", notes ="장바구니 리스트 불러오기 API")
@RequestMapping(value = "/{no}", method = RequestMethod.GET)
public ResponseEntity<JSONResult> getCartList(
    @PathVariable(value="no") Long userNo) {
  
  List<CartVo> cartList = cartService.getList(userNo);
  
  if(cartList.isEmpty()) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("장바구니 리스트 불러오기가 실패했습니다."));
  }
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(cartList));
  
}
```

### TC CODE
```java
//장바구니에 상품 추가
@Test
public void testBGetList() throws Exception{
  
  ResultActions resultActions;
// 1. 회원이 장바구니 리스트를 불러왔을때 성공 case..
// 1.1 정상적 성공 case
  resultActions = 
  mockMvc
  .perform(get("/api/cart/1")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
  
// 2. 실패 case
// 2.1 유저정보로된 카트리스트가 없을때
  resultActions = 
  mockMvc
  .perform(get("/api/cart/2")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest())
  .andExpect(jsonPath("$.result", is("fail")));
}
```
