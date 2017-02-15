![spring_ecosystem](http://cdn.springtutorials.com/wp-content/uploads/2015/11/spring-ecosystem.jpg)

# Spring Boot

- Simple Spring application init
- Runs inside servlet container
- [Spring ecosystem](http://springtutorials.com/spring-ecosystem/)

## Initializer

- Web service for project generating - [http://start.spring.io/](http://start.spring.io/)
    - use full version (button)
    - default specifies gradle for eclipse, change it to any IDE
- Maven/Gradle archetypes

## Description
- `@SpringBootApplication` wraps several annotations, including `@ComponentScan`, which scans the whole package
    - or `@Configuration`

## Usage

### Application

- Base class launching the Spring context
- Initializes the framework
- TODO

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
@EnableCaching(proxyTargetClass = true)
public class Application {

    // can contain Beans
    @Bean
    public Java8TimeDialect java8TimeDialect() {
        return new Java8TimeDialect();
    }

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

# Spring components

## Controller
- `@Controller`
- Presentation layer

- Front controller choses target controller based on mapping
- Target controller creates model
- Model is traslated into view using template engine

### Description
- Annotation `@Controller`
- Annotation `@RequestMapping(...)` defines mapping
- Method return type
    - String => name of the template to be returned (should be places in the templates directory)
    - ModelAndView => model and view object

### Example

```java
@Controller // controller annotation
@RequestMapping("/messages") // mapping for requests
public class MessagesController {
    public static final String VIEW_NAME = "showMessages";
    private final ReadableLogger logger;

    @Autowired // autowired property (see dependency injection section)
    public MessagesController(ReadableLogger logger) {
        this.logger = logger;
    }

    @GetMapping // get request -> response
    public ModelAndView showMessages() { // can contain parameter specification => multiple GetMappings
        Map<String, Object> model = new HashMap<>();
        model.put("message", new Message());
        return new ModelAndView(VIEW_NAME, model);
    }

    @PostMapping // post request -> response
    public String addMessage(@Valid Message message, BindingResult bindingResult) { // TODO
        if (bindingResult.hasErrors()) {
            return VIEW_NAME;
        }

        logger.addMessage(message);
        return "redirect:/messages";
    }

    @ModelAttribute("messages") // TODO
    public List<Message> getMessages() {
        return logger.getMessages();
    }
}
```

### Parameters

#### Path variables
* It is possible to obtain path variables, such as resource id
* Use mapping -> path with curly braces
* Use `@PathVariable` annotation

```java
@RequestMapping( produces = "application/json", method = RequestMethod.PUT, path = "/{id}" )
public ResponseEntity<RespObject> setData( @PathVariable( "id" ) String id, @RequestBody Data data ) {
    // ...
}
```

#### Request param/body

* Get data from the actual request

```java
@RequestMapping( method = RequestMethod.GET)
public ResponseEntity<Data> getData(@RequestParam("regex") String regex, @RequestBody String text){
     // ...
}
```

## Service
- `@Service`
- Business layer

## Repository
- `@Repository`
- Data layer



# Spring MVC
- The presentation layer in Spring
     - It's something of an MVC inside MVC

## Elements

### Controller
- See [Spring components -> Controller](https://github.com/blahami2/CodeCamp/wiki/Spring#controller)

### ModelAndView
- TODO

## Testing

- TODO
- See testing/spring -> see resources

# Dependency injection

- Injects dependencies based on given preconditions
- Can inject automatically (based on simple component search)
- Somewhat replaces the factory pattern
- Workflow
    1. The project is scanned for components/services/etc.
    1. Such elements are saved
    1. During the second iteration, all dependencies are resolved based on the scanned elements
- Should some dependency be unclear (such as two candidates for one dependency), an exception is thrown at startup
- Spring searches for components with the following priorities
    1. XML descriptor
    1. Annotations
    1. Names (class, method)

## Elements

### Configuration

- Configuration for the given application context
- Defines dependencies etc.
- Annotation `@Congiguration`
- Often uses annotation `@ComponentScan(...)`, see [Options](#options)

### Component

- Defines component to be acknowledged by the framework
- Annotation `@Component`

## Options

- There are multiple options to define dependencies
- Following options can be combined

### Component scan on package

- Performs component scan in the given package
- All the components are scanned and acknowledged

```java
@Configuration
@ComponentScan(basePackages = "org.orgname.projectname.desiredpackagename")
public class SomeConfiguration {
}
```

### Component scan on class's package

- Performs component scan in the package of the given class

```java
@Configuration
@ComponentScan(basePackageClasses = SomeClass.class)
public class LoggerConfiguration {
}
```

### Explicit bean definition

- Bean is defined explicitly via the `@Bean` annotation
- Notice the `@PropertySource` and `@Value` stuff

```java
@Configuration
@PropertySource("app-config.properties") // automatically loads properties from given property file
public class LoggerConfiguration {

    @Bean
    public SomeClass getSomeClass(@Value("${db.file}") File file) { // automatically initializes file with the provided parameter by value - returns value of the given key from the loaded properties, notice the '${...}' notation
        return new SomeFileAcceptingClass(file);
    }
}
```

### XML-based configuration

- Configuration via XML file
- Less readable
- More complex
- Does not require recompiling when changing the configuration

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
        <property name="locations" value="classpath:app-config.properties"/>
    </bean>

    <bean id="fileLogger" class="net.javacrumbs.codecamp.common.CsvFileLogger">
        <constructor-arg value="${db.file}" />
    </bean>

    <bean id="inMemoryLogger" class="net.javacrumbs.codecamp.common.InMemoryLogger"/>

    <bean id="aggregateLogger" class="net.javacrumbs.codecamp.spring5.AggregateLogger">
        <constructor-arg>
            <list>
                <ref bean="fileLogger"/>
                <ref bean="inMemoryLogger"/>
            </list>
        </constructor-arg>
    </bean>
</beans>
```

## Usage

### Component

```java
@Component
public class SimpleFormatter implements Formatter{

    @Override
    public String format(String message){
        return message;
    }
}
```


# Template engines

## [Thymeleaf](http://www.thymeleaf.org/)
- Uses html naturally (executable without parsing)
- The whole point is to use valid, which works even without the template engine

### Example

#### Controller
```java
@GetMapping
public ModelAndView getMethod(){
    return new ModelAndView("showMessages", "messages", logger.getMessages());
}
```

#### Template
- messages.html
```html
<html xmlns:th="http:\\www.thymeleaf.org">
  <head>
    ...
  </head>
  <body>
    <span th:each="message : ${messages}">
      <p><span><span th:text="${message.severity}"> <span th:text="${message.text}"></span></p>
    </span>
  </body>
</html>
```
# Spring Security



# Tips

- Avoid Struts
- Avoid Java EE (without Spring)

# Resources

- Křečan, Lukáš. CodeCamp. 2016. Retrieved from [https://github.com/lukas-krecan/codecamp](https://github.com/lukas-krecan/codecamp)
- Křečan, Lukáš. CodeCamp. 2016. Retrieved from [https://github.com/lukas-krecan/code-camp-spring](https://github.com/lukas-krecan/code-camp-spring)
- "Spring Framework Ecosystem – Introduction To Spring Projects". Spring Tutorials Blog. N.p., 2015. Web. 20 Oct. 2016. Retrieved from [http://springtutorials.com/spring-ecosystem/](http://springtutorials.com/spring-ecosystem/)