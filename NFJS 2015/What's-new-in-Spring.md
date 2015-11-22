[**HOME**](Home) > [**NFJS 2015**](NFJS 2015) > [**What's new in Spring**](What's new in Spring)

Craig Walls @habuma @springsocial
http://github.com/habuma

##What has Spring done for me lately
He can't believe he still hears people complain that Spring requires too much XML configuration

Almost all of the big projects have realeaed new major version this week.  

Spring Initializr - need to figure out what this is...Oh, it just start.spring.io

We are going to look at Spring 4.2, Spring XD, Spring Integration Java DSL. 

You should really be on Spring 4.0 if you are not:

- Proper Servlet 3.0 support - No need for web.xml!
- Spring Boot

##Spring 4.2
###Configuration Improvements
- @Bean detected on Java 8 default methods
- @Import can now import individual components
- Annotation-based event handling (@EventListener)
- @AliasFor when defining annotations
- Can use @Order on configuration classes
- @Resource ingection can now use @Lazy

@AliasFor lets you tell spring that one value is the same as another value. Look at RequestMapping if you want an example.  They now have a path that is the same as value.  One thing to know, java doesn't know what the annotation is, so if you use reflection, it wouldn't work.  

####Application Events:

```
@Autowired
private ApplicationEventPublisher

eventPublisher.publishEvent(new HelloEvent("World"));

@Component
public class HelloEventListener {
	@EventListener
	public void handleHello(HelloEvent e) {
		System.out.println("Said hellow to " + e.getWho());
	}
}
```
You can also add conditions:

```
@EventListener(condition="#e.who == 'Andrew'")
```

There is also a `@TransactionalEventListener(phase=TransactionPhase.AFTER_COMMIT)`

If you are using Spring Boot and it's actuator, Spring Secruity will publish events like these transactional events.  

###Web Improvements
- Built in CORS support
  - @CrossOrigin - does the default open it to the world. You can put this on a method or at the class level
- JavaScript view templating built on Nashorn and Java 1.8
  - You can now invoke a javascript rendering function on the server side.  So you could invoke Handlebar/Mustache on the server
- Custom @RequestMapping annotations
  - [https://github.com/sbrannen/spring-composed](https://github.com/sbrannen/spring-composed) - some custom annotations you might want to use.  The best of these will be pulled into Spring 4.3
- Request mappings can be (un)registered at runtime
- HTTP streaming and server event support
- HandlerMethod as argument in @ExceptionHandler methods
  - Now you can tell what cause the exception
- java.util.concurrent.CompletableFuture as MVC return type
- OkHTTP integration with RestTemplate

##Spring XD
I think we should look into Spring XD for ingest and stream processing. 
Spring Flo
http://localhost:9393/admin-ui
Spring XD was the last realease of XD.  It is being renamed Spring Cloud Data Flow
http://cloud.spring.io/spring-cloud-dataflow/

