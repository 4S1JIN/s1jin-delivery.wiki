### @WithMockUser 와 @WithCustomMockUser
@WithMockUser 어노테이션은 Controller 테스트 시에 Spring Security에 설정한 인증 정보를 제공해 주는 역할을 한다.

사용자 인증 정보를 담은 Authentication을 UsernamePasswordAuthenticationToken으로 넣어주고, Principal은 User 객체에 넣어 SecurityContext에 보관해 준다.

하지만 우리 프로젝트에서는 CustomPrincipal을 사용했기 때문에 @WithMockUser도 커스텀을 해줘야했다.

### @WithCustomMockUser 생성
먼저 test 패키지 안 global/annotation 패키지를 만들어주고 WithCustomMockUser 파일을 만들어줬다.

```
@Retention(RetentionPolicy.RUNTIME)
@WithSecurityContext(factory = WithCustomMockUserSecurityContextFactory.class)
public @interface WithCustomMockUser {

    long id() default 1L;

    String username() default "username";

}
```

아래와 같이 CustomPrincipal에는 멤버의 id와 username이 들어있기 때문에 WithCustomMockUser에도 넣어주었다.

```
@RequiredArgsConstructor
public class CustomPrincipal implements Principal {

    @Getter
    private final Long id;

    private final String username;

    @Override
    public String getName() {
        return username;
    }

}
```

다음으로 WithCustomMockUserSecurityContextFactory 클래스 파일을 만들어준다.
```
public class WithCustomMockUserSecurityContextFactory implements WithSecurityContextFactory<WithCustomMockUser> {

    @Override
    public SecurityContext createSecurityContext(WithCustomMockUser member) {
        SecurityContext context = SecurityContextHolder.createEmptyContext();
        CustomPrincipal principal = new CustomPrincipal(member.id(), member.username());
        Authentication authentication = new TestingAuthenticationToken(principal, "", "CUSTOMER");
        context.setAuthentication(authentication);
        return context;
    }
}
```
WithSecurityContextFactory는 Spring Security 테스트에서 커스텀 사용자 인증 정보를 생성하는 데 사용된다. 

이렇게 하면 @WithCustomMockUser를 기반으로 테스트 시 사용자 인증 정보를 설정할 수 있게 된다.


### @WithCustomUser 적용
![](https://velog.velcdn.com/images/ss0ming/post/42967a60-b8e1-442d-ab82-f81d69ecee86/image.png)

컨트롤러 테스트에 @WithCustomMockUser를 붙여주면 끝이다.

### 요청 파라미터가 있는 테스트코드 작성
![](https://velog.velcdn.com/images/ss0ming/post/c1eeb012-ca89-4de2-83a5-292ba02eaffb/image.png)

가게 목록 조회 API로 Get요청이고 요청파라미터가 있다.
이를 테스트하기 위한 테스트 코드를 작성하면 아래와 같다.

@Nested 는 중첩된 테스트 클래스를 만들 수 있다.
이를 사용하는 이유는 테스트 그룹을 설정할 수 있고 일부 테스트에서 반복되는 설정을 묶어 코드의 가독성을 높일 수 있다.

when & then에서 보이는 param()은 요청파라미터를 넣어줄 수 있다.

```
	@Nested
    @DisplayName("가게 목록 조회")
    class 가게_목록_조회 {

        @Test
        @DisplayName("성공")
        void 성공() throws Exception {
            // given
            ShopResponseDto responseDto = getShopListResDto();
            PageResponseDto<ShopResponseDto> pageResponseDto = new PageResponseDto<>(List.of(responseDto), 1);

            given(shopService.getShopList(any())).willReturn(pageResponseDto);

            // when & then
            ResultActions actions = mockMvc.perform(get("/api/shops")
                .param("page", "1")
                .param("size", "10"));

            actions.andExpect(status().isOk())
                .andExpect(jsonPath("$.result[0].name").value("00피자"))
                .andExpect(jsonPath("$.totalElements").value(1));
        }

        private ShopResponseDto getShopListResDto() {
            return ShopResponseDto.builder()
                .id(shopId.toString())
                .name("00피자")
                .description("맛있는 피자")
                .tel("010-1234-5678")
                .address("서울시 강남구")
                .detailAddress("2층")
                .images(List.of("image1.jpg", "image2.jpg"))
                .build();
        }
    }
```

### multipart를 요청하는 테스트코드 작성
![](https://velog.velcdn.com/images/ss0ming/post/85e87f96-a8a1-41f7-8b9e-5fec7d284ecb/image.png)

```
	@Nested
    @DisplayName("가게 등록")
    class 가게_등록 {

        @Test
        @DisplayName("성공")
        void 성공() throws Exception {
            // given
            CreateShopRequestDto requestDto = getCreateShopRequestDto();

            MockMultipartFile requestDtoFile = new MockMultipartFile(
                "createShopRequestDto",
                null,
                MediaType.APPLICATION_JSON_VALUE,
                objectMapper.writeValueAsString(requestDto).getBytes()
            );
            MockMultipartFile imageFile = new MockMultipartFile(
                "images",
                "image.jpg",
                "image/jpeg",
                "dummy image content".getBytes()
            );

            // when & then
            ResultActions actions = mockMvc.perform(multipart("/api/shops")
                    .file(requestDtoFile)
                    .file(imageFile)
                    .with(csrf().asHeader())
                    .accept(MediaType.APPLICATION_JSON)
                    .contentType(MediaType.MULTIPART_FORM_DATA)
                );

            actions
                .andExpect(status().isOk())
                .andExpect(content().string(""));

            then(shopService).should().registerShop(any(), any(), any());
        }

        private CreateShopRequestDto getCreateShopRequestDto() {
            return CreateShopRequestDto.builder()
                .name("00피자")
                .description("맛있는 피자")
                .tel("010-1234-5678")
                .address("서울시 강남구")
                .detailAddress("2층")
                .category("피자")
                .build();
        }
    }
```

처음에 HttpStatus가 200으로 예상되는데 403이 뜨는 이슈가 발생했었다.
`.with(csrf().asHeader())` 를 포함시켜주니 test 성공이 잘 나왔다.

### test 결과
![](https://velog.velcdn.com/images/ss0ming/post/7710ba7c-9578-4025-9404-bf4c29d25e11/image.png)
