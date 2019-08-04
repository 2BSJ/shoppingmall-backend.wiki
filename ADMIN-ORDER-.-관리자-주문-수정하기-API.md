## modifyOrder(상품 주문 수정하기)
### URL
```
PUT http://cafe24-shoppingmall.com/api/admin/order
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|OrderVo | 주문 수정한 데이터|
### Response Example
**200 Status** **주문 수정 성공했을때**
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
**AdminOrderController.java**
```java
//반품은 상품이오고나서 다시 회사로보내면 회사에서 관리자로 수정
@ApiOperation(value="상품 주문 수정하기", notes ="상품 주문 수정하기 API")
@RequestMapping(value = "", method = RequestMethod.PUT)
public ResponseEntity<JSONResult> modifyOrder(
    @RequestBody OrderVo orderVo){
  System.out.println(orderVo.getOrderStatus());
  int status = adminOrderService.modifyOrder(orderVo);
  
  if(status == 1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청입니다."));
      
}

### TC CODE
```java
@Test
public void testCModifyVo() throws Exception{
  
  ResultActions resultActions;
// 1. 회원의 주문중 입금을 확인해서 배송을 보냈을때 case 
// 1.1 정상적 성공 case
  OrderVo orderVo1 = new OrderVo();
  orderVo1.setNo(1L);
  orderVo1.setOrderStatus("p");
  
  resultActions = 
  mockMvc
  .perform(put("/api/admin/order")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(orderVo1)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
}
```
