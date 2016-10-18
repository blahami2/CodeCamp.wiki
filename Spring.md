# Spring Boot

- Simple Spring application init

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

### Controller

- TODO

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

    @GetMapping // get request
    public ModelAndView showMessages() {
        Map<String, Object> model = new HashMap<>();
        model.put("message", new Message());
        return new ModelAndView(VIEW_NAME, model);
    }

    @PostMapping // post request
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

# Dependency injection

- Injects dependencies based on given preconditions
- Can inject automatically (based on simple component search)
- Somewhat replaces the factory pattern

## Elements

### Configuration

- Configuration for the given application context
- Defines dependencies etc.
- Annotation `@Congiguration`
- Often uses annotation `@ComponentScan(...)`, see [Option](#Options)

### Component

- Defines component to be acknowledged by the framework
- Annotation `@Component`

## Options

- There are multiple options to define dependencies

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

# Spring MVC

# Resources

- Křečan, Lukáš. CodeCamp. 2016. Retrieved from (https://github.com/lukas-krecan/codecamp)[https://github.com/lukas-krecan/codecamp]