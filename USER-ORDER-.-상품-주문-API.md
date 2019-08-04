## addOrder(상품주문)
### URL
```
POST http://cafe24-shoppingmall.com/api/order
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|OrderVo| 주문 정보 Vo|

### Response Example
**200 Status** **상품 주문 성공 했을때**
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
//상품 주문
//optionNo를 가져오는이유는 외래키로 상품번호와 옵션이름번호를 가지고있어서 주문한 옵션,상품정보를 다 볼 수있음.
//장바구니에서 주문하는순간 cart에 체크한상품들이 list형태로 담겨서 orderVo로 컨트롤러로 넘어감.
//주문과동시에 구매한 수량 만큼 상품의 재고에서 차감됨.
@ApiOperation(value="상품 주문", notes ="상품 주문API")
@RequestMapping(value = "", method = RequestMethod.POST)
public ResponseEntity<JSONResult> addOrder(
    @RequestBody OrderVo orderVo){

  int status = orderService.addOrder(orderVo);
  
  if(status == 1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else if(status == 400)
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청입니다."));
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("상품주문에 실패하였습니다"));
  
}
```

### TC CODE
```java
@Test
public void testAAddOrder() throws Exception{
  
  ResultActions resultActions;
// 1. 회원이 상품을 주문했을때 성공 case
// 1.1 정상적 성공 case
  List<CartVo> cartList = new ArrayList<CartVo>();
  CartVo cartVo1 = new CartVo();
  cartVo1.setNo(1L);
  cartVo1.setAmount(2);
  cartVo1.setOptionNo(1L);
  cartVo1.setMemberNo(1L);
  cartList.add(cartVo1);
  
  OrderVo orderVo = new OrderVo();
  orderVo.setCsStatus("b");
  orderVo.setPayStatus("t");
  orderVo.setOrderStatus("b");
  orderVo.setAddress("평내");
  orderVo.setPhoneNumber("010-9136-4365");
  orderVo.setMessage("경비실에 놔주세영");
  orderVo.setMemberStatus("t");
  orderVo.setMemberNo(1L);
  
  //orderVo.setHomeNumber("0");
  //orderVo.setPassword("1234");
  orderVo.setCartList(cartList);
  
  
  resultActions = 
  mockMvc
  .perform(post("/api/order")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(orderVo)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));

}
```
