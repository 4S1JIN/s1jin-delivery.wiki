

페이지네이션을 구현할 때, `page`와 `size` 값을 받아오는 경우가 많다.
이때, `size` 값을 10, 20, 30만 허용하고, 그 외의 값이 들어오면 기본값인 10으로 설정하려면 어떻게 하면 될까?

처음에는 `PageRequestDto`에서 `page`, `size`, `order` 값을 관리하고, DTO가 생성될 때 검증하는 방식으로 구현했다.
하지만 이 방법은 검증 로직이 DTO 내부에 숨겨져 있어 코드만 봤을 때 한눈에 파악하기 어렵다는 단점이 있다.

그래서 **Argument Resolver**를 사용하여 검증을 담당하도록 수정했다.
이제 `size` 값은 요청이 들어오는 시점에서 바로 필터링되며 컨트롤러에서는 검증 로직 없이 깨끗한 코드를 유지할 수 있다. 

### 수정 전
```java
@Getter
public class PageRequestDto {

    private final int page;

    private final int size;

    private final String order;

    @Builder
    private PageRequestDto(int page, int size, String order) {
        this.page = page;
        this.size = validateSize(size);
        this.order = order;
    }

    public static PageRequestDto of(int page, int size, String order) {
        return PageRequestDto.builder()
                .page(page)
                .size(size)
                .order(order)
                .build();
    }

    public static PageRequestDto of(int page, int size) {
        return PageRequestDto.builder()
                .page(page)
                .size(size)
                .build();
    }

    public long getFirstIndex() {
        return (long) this.page * this.size;
    }

    private int validateSize(int size) {
        if (size == 10 || size == 30 || size == 50) {
            return size;
        }
        return 10;
    }
}
```

위처럼 PageRequestDto가 생성될 때 검증하는 방식을 사용하였다.
정상 동작은 하지만 Dto 내부에 있어 컨트롤러에서는 이를 확인하기 어려운 문제가 있다.

### Argument Resolver 구현

1. 먼저, `@PageSize`라는 커스텀 어노테이션을 만든다.
	
	```java
      @Target(ElementType.PARAMETER)
      @Retention(RetentionPolicy.RUNTIME)
      public @interface PageSize {
      }
	```
    이 어노테이션이 붙은 파라미터만 Argument Resovler가 처리하도록 만든다.

2. Argument Resolver 구현한다.
	```java
      @Component
      public class PageSizeArgumentResolver implements HandlerMethodArgumentResolver {

        private static final List<Integer> ALLOWED_PAGE_SIZES = List.of(10, 20, 30);
        private static final int DEFAULT_SIZE = 10;

        @Override
        public boolean supportsParameter(MethodParameter parameter) {
            return parameter.hasParameterAnnotation(PageSize.class) &&
                    parameter.getParameterType().equals(int.class);
        }

        @Override
        public Object resolveArgument(MethodParameter parameter,
                                      ModelAndViewContainer mavContainer,
                                      NativeWebRequest webRequest,
                                      WebDataBinderFactory binderFactory) {
            String paramValue = webRequest.getParameter("size");

            if (paramValue == null) {
                return DEFAULT_SIZE;
            }

            int page = Integer.parseInt(paramValue);
            return ALLOWED_PAGE_SIZES.contains(page) ? page : 10;
        }
 	 }
	```

    `supportsParameter()`는 @PageSize 어노테이션이 붙은 int 타입 파라미터만 처리한다.
    `resolveArgument()`는 요청에서 "size" 값을 가져오고 이를 10, 20, 30만 허용하며 그 외 값은 10으로 변환하도록 한다.
    
3. Spring MVC에 등록한다.
  ```java
    @Configuration
    public class WebConfig implements WebMvcConfigurer {
        private final PageSizeArgumentResolver pageSizeArgumentResolver;

        public WebConfig(PageSizeArgumentResolver pageSizeArgumentResolver) {
            this.pageSizeArgumentResolver = pageSizeArgumentResolver;
        }

        @Override
        public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
            resolvers.add(pageSizeArgumentResolver);
        }
    }
  ```
마지막으로 Argument Resolver를 사용하기 위해 Spring에 등록하면 된다.
`WebMvcConfigurer`를 구현해 등록하면 된다.


### 컨트롤러에서 사용한 모습
![](https://velog.velcdn.com/images/ss0ming/post/a4b38df7-a824-4201-8b56-4861b9b77404/image.png)

postman으로 테스트한 결과 정상 동작한다.
아래는 각각 size 값을 1, 50, 10, 30을 주었고 코드에서 size값을 확인해보았다.
![](https://velog.velcdn.com/images/ss0ming/post/6ad42464-079d-4d0b-ad81-b36dffd7deee/image.png)