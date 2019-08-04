## deleteCategory(카테고리 추가)
### URL
```
DELETE http://cafe24-shoppingmall.com/api/admin/category
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|CategoryVo | 삭제할 카테고리 정보|
### Response Example
**200 Status** **카테고리를 추가 하였을때**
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
**400 Status** **카테고리가 상품을 포함하고있을때 삭제하는 경우**
```java
Status = 400
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "fail",
"message" : "카테고리에 상품이 포함되어있습니다.",
"data" : null
}
```
**400 Status** **카테고리 no가 유효하지 않을경우**
```java
Status = 400
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "fail",
"message" : "카테고리 no가 없습니다.",
"data" : null
}
```

### 실제동작코드
**AdminCategoryController.java**
```java
@ApiOperation(value="카테고리 삭제", notes ="카테고리 삭제 API")
@RequestMapping(method = RequestMethod.DELETE)
public ResponseEntity<JSONResult> deleteCategory(
    @RequestBody CategoryVo categoryVo) {
  if(categoryVo.getNo()==0) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("카테고리 no가 없습니다."));
  }
  int result = adminCategoryService.deleteCategory(categoryVo);
  
  if(result == 400){
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("카테고리에 상품이 포함되어있습니다."));	
  }
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
}
```

**AdminCategoryService.java**
```java
public int deleteCategory(CategoryVo categoryVo) {
  int status = productDao.countCategoryNoInProductVo(categoryVo.getNo());
  if(status>=1)
    return 400;
  else			
    return categoryDao.deleteCategory(categoryVo);
}
```

### TC CODE
```java
@Test
public void testEDeleteCategory() throws Exception{
  ResultActions resultActions;	
  //1. delete 성공 case ==================================

  //1.1 최상위 카테고리인 신발 삭제했을때 -- 하위 카테고리인 샌달도 같이 삭제============
  CategoryVo categoryVo2 = new CategoryVo();	
  categoryVo2.setNo(2L);
  categoryVo2.setName("신발");
  categoryVo2.setDepth(1);
  categoryVo2.setGroupNo(2);
  
  resultActions =
  mockMvc
  .perform(delete("/api/admin/category")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(categoryVo2)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")))
  .andExpect(jsonPath("$.data", is(true)));
  
  //2. 실패 case
  //2.1 categoryVo가 이상한 값이 넘어갔을때
  
  CategoryVo categoryVo3 = new CategoryVo();	
  categoryVo3.setNo(0L);
  categoryVo3.setName("");
  categoryVo3.setDepth(0);
  categoryVo3.setGroupNo(0);
  
  resultActions =
  mockMvc
  .perform(delete("/api/admin/category")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(categoryVo3)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest())
  .andExpect(jsonPath("$.result", is("fail")));
  
  
  
  //2.1 카테고리를 참조하고 있는 상품이있을때 삭제했을때
  CategoryVo categoryVo1 = new CategoryVo();
  categoryVo1.setNo(1L);
  categoryVo1.setName("옷");
  categoryVo1.setDepth(1);
  categoryVo1.setGroupNo(1);
  
  resultActions =
  mockMvc
  .perform(delete("/api/admin/category")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(categoryVo1)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest())
  .andExpect(jsonPath("$.result", is("fail")));
}	
```
