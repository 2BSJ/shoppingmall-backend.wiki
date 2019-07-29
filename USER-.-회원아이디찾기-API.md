## FindId(아이디찾기)
### URL
```
GET http://cafe24-shoppingmall.com/api/user/find/id
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|`required` name|중복체크할 아이디의 이름|
|`required` email|중복체크할 아이디의 이메일|
### Response Example
**200 Status** **아이디를 찾았을때**
```java
Status = 200
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
    "result" : "success",
    "message" : null,
    "data" : "test1"
}
```

**200 Status** **아이디를 못 찾았을때**
```java
Status = 200
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
    "result" : "fail",
    "message" : "아이디를 찾지 못하였습니다.",
    "data" : null
}
```
**400 Status**  
### 실제동작코드
**UserController.java**
```java
@ApiOperation(value="회원 아이디 찾기", notes ="회원아이디찾기 API")
@RequestMapping(value = "/find/id", method = RequestMethod.GET)
public ResponseEntity<JSONResult> findId(
    @RequestParam(value="name", required=true) String name,
    @RequestParam(value="email", required=true) String email){
  
  UserVo userVo = new UserVo();
  userVo.setName(name);
  userVo.setEmail(email);
  String findId;
  if((findId = userService.findId(userVo)) != null) {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(findId));
  }
  else {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("아이디를 찾지 못하였습니다."));
  }
  
}
```

### TC CODE
```java
@Test
public void testEFindId() throws Exception{

  ResultActions resultActions;		
  String name = "양승준";
  String email = "h3tmdwns@gmail.com";
  //1. Id찾기 성공 케이스==================================

  resultActions =
  mockMvc
  .perform(get("/api/user/find/id?name={name}&email={email}",name,email)
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.data", is("test1")));
  
  //2. Id찾기 실패 케이스 ======================================
  name="양승준";
  email="default@naver.com";
  
  resultActions =
  mockMvc//? parameter 시범케이스
  .perform(get("/api/user/find/id?name={name}&email={email}",name,email)
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("fail")));
  
  
}
```
  