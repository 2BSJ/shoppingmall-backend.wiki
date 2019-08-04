## Modify(정보수정)
### URL
```
POST http://cafe24-shoppingmall.com/api/user/login
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|`@Vaild` UserVo | 정보수정하고 넘어오는 Vo객체|
### Response Example
**200 Status** **수정 성공했을때**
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

**400 Status** **유효성 검사에 걸렸을때**
```java
Status = 400
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "fail",
"message" : "Invalid Password",
"data" : null
}
```
### 실제동작코드
**UserController.java**
```java
@ApiOperation(value="회원정보수정", notes ="회원정보수정 API")
@RequestMapping(value = "", method = RequestMethod.PUT)
public ResponseEntity<JSONResult> modify(
    @RequestBody @Valid UserVo userVo,
    BindingResult bindingResult){

  //password,email,address,phoneNumber 변경가능
  if( bindingResult.hasErrors()) {
    List<ObjectError> list = bindingResult.getAllErrors();
    for(ObjectError error : list) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
    }
  }

  if(userService.modify(userVo)==1) {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  }
  else {
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("수정에 실패하였습니다."));
  }

}

```

### TC CODE
```java
@Test
public void testDUpdate() throws Exception{
  ResultActions resultActions;
  UserVo userVo = new UserVo();		

  //1. 업데이트 성공 케이스==================================
  //1.1 전부폼에있을때
  //수정불가 데이터
  userVo.setNo(1L);
  userVo.setName("양승준");
  userVo.setId("yyg0825");
  userVo.setGender("남");

  //수정가능 데이터
  userVo.setAddress("경기도 남양주시 평내동");
  userVo.setEmail("h3tmdwns@gmail.com");
  userVo.setPhoneNumber("010-9136-4365");
  userVo.setPassword("test123!!!!");

  resultActions =
  mockMvc
  .perform(put("/api/user")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(userVo)));

  resultActions
  .andDo(print())
  .andExpect(status().isOk());
  //1.2 중간중간만 수정하였을때
  //수정불가 데이터
  UserVo userVo1 = new UserVo();
  userVo1.setNo(1L);
  userVo1.setName("양승준");
  userVo1.setId("yyg0825");
  userVo1.setGender("남");

  //수정가능 데이터
  userVo1.setAddress("경기도 남양주시 평내동");
  userVo1.setEmail("h3tmdwns@gmail.com");
  userVo1.setPhoneNumber("010-9136-4365");

  resultActions =
  mockMvc
  .perform(put("/api/user")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(userVo)));

  resultActions
  .andDo(print())
  .andExpect(status().isOk());

  //2. 업데이트 실패 케이스====================================
  //2.1 valid password 실패케이스
  userVo.setPassword("test123");

  resultActions =
  mockMvc
  .perform(put("/api/user")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(userVo)));

  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest());

  //2.2 valid email 실패케이스
  userVo.setEmail("123.com");

  resultActions =
  mockMvc
  .perform(put("/api/user")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(userVo)));

  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest());
}
```
