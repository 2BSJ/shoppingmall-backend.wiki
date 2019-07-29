## CheckId(중복체크)
### URL
```
GET http://cafe24-shoppingmall.com/api/user/{id}
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|`required` id|중복체크할 아이디|
### Response Example
**200 Status**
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
**400 Status**  
### 실제동작코드
**UserController.java**
```java
@ApiOperation(value="아이디 중복체크", notes ="아이디 중복 체크 API")
@RequestMapping(value = "/{id}", method = RequestMethod.GET)
public ResponseEntity<JSONResult> checkid(
    @PathVariable(value="id") String id) {
  
  Validator validator = 
      Validation.buildDefaultValidatorFactory().getValidator();
  
  Set<ConstraintViolation<UserVo>> validatorResults = 
      validator.validateProperty(new UserVo(id), "id"); // 어떤 validate를 만들지 모르니까 스캔을 하게 만들어줌
  
  if (validatorResults.isEmpty() == false) {
    for (ConstraintViolation<UserVo> validatorResult : validatorResults) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(validatorResult.getMessage()));
    }
  }
  int countId = userService.checkId(id);
  
  if(countId == 1) {	
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("아이디가 존재합니다."));
  }
  else {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));	
  }
    
}
```

### TC CODE
```java
	@Test
	public void testACheckid() throws Exception{
		
		ResultActions resultActions;
		//=====================아이디가 중복체크 된 case==================
		
		resultActions = 
		mockMvc
		.perform(get("/api/user/test1")
		.contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("fail")));
		
		//=====================중복은 아니지만 valid에 걸린 case==================
		
		resultActions = 
		mockMvc.perform(get("/api/user/1test2")
		.contentType(MediaType.APPLICATION_JSON));
				
		resultActions
		.andExpect(status().isBadRequest())
		.andExpect(jsonPath("$.result", is("fail")))
		.andDo(print());
		
		
		resultActions = 
		mockMvc.perform(get("/api/user/te2")
		.contentType(MediaType.APPLICATION_JSON));
				
		resultActions
		.andExpect(status().isBadRequest())
		.andExpect(jsonPath("$.result", is("fail")))
		.andDo(print());
		
		//=====================사용가능 case==================
		
		resultActions = 
		mockMvc.perform(get("/api/user/test2")
		.contentType(MediaType.APPLICATION_JSON));
				
		resultActions
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")))
		.andDo(print());
	}
```
  