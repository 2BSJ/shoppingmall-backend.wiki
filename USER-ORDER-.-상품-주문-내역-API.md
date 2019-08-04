## getList(상품 주문 내역)
### URL
```
GET http://cafe24-shoppingmall.com/api/order
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|Long userNo|유저 번호|

### Response Example
**200 Status** **주문 내역 가져왔을때**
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
"key" : null
}, {
"no" : 2,
"csStatus" : "b",
"payStatus" : "t",
"orderStatus" : "b",
"address" : "평내",
"homeNumber" : null,
"phoneNumber" : "010-9136-4365",
"message" : "경비실에 놔주세영",
"memberStatus" : "t",
"password" : null,
"regDate" : "2019-08-04 23:35:04.0",
"memberNo" : null,
"cartList" : null,
"key" : null
} ]
```

### 실제동작코드
**OrderController.java**
```java
//주문 내역
@ApiOperation(value="상품 주문 내역", notes ="상품 주문 내역API")
@RequestMapping(value = "", method = RequestMethod.GET)
public ResponseEntity<JSONResult> getList(
    @RequestParam Long userNo){

  if(userNo == 0L)
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청입니다."));
  else {
    List<OrderVo> orderList = orderService.getList(userNo);
    
    if(orderList==null)
      return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("주문내역 불러오기를 실패했습니다."));
    
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(orderList));
    
  }		
}
```

### TC CODE
```java
//회원이 주문한 전체내역
@Test
public void testBGetList() throws Exception{
  
  ResultActions resultActions;
// 1. 회원이 주문목록을 봤을때 성공 case
// 1.1 정상적 성공 case
  resultActions = 
  mockMvc
  .perform(get("/api/order")
  .param("userNo", "1")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));

}
```
