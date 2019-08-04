## getList(카테고리 리스트 불러오기)
### URL
```
POST http://cafe24-shoppingmall.com/api/admin/category/list
POST http://cafe24-shoppingmall.com/api/admin/category/list/{groupNo}
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|groupNo |상위 카테고리를 클릭했을때 그 카테고리의 그룹넘버|
### Response Example
**200 Status** **카테고리 가져오기 성공했을때**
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
"name" : "상의",
"depth" : 1,
"groupNo" : 1
} ]
}
```
### 실제동작코드
**AdminCategoryController.java**
```java
@ApiOperation(value="카테고리 리스트 불러오기", notes ="카테고리 리스트 불러오기 API")
@RequestMapping(value={"/list","/list/{groupNo}"} ,method = RequestMethod.GET)
public ResponseEntity<JSONResult> getCategoryList(
    @PathVariable Optional<Integer> groupNo) {
  List<CategoryVo> categoryList = adminCategoryService.getCategoryList(groupNo);
  
  
  if(categoryList.isEmpty()) {	
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("카테고리 리스트를 가져오지 못했습니다."));
  }
  else {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(categoryList));	
  }
    
}	
```

### TC CODE
```java
@Test
public void testAgetList() throws Exception{
  ResultActions resultActions;		
  //1. 처음에 들어있던 category Get ==================================
  resultActions =
  mockMvc
  .perform(get("/api/admin/category/list")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")))
  .andExpect(jsonPath("$.data[0].name", is("상의")));

}	
```
