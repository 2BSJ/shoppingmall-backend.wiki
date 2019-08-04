## deleteUser(관리자 유저 삭제하기)
### URL
```
DELETE http://cafe24-shoppingmall.com/api/admin/user/{no}
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|Long no | 삭제할 유저의 번호|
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
```

### 실제동작코드
**AdminUserController.java**
```java
@ApiOperation(value="유저 삭제하기", notes ="유저 삭제하기 API")
@RequestMapping(value = "/{no}", method = RequestMethod.DELETE)
public ResponseEntity<JSONResult> deleteUser(
    @PathVariable(value="no") Long no) {
  int result = adminUserService.deleteUser(no);
  if(result==1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("유저삭제에 실패했습니다"));
    
}
```

### TC CODE
```java
@Test
public void testBDeleteUser() throws Exception{
  
  ResultActions resultActions;
  
  resultActions = 
  mockMvc
  .perform(delete("/api/admin/user/1")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
  
  resultActions = 
  mockMvc
  .perform(delete("/api/admin/user/1")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
}
```
