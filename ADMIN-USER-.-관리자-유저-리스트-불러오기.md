## getUserList(관리자 유저 리스트 불러오기)
### URL
```
GET http://cafe24-shoppingmall.com/api/admin/user
```
### Response Example
**200 Status** **불러 왔을때**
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
"name" : "양승준",
"id" : "test1",
"password" : null,
"regDate" : "2019-08-04 21:32:59.0",
"phoneNumber" : "010-9136-4365",
"age" : 28,
"address" : null,
"email" : null,
"gender" : "male",
"point" : 0,
"ordercount" : 0,
"role" : "ROLE_USER"
} ]
}
```

### 실제동작코드
**AdminUserController.java**
```java
@ApiOperation(value="유저 리스트 불러오기", notes ="유저 리스트 불러오기API")
@RequestMapping(value = "", method = RequestMethod.GET)
public ResponseEntity<JSONResult> getList() {
  List<UserVo> userList = adminUserService.getAllVo();
  if(!userList.isEmpty())
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(userList));
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("유저목록 조회에 실패하였습니다"));
    
}
```

### TC CODE
```java
//유저 리스트 가져오기 테스트
@Test
public void testAGetUserList() throws Exception{
  
  ResultActions resultActions;
  //=====================아이디가 중복체크 된 case==================
  
  resultActions = 
  mockMvc
  .perform(get("/api/admin/user")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
}
```
