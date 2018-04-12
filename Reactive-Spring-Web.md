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
  - webclient를 사용할때의 client 에서 사용되는 인터페이스
  - Configure Inteface: ClientCodecConfigurer 
- Spring core
  - [Encoder](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/core/codec/Encoder.html), [Decoder](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/core/codec/Decoder.html)
  - Service Side에서 사용되는 인터페이스
  -  Configure Interface : ServerCodecConfigurer

