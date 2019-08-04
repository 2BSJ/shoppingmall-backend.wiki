## addCategory(카테고리 추가)
### URL
```
POST http://cafe24-shoppingmall.com/api/admin/category/{name}
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|CategoryVo | 카테고리 정보|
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
}
```

### 실제동작코드
**AdminCategoryController.java**
```java
@ApiOperation(value="카테고리 추가", notes ="카테고리 추가 API")
@RequestMapping(method = RequestMethod.POST)
public ResponseEntity<JSONResult> addCategory(
    @RequestBody CategoryVo categoryVo) {
  int result;
  if(categoryVo.getName()==null) {
    
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("카테고리 이름 값이 null값 입니다."));
  }
  result = adminCategoryService.addCategory(categoryVo);
  
  if(result == 1){
      
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  }
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("Insert 실패!"));
}
```

### TC CODE
```java
@Test
public void testCAddCategory() throws Exception{
  ResultActions resultActions;
  CategoryVo categoryVo1 = new CategoryVo();		
    
  //1. 최상위 카테고리 추가 케이스==================================
  //수정불가 데이터
  categoryVo1.setName("신발");
  
  resultActions =
  mockMvc
  .perform(post("/api/admin/category")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(categoryVo1)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.data",is(true)));
  
  //2. 하위 카테고리 추가 케이스============================
  CategoryVo categoryVo2 = new CategoryVo();	
  categoryVo2.setName("샌달");
  categoryVo2.setDepth(2);
  categoryVo2.setGroupNo(2);
  
  resultActions =
  mockMvc
  .perform(post("/api/admin/category")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(categoryVo2)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.data",is(true)));
  
}
```
