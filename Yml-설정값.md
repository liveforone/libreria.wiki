# yml(데이터 직렬화 양식) 설정값 
## multipart
```
multipart:
    max-request-size: 50MB
    max-file-size: 10MB
    location: c:\Temp\upload
```
* 기본적으로 스프링 프레임워크는 1MB로 파일의 크기(max-file-size)가 설정되어있다.
* 파일은 다양한 크기가 있다. 이상태로 쓰게되면 500에러가 발생할 수 있다.
* 또한 max-request-size는 서버로 전송되는 모든 파일의 크기인데 이것은 10MB가 디폴트이다.
* 아래는 예외처리 코드이다.
```
@ExceptionHandler(MultipartException.class)
    @ResponseStatus(value = HttpStatus.PAYLOAD_TOO_LARGE)
    public RestErrorResult handleMultipartExceptionPayloadTooLarge(Exception e) {
        e.printStackTrace();
        return RestErrorResult.builder()
                .code("413")
                .message(e.getMessage())
                .build();
}
```

## ddl
* ddl에 관한 설명은 생략한다.
* 서버 구동시 drop table 후 create table 한다.
* 운영서버는 당연히 사용하면 안되고 none으로 둔다.
```
jpa:
    hibernate:
      ddl-auto: create
```

## format_sql & batch
* HIBERNATE가 날리는 쿼리를 보여준다.
* batch는 지연로딩객체를 한번에 쿼리를 날려주는 것이다.
* 저 사이즈 만큼 모아두었다가 한번에 날린다.
* 보통 100건을 추천한다.
```
properties:
    hibernate:
      format_sql: true
        default_batch_fetch_size: 100
```

## 세션
* tracking-modes 를 쿠키로 하고
* 세션 타임아웃을 30분으로 설정함.
```
server:
  servlet:
    session:
      tracking-modes: cookie
      timeout: 30m
```