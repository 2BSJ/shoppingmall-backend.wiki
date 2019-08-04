## deleteProduct(관리자 상품 삭제)
### URL
```
DELETE http://cafe24-shoppingmall.com/api/admin/product
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|List<Long> productNoList | 삭제할 상품번호들 List|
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
"data" : true
}
```

### 실제동작코드
**AdminPorductController.java**
```java
@ApiOperation(value="관리자 상품 삭제", notes ="관리자 상품 삭제")
@RequestMapping(value = "", method = RequestMethod.DELETE)
public ResponseEntity<JSONResult> deleteProduct(
    @RequestBody List<Long> productNoList) {
  

  int status = adminProductService.deleteProduct(productNoList);
  
  if(status == 1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else if(status == 400)
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청입니다."));
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("상품수정에 실패하였습니다"));
}
```

**AdminProductService.java**
```java
public int deleteProduct(List<Long> productNoList) {
  
  if(productNoList.isEmpty()) {
    return 400;
  }
  else {
    productDao.deleteProduct(productNoList);
    return 1;
  }
  
  
}
```

### TC CODE
```java
@Test
public void testEDeleteProduct() throws Exception{
  ResultActions resultActions;
//1. 상품 삭제 성공 case ==================================
//1.1 상품 상세에서 여러개를 체크후 삭제버튼을 클릭했을때==========		
  List<Long> productNoList = new ArrayList<Long>();
  Long long1 = 1L;
  Long long2 = 2L;
  
  productNoList.add(long1);
  productNoList.add(long2);
  
  resultActions =
  mockMvc
  .perform(delete("/api/admin/product")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(productNoList)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
}
```
