## getDetailList(상품 상세 주문 내역)
### URL
```
GET http://cafe24-shoppingmall.com/api/order/{no}
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|Long orderNo|주문 번호|

### Response Example
**200 Status** **상세 주문 내역 가져왔을때**
```java
Status = 200
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "success",
"message" : null,
"data" : {
"no" : 1,
"csStatus" : "b",
"payStatus" : "t",
"orderStatus" : "b",
"address" : "호평",
"homeNumber" : "031-511-0365",
"phoneNumber" : "010-9136-4365",
"message" : "경비실에 맡겨요",
"memberStatus" : "t",
"password" : null,
"regDate" : "2019-08-04 23:35:03.0",
"memberNo" : null,
"cartList" : null,
"key" : "cafe"
}
}
```

### 실제동작코드
**OrderController.java**
```java
@ApiOperation(value="상품 상세 주문 내역", notes ="상품 상세 주문 내역API")
@RequestMapping(value = "/{no}", method = RequestMethod.GET)
public ResponseEntity<JSONResult> getDetailList(
    @PathVariable(value="no") Long orderNo){
      
  OrderVo orderVo = orderService.getDetailList(orderNo);
  
  if(orderVo != null)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(orderVo));
  else
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청으로 상품상세정보 조회에 실패하였습니다"));
      
}
```

### TC CODE
```java
//회원이 주문한 전체내역
//회원이 주문한 상세내역
@Test
public void testCGetVo() throws Exception{
  
  ResultActions resultActions;
// 1. 회원이 주문목록을 봤을때 성공 case
// 1.1 정상적 성공 case
  resultActions = 
  mockMvc
  .perform(get("/api/order/1")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
}
```
