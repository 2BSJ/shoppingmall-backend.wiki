## getProductList(관리자 상품 목록 조회)
### URL
```
GET http://cafe24-shoppingmall.com/api/admin/product
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|String name | 검색할 상품 이름|
|Long CategoryNo| 검색할 카테고리 종류|
|String displayStatus | 진열 상태 |
|String salesStatus | 판매 상태|
### Response Example
**200 Status** **상품 목록 조회에 성공했을때**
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
"optionList" : null,
"imageList" : null,
"reviewList" : null
}, {
"no" : 2,
"name" : "아디다스 티셔츠",
"simpleDescription" : "아디다스 제품입니다.",
"description" : "<div><span>아디다스 모라모라</span></div>",
"manufacture" : "영국",
"buycount" : 0,
"price" : 66000,
"deliverycost" : 10000,
"displayStatus" : "y",
"salesStatus" : "y",
"specialStatus" : "n",
"titleStatus" : "n",
"couponStatus" : "n",
"regDate" : "2019-08-04 20:55:19.0",
"modifyRegDate" : "2019-08-04 20:55:19.0",
"productStatus" : "y",
"categoryNo" : 1,
"optionList" : null,
"imageList" : null,
"reviewList" : null
} ]
}
```

### 실제동작코드
**AdminPorductController.java**
```java
/*
 * 
 *  관리자 상품 목록조회에서는 image와 option없이 간략한 상품정보들이 List로 쭈욱 보여지게됨
 *  관리자는 들어간후 option 선택으로 자신이 원하는 셋팅으로 이름이나 판매중인상품 등을 조회할 수 있음.
 */
@ApiOperation(value="관리자 상품 목록 조회", notes ="관리자 상품 전체목록 조회API")
@RequestMapping(value = "", method = RequestMethod.GET)
public ResponseEntity<JSONResult> getProductList(
    @RequestParam(required=false) String name,
    @RequestParam(required=false, defaultValue="0") Long categoryNo,
    @RequestParam(required=false) String displayStatus,
    @RequestParam(required=false) String salesStatus) {
  
  //getList 메서드에 전부다 null,0,null,null인 경우 -> 처음에 관리자 상품목록조회를 클릭해서 들어왔을때 전체 목록 조회
  //getList 메서드에 파라메타값이 존재할경우 -> 조회옵션을 설정하였을경우
  List<ProductVo> productList = adminProductService.getList(name,categoryNo,displayStatus,salesStatus);
  if(!productList.isEmpty())
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(productList));
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("상품목록 조회에 실패하였습니다"));
}
```

**AdminProductService.java**
```java
public List<ProductVo> getList(String name, Long categoryNo, String displayStatus, String salesStatus) {
  
  Map<String,Object> map = new HashMap<String,Object>();
  map.put("name",name);
  map.put("categoryNo",categoryNo);
  map.put("displayStatus",displayStatus);
  map.put("salesStatus",salesStatus);
  return productDao.getListFromAdmin(map);
}
```

### TC CODE
```java
@Test
public void testBGetProductList() throws Exception{
  ResultActions resultActions;		
// 1. 성공 case==================================
//1.1 처음 관리자 상품목록 들어왔을때
  resultActions =
  mockMvc
  .perform(get("/api/admin/product")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")))
  .andExpect(jsonPath("$.data[0].name",is("나이키 저스트두잇 티셔츠")))
  .andExpect(jsonPath("$.data[1].name",is("아디다스 티셔츠")));
//1.2 상품목록에서 검색어와 category를 선택했을때
  resultActions =
  mockMvc
  .perform(get("/api/admin/product")
  .param("name", "아디다스") // like % % 
  .param("categoryNo", "1")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
//1.3 판매중이지 않은 상품만 조회했을때
  resultActions =
  mockMvc
  .perform(get("/api/admin/product")
  .param("salesStatus", "n")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("fail")));
//2. 상품목록 조회 실패 case==================
//2.1 데이터가 없을경우
  resultActions =
  mockMvc
  .perform(get("/api/admin/product")
  .param("categoryNo", "5")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("fail")));
}
```
