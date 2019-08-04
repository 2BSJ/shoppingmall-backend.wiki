## modifyOrder(상품 주문 수정하기)
### URL
```
PUT http://cafe24-shoppingmall.com/api/order
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|OrderVo|주문 수정 데이터 Vo|

### Response Example
**200 Status** **상품 주문 수정했을때 성공**
```java
Status = 200
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "success",
"message" : null,
"data" : true
}
```

### 실제동작코드
**OrderController.java**
```java
//환불 및 배송메시지만 수정가능
//반품은 상품이오고나서 다시 회사로보내면 회사에서 관리자로 수정
@ApiOperation(value="상품 주문 수정하기", notes ="상품 주문 수정하기 API")
@RequestMapping(value = "", method = RequestMethod.PUT)
public ResponseEntity<JSONResult> modifyOrder(
    @RequestBody OrderVo orderVo){
      
  int status = orderService.modifyOrder(orderVo);
  
  if(status == 1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청입니다."));
      
}
```

### TC CODE
```java
@Test
public void testDModifyVo() throws Exception{
  
  ResultActions resultActions;
// 1. 회원이 주문중에 주소나 message를 수정했을때 case
// 1.1 정상적 성공 case
  OrderVo orderVo1 = new OrderVo();
  orderVo1.setNo(1L);
  orderVo1.setMessage("집앞이었다가 다른데로 수정해주세요");
  
  resultActions = 
  mockMvc
  .perform(put("/api/order")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(orderVo1)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
}
```
