## addProduct(장바구니에 상품추가)
### URL
```
POST http://cafe24-shoppingmall.com/api/cart
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|CartVo | 상품추가 데이터|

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

### 실제동작코드
**CartController.java**
```java
/*
 * CartVo를 담는 이유는 카트에 외래키로 user번호, 상품옵션 번호가 있어서 필요한정보를 cartvo에 담아서 올수있다.
 */
@ApiOperation(value="장바구니에 상품추가", notes ="장바구니에 상품추가 API")
@RequestMapping(value = "", method = RequestMethod.POST)
public ResponseEntity<JSONResult> addProduct(
    @RequestBody CartVo cartVo
    ) {	
  int result = cartService.addProduct(cartVo);
  
  if(result == 1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("장바구니에 상품추가를 실패했습니다."));
}
```

### TC CODE
```java
//장바구니에 상품 추가
@Test
public void testAAddProduct() throws Exception{
  
  ResultActions resultActions;
// 1. 회원이 상품을 장바구니에 담았을때 성공 case
// 1.1 정상적 성공 case
  CartVo cartVo = new CartVo();
  cartVo.setAmount(2);
  cartVo.setNonMemberNo(0);
  cartVo.setOptionNo(2L);
  cartVo.setMemberNo(1L);
  
  resultActions = 
  mockMvc
  .perform(post("/api/cart")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(cartVo)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));

}
```
