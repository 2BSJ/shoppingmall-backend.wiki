## getProductList(유저 상품 리스트 불러오기)
### URL
```
GET http://cafe24-shoppingmall.com/api/product
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|String name | 이름을 검색했을때 넘어오는 param|
|Long categoryNo | 카테고리를 선택했을때 넘어오는 param|
|String specialStatus | 특별상품을 선택했을때 'y' , 'n'|
|String titleStatus | 대표상품을 선택했을때 'y' , 'n'|
### Response Example
**200 Status** **상품목록 조회 성공 하였을때**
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
"regDate" : "2019-08-04 22:58:50.0",
"modifyRegDate" : "2019-08-04 22:58:50.0",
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
"regDate" : "2019-08-04 22:58:51.0",
"modifyRegDate" : "2019-08-04 22:58:51.0",
"productStatus" : "y",
"categoryNo" : 1,
"optionList" : null,
"imageList" : null,
"reviewList" : null
} ]
```
**200 Status** **상품목록 조회 실패 하였을때**
```java
Status = 200
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "fail",
"message" : "상품목록 조회에 실패하였습니다",
"data" : null
}
```
### 실제동작코드
**ProductController.java**
```java
/*
 * 
 *  --- required param ---
 *  sales_status = "y"
 *  display_stats = "y" 인부분 select
 *  
 *  --- 선택적 param ---
 *  name 선택
 *  special_status 선택
 *  title_status 선택
 *  
 *  처음 getList -- category 상관없이 전체 List get
 *  category 선택했을때 groupno join으로 똑같은 groupno를 가져오되
 *  depth는 작은것들로 가져와야된다 ex) 상의 선택했으면 상의 종류를 가져오되 밑에 반팔,
 *  긴팔도 get해서 가져오게
 */

@Autowired
private ProductService productService;

//상품 리스트
@ApiOperation(value="유저 상품 리스트 불러오기", notes ="유저 상품 리스트 불러오기 API")
@RequestMapping(value = "", method = RequestMethod.GET)
public ResponseEntity<JSONResult> getProductList(
    @RequestParam(required=false) String name,
    @RequestParam(required=false, defaultValue="0") Long categoryNo,
    @RequestParam(required=false) String specialStatus,
    @RequestParam(required=false) String titleStatus) {
  
  List<ProductVo> productList = productService.getList(name,categoryNo,specialStatus,titleStatus);
  if(!productList.isEmpty())
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(productList));
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("상품목록 조회에 실패하였습니다"));
}
```

### TC CODE
```java
@Test
public void testBGetProductList() throws Exception{
  ResultActions resultActions;		
// 1. 성공 case==================================
//1.1 처음 유저가 상품목록을 들어왔을때
  resultActions =
  mockMvc
  .perform(get("/api/product")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")))
  .andExpect(jsonPath("$.data[0].name",is("나이키 저스트두잇 티셔츠")));
//1.2 유저가 대표상품만 보기 옵션 선택했을때
  resultActions =
  mockMvc
  .perform(get("/api/product")
  .param("titleStatus","y")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")))
  .andExpect(jsonPath("$.data[0].name",is("나이키 저스트두잇 티셔츠")));
//1.3 유저가 스페셜 상품만 보기 옵션 선택했을때
  resultActions =
  mockMvc
  .perform(get("/api/product")
  .param("specialStatus", "y")
  .contentType(MediaType.APPLICATION_JSON));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("fail")));
}
```
