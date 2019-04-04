![](http://localhost:8080/Web01/products/viewProduct/9)

상품 상세정보 페이지를 구성해보았다.

가장먼저 product 이미지를 추가하기위해 images폴더를 생성했다.

 **viewProduct.jsp**
> 		<c:set var="imageFilename"
> 			value="/resources/images/${product.name}.JPG" />
> 		<img src="<c:url value="${imageFilename}" />" alt="image"
> 			style="width: 50%" />


-> product의 상세정보를 출력하기위해 viewProduct.jsp를 구성했으며
이미지명과 상품명을 동일하게 해서 value="/resources/images/${product.name}.jpg" 으로 수정했다.
이미지 크기를 조절하기 위해 style="width: 50%" 로 변경했다.

**ProductController.java**
> @RequestMapping(value="/products/viewProduct/{productId}", method=RequestMethod.GET)
> 	public String viewProduct(@PathVariable int productId, Model model) {

> 		Product product = productService.getProductById(productId);

> 		model.addAttribute("product", product);

> 		return "viewProduct";

> 	}

-> 컨트롤러에서 사용자가 원하는 뷰를 보이기 위해 모델객체를 불러와 viewProduct.jsp에 보이게했다.
