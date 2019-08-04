## getAdminOrderList(관리자 주문 상세내역 조회)
### URL
```
GET http://cafe24-shoppingmall.com/api/admin/order/{no}
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|Long orderNo | 주문번호|
### Response Example
**200 Status** **주문 상세내역 가져오기 성공했을때**
```java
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
"regDate" : "2019-08-04 22:07:24.0",
"memberNo" : null,
"cartList" : null
} ]
}
```


### 실제동작코드
**AdminOrderController.java**
```java
@ApiOperation(value="상품 상세 주문 내역", notes ="상품 상세 주문 내역API")
@RequestMapping(value = "/{no}", method = RequestMethod.GET)
public ResponseEntity<JSONResult> getDetailList(
    @PathVariable(value="no") Long orderNo){
      
  OrderVo orderVo = adminOrderService.getDetailList(orderNo);
  
  if(orderVo != null)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(orderVo));
  else
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청으로 상품상세정보 조회에 실패하였습니다"));
      
}
```

### TC CODE
```java
// 주문한 상세내역 보기
	@Test
	public void testBGetVo() throws Exception{
		
		ResultActions resultActions;
	// 1. 회원이 주문목록을 봤을때 성공 case
	// 1.1 정상적 성공 case
		resultActions = 
		mockMvc
		.perform(get("/api/admin/order/1")
		.contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")));
	}
```
