## getProductDetail(관리자 상품 상세 정보 조회)
### URL
```
GET http://cafe24-shoppingmall.com/api/admin/product/{no}
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|Long no | 클릭한 상품의 번호|
### Response Example
**200 Status** **상품 상세정보를 가져왔을때**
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
"name" : "나이키 저스트두잇 티셔츠",
"simpleDescription" : "나이키X양승준 콜라보 제품입니다",
"description" : "<div><span>나이키 두잇 X 양승준 콜라보 어쩌고저쩌고 전체 설명</span></div>",
"manufacture" : "미국",
"buycount" : 0,
"price" : 56000,
"deliverycost" : 5000,
"displayStatus" : "y",
"salesStatus" : "y",
"specialStatus" : "n",
"titleStatus" : "y",
"couponStatus" : "n",
"regDate" : "2019-08-04 20:55:18.0",
"modifyRegDate" : "2019-08-04 20:55:18.0",
"productStatus" : "y",
"categoryNo" : 1,
"optionList" : [ {
"no" : 1,
"value" : "빨강/S",
"price" : 2000,
"stock" : 100,
"productNo" : 1
}, {
"no" : 2,
"value" : "빨강/M",
"price" : 2000,
"stock" : 100,
"productNo" : 1
}, {
"no" : 3,
"value" : "빨강/L",
"price" : 2000,
"stock" : 100,
"productNo" : 1
} ],
"imageList" : [ {
"no" : 1,
"name" : "201907201400.jpg",
"directory" : "/img",
"titleStatus" : "y",
"productNo" : 1
}, {
"no" : 2,
"name" : "201907201401.jpg",
"directory" : "/img",
"titleStatus" : "n",
"productNo" : 1
} ],
"reviewList" : [ ]
}
}
```

**400 Status** **잘못된 상품번호로 접근했을때**
```java
Status = 400
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
   Body = {
"result" : "fail",
"message" : "잘못된 요청으로 상품상세정보 조회에 실패하였습니다",
"data" : null
}
```

### 실제동작코드
**AdminPorductController.java**
```java
/*
 * 
 *  getProductDetail 안에 countByNo 수정해야함.(해결)
 *  목록에서 관리자가 상품을 클릭했을때 상세 detail 정보 가져오는 컨트롤러
 */
@ApiOperation(value="관리자 상품 상세 정보 보기", notes ="관리자 상품 상세 정보 조회API")
@RequestMapping(value = "/{no}", method = RequestMethod.GET)
public ResponseEntity<JSONResult> getProductDetail(
    @PathVariable(value="no") Long no) {
  
  
  ProductVo productVo = adminProductService.getProductDetail(no);
  
  if(productVo != null)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(productVo));
  else
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청으로 상품상세정보 조회에 실패하였습니다"));
}
```

**AdminProductService.java**
```java
public ProductVo getProductDetail(Long no) {

  if(productDao.countByNo(no)==0)
    return null;
  else {
    return productDao.getProductDetail(no);
  }
}
```

### TC CODE
```java
@Test
public void testCGetProductDetail() throws Exception{
  ResultActions resultActions;
// 1. 성공 case==================================
//1.1  상품 상세정보 보기 물건 하나 클릭했을때
  resultActions =
  mockMvc
  .perform(get("/api/admin/product/1")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
// 2. 실패 case ===================
// 2.1 잘못된 값이 넘어갔을 경우
  resultActions =
  mockMvc
  .perform(get("/api/admin/product/0")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest())
  .andExpect(jsonPath("$.result", is("fail")));
  

}
```
