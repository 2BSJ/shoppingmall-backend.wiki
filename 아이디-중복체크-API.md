### CheckId(중복체크)
##### URL
```
GET http://cafe24-shoppingmall.com/api/user/{id}
```
##### 요청사양
|Parameter|Description|
|:---:|:---:|
|<span style="color:red">required</span> id|중복체크할 아이디|
##### Response Example
* 200 Status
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
* 400 Status