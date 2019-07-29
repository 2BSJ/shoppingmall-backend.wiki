## FindPassword(비밀번호찾기)
### URL
```
GET http://cafe24-shoppingmall.com/api/user/find/password
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|`required` id|찾을 비밀번호의 아이디|
|`required` email|찾을 비밀번호의 이메일|
|`required` phone|찾을 비밀번호의 핸드폰번호|
### Response Example
**200 Status** **비밀번호를 찾았을때**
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
data가 true이면 새 비밀번호를 생성해서 이메일로 발송
```

**200 Status** **비밀번호를 못 찾았을때**
```java
Status = 200
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
    "result" : "fail",
    "message" : "비밀번호를 찾지 못하였습니다.",
    "data" : null
}
```
**400 Status**  
### 실제동작코드
**UserController.java**
```java
@ApiOperation(value="회원 패스워드 찾기", notes ="회원 패스워드 찾기 API")
@RequestMapping(value = "/find/password", method = RequestMethod.GET)
public ResponseEntity<JSONResult> findPassword(
    @RequestParam(value="id", required=true) String id,
    @RequestParam(value="email", required=true) String email,
    @RequestParam(value="phone", required=true) String phone){
  
  UserVo userVo = new UserVo();
  userVo.setId(id);
  userVo.setEmail(email);
  userVo.setPhoneNumber(phone);
  
  if(userService.findPassword(userVo) == 1) {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  }
  else {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("비밀번호를 찾지 못하였습니다."));
  }
  
}
```

### TC CODE
```java

	@Test
	public void testFFindPassword() throws Exception{

		ResultActions resultActions;		
		
		//1. Password 찾기 성공 케이스==================================

		resultActions =
		mockMvc
		.perform(get("/api/user/find/password")
		.param("id", "test1")
		.param("email", "h3tmdwns@gmail.com")
		.param("phone", "010-9136-4365")
		.contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("success")));
		
		//2. Password 찾기 실패 케이스 ======================================
		
		resultActions =
		mockMvc
		.perform(get("/api/user/find/password")
		.param("id", "test12")
		.param("email", "yyg0825@naver.com")
		.param("phone", "010-9136-4365")
		.contentType(MediaType.APPLICATION_JSON));
		
		resultActions
		.andDo(print())
		.andExpect(status().isOk())
		.andExpect(jsonPath("$.result", is("fail")));
		
		
	}
```
  