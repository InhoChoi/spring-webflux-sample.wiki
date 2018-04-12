# Reactive Spring Web
`spring-web` 모듈은 love level infra와 http 추상화를 제공한다. 공개된(public) api는 모두 Reactive Streams Reactor로 구현이 되었다. Sever Support는 2가지 층(layer) 구성되어 있다.
- HttpHandler - server adapter, Reactive Streams backpressure와 함께 HTTP Request 처리
- WebHandler API - 상위 레벨, filter chain processing

## HttpHandler
[HttpClient](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/http/server/reactive/HttpHandler.html)
- Interface, 다른 서버 (Netty, Undertow, Tomcat, Jetty 등)의 서버를 지원하기 위한 하나의 접근지점(contact)
- Spring Frameowork의 개발 철학가 비슷, 인터페이스 위주의 객체지향적 개발
- Netty, Undertow, Tomcat 등 뭐를 쓰든 HttpHandler 인터페이스를 구현하면 같은 동작을 할수 있게 구현이 되어 있음 (adapter 패턴)

Reactive Netty:
```java
HttpHandler handler = ...
ReactorHttpHandlerAdapter adapter = new ReactorHttpHandlerAdapter(handler);
HttpServer.create(host, port).newHandler(adapter).block();
```

Undertow
```java
HttpHandler handler = ...
UndertowHttpHandlerAdapter adapter = new UndertowHttpHandlerAdapter(handler);
Undertow server = Undertow.builder().addHttpListener(port, host).setHandler(adapter).build();
server.start();
```

## WebHandler API
- 요청(Request)을 처리하기 위한 web API
- [WebExceptionHandler](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/web/server/WebExceptionHandler.html), [WebFilter](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/web/server/WebFilter.html), [WebHandler](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/web/server/WebHandler.html)
- WebHttpHandlerBuilder를 통해 chain을 조립을 할수 있다.

### Form Data / Mutipart Data
- ServerWebExchange 객체를 통해 form data, multipart data를 접근을 할수 있따.
```
Mono<MultiValueMap<String, String>> getFormData();
```
```
Mono<MultiValueMap<String, Part>> getMultipartData();
```


## Message Codes
- Spring Web module
  - [HttpMessageReader](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/http/codec/HttpMessageReader.html), [HttpMessageWriter](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/http/codec/HttpMessageWriter.html)
- Spring core
  - [Encoder](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/core/codec/Encoder.html), [Decoder](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/core/codec/Decoder.html)
  - Spring core에서는 byte[], ByteBuffer, DataBuffer[] 등의 Encoder와 Decoder는 미리 구현이 되어 있다.
- Configure Interface : ServerCodecConfigurer, ClientCodecConfigurer 


### Jackson
- JSON
Publisher가 아래 같은 경우인 경우에는 Json으로 변경이 된다.
- Publisher가 Mono인 경우
- media type이 application/stream+json 이거나 application/stream_x-jackson-smile 인경우
- Flux#collectoToList()을 이용하여 리스트를 모으고 배열을 리턴하는 경우
  - Publihser의 데이터가 유한한 경우일것이라고 생각이 됨.
- 참고 : Json 인경우에는 결국 String 타입으로 변경이 되는데 low level로는 CharSeuqenceEncoder를 사용한다.
- 참고 : Flux<String>인데 Json array으로 리턴을 하고 싶으면 Flux#collectoList()의 메서드를 사용해서 Mono<List<string>>으로 리턴해야 된다.

### Http Streamming
- Flux
- media-type : "text/event-stream", "application/stream+json"
- 위에 Jackson 경우의 array list의 수가 유한한 경우지만 stream인 경우에는 무한인 경우

## Filters
- WebHandler Api로서 interception-style before and after logic
- [WebFluxConfig](https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html#webflux-config)에서 등록할수 있다.
- @Order를 사용해서 순서를 정할수가 있다.

### Forawded Headers
- ForwardedHeaderFilter
- "X-Forwarded-Host", "X-Forwarded-Port", and "X-Forwarded-Proto"
- [Proxy(프락시) 환경에서 client IP 를 얻기 위한 X-Forwarded-For(XFF) http header](https://www.lesstif.com/pages/viewpage.action?pageId=20775886)

### CORS
- CorsFilter
- [HTTP 접근 제어](https://developer.mozilla.org/ko/docs/Web/HTTP/Access_control_CORS)

## Exception
- WebHandler API
- WebExceptionHandler
- Webflux Config을 통해 등록을 할수 있다.
- @Order를 통해 순서를 정할수가 있다.
- ResponseStatusExceptionHandler
- WebFluxResponseStatusExceptionHandler