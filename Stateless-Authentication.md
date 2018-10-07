Source Folder: [stateless-auth](https://github.com/fdanismaz/java/tree/master/stateless-auth)

Tech Stack:

* spring-boot
* spring-mvc
* spring-data
* spring-security
* spring-session
* hibernate & hibernate metamodel generator
* postgresql
* hibernate-c3p0
* mapstruct (for model transformation)
* log4j2 (slf4j impl)
* project lombok
* JWT
* spring-cloud-zuul
* redis

This is a ready-to-use Maven Java project template with the libraries listed above.

# 1. Simple Authentication with Plain Spring Security
In this section, we will prevent unauthenticated access to protected resources with Spring Security. We will write an authentication provider which validates credentials via querying the relational database using ORM.

Source Folder: [simple-auth](https://github.com/fdanismaz/java/tree/master/stateless-auth/simple-auth-service)

## Implementation Steps
* The first thing we will do is to create a Spring Boot application with a simple controller and test it without any security considerations.

```
<dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Optional, add if you want to use Lombok -->
<dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
</dependency>
```

* Provide the application entry point
```
@Slf4j
@SpringBootApplication
public class App {

    public static void main(String[] args) {
        SpringApplication.run(App.class);
        log.info("Application started...");
    }
}
```

* Create a sample DTO class
```
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Customer {

    private String id;
    private String name;
    private String company;
    private LocalDate birthdate;
}
```

* Create a sample REST Controller
```
@RestController
@RequestMapping("/customer")
public class CustomerController {

    @GetMapping
    public List<Customer> list() {
        Customer c1 = Customer.builder()
                .id("1").name("john doe").company("acme").birthdate(LocalDate.now().minusYears(28)).build();
        Customer c2 = Customer.builder()
                .id("2").name("jane doe").company("acme").birthdate(LocalDate.now().minusYears(24)).build();
        List<Customer> result = new ArrayList<>();
        result.add(c1);
        result.add(c2);
        return result;
    }
}
```

Now you can run your application and test it. You can use your browser, or any REST client like POSTMAN.

When you call
http://localhost:8080/customer

# 2. Bringing Spring Session into Play
In this section, we will use Spring Session backed by Redis instead of HttpSession so that the session will still be alive even if the application crashes (until session timeout). 


# 3. Stateless Authentication with JWT