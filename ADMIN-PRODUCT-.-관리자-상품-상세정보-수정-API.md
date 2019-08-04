## getProductDetail(관리자 상품 상세 정보 수정)
### URL
```
PUT http://cafe24-shoppingmall.com/api/admin/product
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|ProductVo | 수정한 상품의 정보|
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
**AdminPorductController.java**
```java
@ApiOperation(value="관리자 상품 상세정보 수정 하기", notes ="관리자 상품 상세 정보 수정API")
@RequestMapping(value = "", method = RequestMethod.PUT)
public ResponseEntity<JSONResult> modifyProduct(
    @RequestBody ProductVo productVo) {
  

  int status = adminProductService.modifyProduct(productVo);
  
  if(status == 1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else if(status == 400)
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청입니다."));
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("상품수정에 실패하였습니다"));
}
```

**AdminProductService.java**
```java
public int modifyProduct(ProductVo productVo) {

  if(productDao.countByNo(productVo.getNo())==0)
    return 400;
  
  if(productDao.modifyProduct(productVo)!=1)
    return 0;
  
  // null로 비교하는 이유는 우선 Vo에 필드가 있는지없는지를 확인하기 위함.
  // List가 있을수도있고 없을수도 있기때문에
  if(productVo.getOptionList()!=null) {
    List<OptionVo> OptionList = productVo.getOptionList();
    
    for(OptionVo OptionVo : OptionList) {
      if(productDao.modifyOption(OptionVo)!=1)
        return 0;
    }
  }
  if(productVo.getImageList()!=null) {
    List<ImageVo> imageList = productVo.getImageList();

    for(ImageVo imageVo : imageList) {
      if(productDao.modifyImage(imageVo)!=1)
        return 0;
    }
  }
  return 1;
}
```

### TC CODE
```java
@Test
public void testDModifyProductDetail() throws Exception{
  ResultActions resultActions;
//1. 상품 업데이트 성공 case ==================================
//1.1 상품 상세에서 이미지와 옵션 및 상품정보를 바꿧을 때 성공 CASE==========		
  ProductVo productVo1 = new ProductVo();
  List<OptionVo> optionList = new ArrayList<OptionVo>();
  List<ImageVo> imageList = new ArrayList<ImageVo>();
  //상품 상세에서 옵션을 바꿧을경우 넘어오는 데이터
  OptionVo optionVo1 = new OptionVo(4L,"검흰/280(수정)",2000,100,2L);
  OptionVo optionVo2 = new OptionVo(5L,"검흰/285(수정)",2000,100,2L);	
  optionList.add(optionVo1);
  optionList.add(optionVo2);
  //상품 상세에서 이미지를 바꿧을때 넘어오는 데이터
  ImageVo imageVo1 = new ImageVo(3L,"201907211500(수정).jpg","/img","y",2L);
  ImageVo imageVo2 = new ImageVo(4L,"201907211501(수정).jpg","/img","n",2L);
  imageList.add(imageVo1);
  imageList.add(imageVo2);

  //상품 상세에서 상품정보를 수정하였을때 넘어오는 데이터
  productVo1.setNo(2L);
  productVo1.setName("아디다스 티셔츠 수정하기");
  productVo1.setSimpleDescription("아디다스 제품입니다. 수정하기");
  productVo1.setDescription("<div><span>아디다스 모라모라 수정했습니다.</span></div>");
  productVo1.setManufacture("영국수정하기");
  productVo1.setOptionList(optionList);
  productVo1.setImageList(imageList);

  resultActions =
  mockMvc
  .perform(put("/api/admin/product")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(productVo1)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
//1.2 상품 상세에서 상품정보만 바꿧을 때 성공 CASE==========	
  ProductVo productVo2 = new ProductVo();
  
  productVo2.setNo(1L);
  productVo2.setName("나이키 저스트두잇 수정하기");
  productVo2.setSimpleDescription("나이키X양승준 콜라보 수정");
  productVo2.setDescription("<div><span>나이키 모라모라 수정함</span></div>");
  productVo2.setManufacture("한국수정하기");
  
  resultActions =
  mockMvc
  .perform(put("/api/admin/product")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(productVo2)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));

//2. 업데이트 실패 case===========
  ProductVo productVo3 = new ProductVo();
  
  productVo3.setNo(5L);
  
  resultActions =
  mockMvc
  .perform(put("/api/admin/product")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(productVo3)));
  
  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest())
  .andExpect(jsonPath("$.result", is("fail")));
}
```
