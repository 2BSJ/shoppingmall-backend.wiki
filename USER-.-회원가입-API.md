## Join(회원가입)
### URL
```
POST http://cafe24-shoppingmall.com/api/user
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|`required` `valid` id|아이디|
|`required` `valid` password|패스워드|
|`required` `valid` name|이름|
|`required` `valid` phoneNumber|핸드폰번호|
|`required` age|나이|
|`required` address|주소|
|`required` `valid` email|이메일|
|`required` `valid` gender|성별|
### Response Example
**200 Status** **회원가입 성공했을때**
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
**400 Status** **유효성검사에 걸렸을때**
```java
Status = 400
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "fail",
"message" : "Invalid Id",
"data" : null
}
```  
### 실제동작코드
**UserController.java**
```java
@ApiOperation(value="회원가입", notes ="회원가입 API")
@RequestMapping(value = "", method = RequestMethod.POST)
public ResponseEntity<JSONResult> join(@RequestBody @Valid UserVo userVo,BindingResult bindingResult) {

  if( bindingResult.hasErrors()) {
    List<ObjectError> list = bindingResult.getAllErrors();
    for(ObjectError error : list) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
    }
  }
  int result = userService.join(userVo);
  if(result == 1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("회원가입 실패"));

}
```

### TC CODE
```java
@Test
public void testBJoin() throws Exception{
  ResultActions resultActions;
  
  //1. 기본 join 가능 Data
  UserVo userVo1 = new UserVo();		
  userVo1.setId("test2");
  userVo1.setPassword("test123!!!");
  userVo1.setName("신현준");
  userVo1.setPhoneNumber("010-3330-8969");
  userVo1.setAge(28);
  userVo1.setAddress("경기도 남양주시 호평동");
  userVo1.setEmail("burgom92@naver.com");
  userVo1.setGender("male");
  
  resultActions =
  mockMvc
  .perform(post("/api/user")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(userVo1)));

  resultActions
  .andDo(print())
  .andExpect(status().isOk());
  
  //2. id valid 걸리는 data
  UserVo userVo2 = new UserVo();		
  userVo2.setId("3test2");
  userVo2.setPassword("test123!!!");
  userVo2.setName("신현준");
  userVo2.setPhoneNumber("010-3330-8969");
  userVo2.setAge(28);
  userVo2.setAddress("경기도 남양주시 호평동");
  userVo2.setEmail("burgom92@naver.com");
  userVo2.setGender("male");
  
  resultActions =
  mockMvc
  .perform(post("/api/user")	
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(userVo2)));

  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest());	
  
  //3. password valid 걸리는 data
  UserVo userVo3 = new UserVo();		
  userVo3.setId("test2");
  userVo3.setPassword("test123");
  userVo3.setName("신현준");
  userVo3.setPhoneNumber("010-3330-8969");
  userVo3.setAge(28);
  userVo3.setAddress("경기도 남양주시 호평동");
  userVo3.setEmail("burgom92@naver.com");
  userVo3.setGender("male");
  
  resultActions =
  mockMvc
  .perform(post("/api/user")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(userVo3)));

  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest());
  
  //4. email valid 걸리는 data
  UserVo userVo4 = new UserVo();		
  userVo4.setId("test2");
  userVo4.setPassword("test123!!");
  userVo4.setName("신현준");
  userVo4.setPhoneNumber("010-3330-8969");
  userVo4.setAge(28);
  userVo4.setAddress("경기도 남양주시 호평동");
  userVo4.setEmail("1burgom92@naver.com");
  userVo4.setGender("male");
  
  resultActions =
  mockMvc
  .perform(post("/api/user")	
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(userVo4)));

  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest());
}
```
  