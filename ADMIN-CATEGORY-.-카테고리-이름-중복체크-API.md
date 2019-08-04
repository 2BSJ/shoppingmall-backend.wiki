## checkCategory(카테고리 이름 중복체크)
### URL
```
GET http://cafe24-shoppingmall.com/api/admin/category/{name}
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|`@Valid` String name |중복체크 검사할 name|
### Response Example
**200 Status** **카테고리 이름 중복체크 되었을때**
```java
Status = 200
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "fail",
"message" : "카테고리 이름이 존재합니다.",
"data" : null
}
```
**200 Status** **카테고리 이름 중복체크 안되어 사용 가능할때**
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
**AdminCategoryController.java**
```java
@ApiOperation(value="카테고리 이름 중복체크", notes ="카테고리 이름 중복 체크 API")
@RequestMapping(value = "/{name}", method = RequestMethod.GET)
public ResponseEntity<JSONResult> checkName(
    @PathVariable(value="name") String name) {
  
  Validator validator = 
      Validation.buildDefaultValidatorFactory().getValidator();
  
  Set<ConstraintViolation<CategoryVo>> validatorResults = 
      validator.validateProperty(new CategoryVo(name), "name"); 
  
  if (validatorResults.isEmpty() == false) {
    for (ConstraintViolation<CategoryVo> validatorResult : validatorResults) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(validatorResult.getMessage()));
    }
  }
  int countName = adminCategoryService.checkName(name);
  
  if(countName == 1) {	
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("카테고리 이름이 존재합니다."));
  }
  else {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));	
  }
    
}
```

### TC CODE
```java
@Test
public void testBcheckName() throws Exception{
  ResultActions resultActions;	
  String name;	
  //1. 중복체크 된 case ==================================
  name = "상의";
  resultActions =
  mockMvc
  .perform(get("/api/admin/category/{name}",name)
  .contentType(MediaType.APPLICATION_JSON)
  .characterEncoding("UTF-8"));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("fail")));
  
  //2. 중복없는 사용가능 case=================================
  name="사용가능";
  resultActions =
  mockMvc
  .perform(get("/api/admin/category/{name}",name)
  .contentType(MediaType.APPLICATION_JSON)
  .characterEncoding("UTF-8"));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
  
}
```
