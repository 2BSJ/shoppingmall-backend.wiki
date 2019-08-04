## Join(회원가입)
### URL
```
POST http://cafe24-shoppingmall.com/api/user/login
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|UserVo | 로그인에 필요한 데이터|
### Response Example
**200 Status** **로그인 성공했을때**
```java
Status = 200
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "success",
"message" : null,
"data" : {
"no" : 1,
"name" : "양승준",
"id" : "test1",
"password" : null,
"regDate" : "2019-08-04 19:23:29.0",
"phoneNumber" : "010-9136-4365",
"age" : 28,
"address" : "경기도 남양주시 호평동",
"email" : "yyg0825@naver.com",
"gender" : "male",
"point" : 0,
"ordercount" : 0,
"role" : "ROLE_USER"
}
```
**200 Status** **로그인 실패했을때**
```java
Status = 200
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "fail",
"message" : "login실패!",
"data" : null
}
```  
### 실제동작코드
**UserController.java**
```java
@ApiOperation(value="회원 로그인", notes ="로그인 API")
@RequestMapping(value = "/login", method = RequestMethod.POST)
public ResponseEntity<JSONResult> login(
    @RequestBody UserVo userVo){

  UserVo authUserVo;

  if((authUserVo=userService.login(userVo)) != null) {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(authUserVo));
  }
  else {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("login실패!"));
  }
  
}
```

### TC CODE
```java
@Test
public void testCLogin() throws Exception{
  ResultActions resultActions;
  UserVo userVo = new UserVo();		
  
  //1. 로그인 성공 케이스==================================
  userVo.setId("test1");
  userVo.setPassword("test123!!");
  
  resultActions =
  mockMvc
  .perform(post("/api/user/login")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(userVo)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.data.id", is("test1")))
  .andExpect(jsonPath("$.data.gender", is("male")));
  
  //2. 로그인 실패 케이스=================================
  userVo.setId("test1");
  userVo.setPassword("test123");
  
  resultActions =
  mockMvc
  .perform(post("/api/user/login")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(userVo)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("fail")));
  
}
```
