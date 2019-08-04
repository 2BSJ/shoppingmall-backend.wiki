## deleteCart(장바구니 상품 삭제)
### URL
```
DELETE http://cafe24-shoppingmall.com/api/cart
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|List<Long> productNoList | 삭제할 productNo List|

### Response Example
**200 Status** **삭제 성공 했을때**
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

**400 Status** **리스트가 empty 일때**
```java
Status = 400
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
   Body = {
"result" : "fail",
"message" : "잘못된 요청입니다.",
"data" : null
}
```

### 실제동작코드
**CartController.java**
```java
@ApiOperation(value="장바구니 상품 삭제", notes ="장바구니 상품 삭제 API")
@RequestMapping(value = "", method = RequestMethod.DELETE)
public ResponseEntity<JSONResult> deleteCart(
    @RequestBody List<Long> productNoList) {
  

  int status = cartService.deleteProduct(productNoList);
  if(status == 1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else if(status == 400)
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청입니다."));
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("상품삭제에 실패하였습니다"));
}
```

### TC CODE
```java
@Test
public void testDDeleteVo() throws Exception{
  
  ResultActions resultActions;
// 1. 성공 case
// 1.1 회원이 장바구니 상품중 두개의 상품을 삭제했을때 case.
  
  List<Long> cartNoList = new ArrayList<Long>();
  Long long1 = 1L;
  Long long2 = 2L;
  cartNoList.add(long1);
  cartNoList.add(long2);
  
  resultActions = 
  mockMvc
  .perform(delete("/api/cart")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(cartNoList)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
  
// 2. 실패 case
// 2.1 리스트의 값이 없이 그냥 넘어갔을 때 case.
  
  List<Long> cartNoNumberList = new ArrayList<Long>();

  
  resultActions = 
  mockMvc
  .perform(delete("/api/cart")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(cartNoNumberList)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest())
  .andExpect(jsonPath("$.result", is("fail")));

}
```
