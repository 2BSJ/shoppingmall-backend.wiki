## modifyCart(장바구니에 상품수량 수정)
### URL
```
PUT http://cafe24-shoppingmall.com/api/cart
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|List<CartVo> cartList | 수량 수정한 cartVo List|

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
"data" : true
}
```

**400 Status** **리스트는 넘어갔지만 번호가 유효하지 않을때**
```java
Status = 400
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
   Body = {
"result" : "fail",
"message" : "잘못된 요청입니다.",
"data" : null
```

### 실제동작코드
**CartController.java**
```java
@ApiOperation(value="장바구니 상품 수량수정", notes ="장바구니 상품 수량 수정 API")
@RequestMapping(value = "", method = RequestMethod.PUT)
public ResponseEntity<JSONResult> modifyCart(
    @RequestBody List<CartVo> cartList) {
  

  int status = cartService.modifyCart(cartList);
  if(status == 1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else if(status == 400)
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청입니다."));
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("상품수량수정에 실패하였습니다"));
}
```

### TC CODE
```java
@Test
public void testCModifyVo() throws Exception{
  
  ResultActions resultActions;
// 1. 성공 case
// 1.1 회원이 장바구니 상품중 두개의 상품을 삭제했을때 case.
  
  List<CartVo> cartList = new ArrayList<CartVo>();
  CartVo cartVo1 = new CartVo();
  cartVo1.setAmount(5);
  cartVo1.setNo(1L);
  cartList.add(cartVo1);
  
  resultActions = 
  mockMvc
  .perform(put("/api/cart")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(cartList)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
  
// 2. 실패 case
// 2.1 리스트의 값이 없이 그냥 넘어갔을 때 case.
  
  List<CartVo> failcartList = new ArrayList<CartVo>();

  
  resultActions = 
  mockMvc
  .perform(put("/api/cart")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(failcartList)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest())
  .andExpect(jsonPath("$.result", is("fail")));
// 2.2 리스트는 넘어갔지만 카트의 번호가 유효하지 않을때 case.
  cartList.clear();
  cartVo1.setAmount(5);
  cartVo1.setNo(5L);
  cartList.add(cartVo1);
  
  resultActions = 
  mockMvc
  .perform(put("/api/cart")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(cartList)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("fail")));
  
  

}
```
