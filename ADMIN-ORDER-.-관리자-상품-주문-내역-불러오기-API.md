## getAdminOrderList(관리자 주문 목록 조회)
### URL
```
GET http://cafe24-shoppingmall.com/api/admin/product/{no}
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|Long memberNo | 주문한 유저 번호|
|String csStatus | 교환 c, 반품 rc , 환불 r , 기본 b |
|String payStatus | 입금전 f, 입금완료 t |
|String orderStatus | 배송준비중  b , 배송보류 f, 배송대기 r, 배송중 p , 배송완료 t |
|String memberStatus | 회원 t, 비회원 f|
### Response Example
**200 Status** **상품 상세정보를 가져왔을때**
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
"regDate" : "2019-08-04 22:07:24.0",
"memberNo" : null,
"cartList" : null,
"key" : "cafe"
} ]
}
```


### 실제동작코드
**AdminOrderController.java**
```java
//주문 내역
@ApiOperation(value="주문 목록 내역", notes ="주문 목록 내역API")
@RequestMapping(value = "", method = RequestMethod.GET)
public ResponseEntity<JSONResult> getAdminOrderList(
    @RequestParam(required=false, defaultValue="0") Long memberNo,
    @RequestParam(required=false) String csStatus,
    @RequestParam(required=false) String payStatus,
    @RequestParam(required=false) String orderStatus,
    @RequestParam(required=false) String memberStatus){

  //getList 처음에 파라미터 안넘어 오는 경우 -> 관리자가 처음에 주문조회를했을경우 -> 처음 주문목록에 들어왔을때.
  //getList 메서드에 파라메타값이 존재할경우 -> 조회옵션을 설정하였을경우
  List<OrderVo> orderList = adminOrderService.getAdminOrderList(memberNo,csStatus,payStatus,orderStatus,memberStatus);
  if(orderList.isEmpty())
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("주문내역 조회에 실패하였습니다"));
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(orderList));
  }	
```

**AdminOrderService.java**
```java
public List<OrderVo> getAdminOrderList(Long memberNo, String csStatus, String payStatus, String orderStatus,
    String memberStatus) {
  Map<String,Object> map = new HashMap<String,Object>();
  map.put("memberNo", memberNo);
  map.put("csStatus", csStatus);
  map.put("payStatus", payStatus);
  map.put("orderStatus",orderStatus);
  
  return orderDao.getAdminOrderList(map);
}
```

### TC CODE
```java
@Test
public void testAGetListByOption() throws Exception{
  
  ResultActions resultActions;
// 1.1 정상적 성공 case
  
  resultActions = 
  mockMvc
  .perform(get("/api/admin/order")
  .param("csStatus", "b")
  .param("orderStatus", "b")
  .param("payStatus", "t")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
  
  resultActions = 
  mockMvc
  .perform(get("/api/admin/order")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));

}
```
