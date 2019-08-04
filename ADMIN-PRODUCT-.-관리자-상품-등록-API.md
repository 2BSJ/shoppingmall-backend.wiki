## addProduct(관리자 상품 추가)
### URL
```
POST http://cafe24-shoppingmall.com/api/admin/product
```
### 요청사양
|Parameter|Description|
|:---:|:---:|
|ProductVo | 추가할 상품의 정보|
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
**400 Status** **카테고리no가 유효하지 않는 값일때**
```java
Status = 400
Error message = null
Headers = {Content-Type=[application/json;charset=UTF-8]}
Content type = application/json;charset=UTF-8
  Body = {
"result" : "fail",
"message" : "잘못된 요청입니다.",
"data" : null
}
```

### 실제동작코드
**AdminPorductController.java**
```java
@ApiOperation(value="상품등록", notes ="상품등록 API")
@RequestMapping(method = RequestMethod.POST)
public ResponseEntity<JSONResult> addProduct(
    @RequestBody ProductVo productVo) {
  
    //0 실패 1 성공 400 catetoryNo 잘못된요청
  int status = adminProductService.insertProduct(productVo);
  if(status == 1)
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(true));
  else if(status == 400)
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("잘못된 요청입니다."));
  else
    return ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("상품등록에 실패하였습니다"));
      
}
```

**AdminProductService.java**
```java
public int insertProduct(ProductVo productVo) {
  /*
   * 
   * productVo
   */
  //유효한 카테고리no인지 확인
  if(productDao.checkInvalidCategoryNo(productVo.getCategoryNo())!=1)
    return 400;
  
  int result = productDao.insertProduct(productVo);
  List<OptionVo> OptionList = productVo.getOptionList();
  List<ImageVo> imageList = productVo.getImageList();
  
  //상품을 등록하고 데이터베이스에 등록된 상품키로 추가 옵션,image에 상품번호외래키를 설정해준뒤 인서트
  for(OptionVo OptionVo : OptionList) {
    OptionVo.setProductNo(productVo.getNo());
    
    if(productDao.insertOption(OptionVo)!=1)
      return 0;
  }
  for(ImageVo imageVo : imageList) {
    imageVo.setProductNo(productVo.getNo());
    if(productDao.insertImage(imageVo)!=1)
      return 0;
  }
  return 1;
}
```

### TC CODE
```java
@Test
public void testAAddProduct() throws Exception{
  ResultActions resultActions;		
  ProductVo productVo1 = new ProductVo();
  List<OptionVo> optionList = new ArrayList<OptionVo>();
  List<ImageVo> imageList = new ArrayList<ImageVo>();
  
  //옵션의 경우엔 프론트에서 에이잭스처리한후 병합된값이 들어간 VO를 보내준다.
  OptionVo optionVo1 = new OptionVo(null,"검흰/260",2000,100,null);
  OptionVo optionVo2 = new OptionVo(null,"검흰/265",2000,100,null);
  OptionVo optionVo3 = new OptionVo(null,"빨노/260",2000,100,null);
  OptionVo optionVo4 = new OptionVo(null,"빨노/265",2000,100,null);
  
  optionList.add(optionVo1);
  optionList.add(optionVo2);
  optionList.add(optionVo3);
  optionList.add(optionVo4);
  
  ImageVo imageVo1 = new ImageVo(null,"201907211500.jpg","/img","y",null);
  ImageVo imageVo2 = new ImageVo(null,"201907211501.jpg","/img","n",null);
  ImageVo imageVo3 = new ImageVo(null,"201907211502.jpg","/img","n",null);
  ImageVo imageVo4 = new ImageVo(null,"201907211503.jpg","/img","n",null);
  
  imageList.add(imageVo1);
  imageList.add(imageVo2);
  imageList.add(imageVo3);
  imageList.add(imageVo4);

  //1. 상품 추가 성공 case ==================================
  productVo1.setName("아디다스 티셔츠");
  productVo1.setSimpleDescription("아디다스 제품입니다.");
  productVo1.setDescription("<div><span>아디다스 모라모라</span></div>");
  productVo1.setManufacture("영국");
  productVo1.setPrice(66000);
  productVo1.setDeliverycost(10000);
  productVo1.setDisplayStatus("y");
  productVo1.setSalesStatus("y");
  productVo1.setSpecialStatus("n");
  productVo1.setTitleStatus("n");
  productVo1.setCouponStatus("n");
  productVo1.setCategoryNo(1L);
  
  productVo1.setOptionList(optionList);
  productVo1.setImageList(imageList);
    
  resultActions =
  mockMvc
  .perform(post("/api/admin/product")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(productVo1)));
  
  
  resultActions
  .andDo(print())
  .andExpect(status().isOk())
  .andExpect(jsonPath("$.result", is("success")));
  
  //2. 상품 등록 실패 case=====================================
  //2.1 카테고리no가 유효하지 않는 값일때
  productVo1.setCategoryNo(15L);
  
  resultActions =
  mockMvc
  .perform(post("/api/admin/product")
  .contentType(MediaType.APPLICATION_JSON)
  .content(new Gson().toJson(productVo1)));
      
      
  resultActions
  .andDo(print())
  .andExpect(status().isBadRequest())
  .andExpect(jsonPath("$.result", is("fail")));
  

}	
```
