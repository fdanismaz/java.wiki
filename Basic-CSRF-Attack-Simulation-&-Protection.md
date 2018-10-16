Source Folder: [jpa-specification](https://github.com/fdanismaz/java/tree/master/jpa-specification)

Tech Stack:
* spring-boot
* spring-mvc
* spring-security

## Problems Solved
* CSRF Protection with Spring Security

## Outline
Suppose that you have an application with protected resources, meaning that you want to prevent unauthorized access to it. So, you have decided to use Spring Security and configured it to protect your resources. Still, you're vulnerable to CSRF attacks. Here we'll see how with a working example.

1. Create an application with Spring Boot - The actual app
2. Protect the resource against unauthorized access
3. Create another application with Spring Boot - The attacker app
4. Simulate a CSRF attack

## Scenario
1. The attacker app has a link to the actual app's protected resource
2. The user opens the actual app and logs in to the system.
3. The user opens the attacker app (using the same browser) and clicks the tricky link (at this step as he/she is not aware what request being sent in the background)

In this scenario the operation in the actual app will be executed because:
* Your actual application will think that you have intentionally make that request
* Your actual application will not ask for username and password because you are already authenticated

## The Actual App
Dependencies:
```
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>        
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-thymeleaf</artifactId>
    </dependency>
</dependencies>
```

Security Config
```
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    public AuthenticationProvider authenticationProvider() {
        return new SampleAuthenticationProvider();
    }

    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.authenticationProvider(this.authenticationProvider());
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
                .anyRequest().authenticated()
                .and()
                .httpBasic();

        http.csrf().disable(); // For demonstrating purposes
    }
}
```

Sample authentication provider
```
public class SampleAuthenticationProvider implements AuthenticationProvider {
    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        String username = authentication.getName();
        String password = authentication.getCredentials().toString();

        if (this.validateCredentials(username, password)) {
            return new UsernamePasswordAuthenticationToken(username, password, new ArrayList<>());
        }

        return null;
    }

    private boolean validateCredentials(String username, String password) {
        return username.equals("johndoe") && password.equals("password");
    }

    @Override
    public boolean supports(Class<?> authentication) {
        return authentication.equals(UsernamePasswordAuthenticationToken.class);
    }
}
```

Protected Resource:
```
@Controller
@RequestMapping("/account")
public class AccountController {

    @GetMapping
    public String transferMoney() {
        return "account";
    }

    @PostMapping("/transfer")
    public String transfer() {
        return "success";
    }
}
```

application.yml
```
server:
  port: 9090
```

The entry point:
```
@SpringBootApplication
public class App {

    public static void main(String[] args) {
        SpringApplication.run(App.class);
    }
}
```

The account.html
```
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org" lang="en">
<head>
    <meta charset="UTF-8">
    <title>Actual Application</title>
</head>
<body>

    <form action="/account/transfer" method="post">
        <input type="submit" value="Transfer Money">
    </form>

</body>
</html>
```

By default, csrf protection is enabled in Spring Security but we've closed it for demonstration purposes. 


## The Attacker App
Dependencies
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

The Tricky Page Resource
```
@Controller
@RequestMapping("/home")
public class HomeController {

    @GetMapping("/index")
    public String index() {
        return "index";
    }
}
```

The Tricky Page
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Attacker Application</title>
</head>
<body>
    <form action="http://localhost:9090/account/transfer" method="post">
        <input type="submit" value="Tricky Button">
    </form>
</body>
</html>
```

application.yml
```
server:
  port: 9095
```

The entry point:
```
@SpringBootApplication
public class App {

    public static void main(String[] args) {
        SpringApplication.run(App.class);
    }
}
```

## Test Steps
1. Run the actual app
2. Try to go to the protected resource. The browser will ask you for your username and password. Go ahead and login to the system.
3. Run the attacker app
4. Open the attacker app's homepage. 
5. Click on the Tricky button

You'll see that the attacker app will successfully make a POST request to a protected resource in your actual app.

## How To Prevent CSRF Attacks
To enable CSRF protection:
1. Delete the line that disables csrf in the SecurityConfig class of the actual application.
2. Change the account.html file in the actual application
```
<form action="/account/transfer" method="post">
    <input type="submit" value="Transfer Money">
</form>
```
into 
```
<form th:action="@{/account/transfer}" method="post">
    <input type="submit" value="Transfer Money">
</form>
```
Now, restart your applications and execute the same test scenario again. You will see that you will be able to use your actual application successfully but this time you will get an error when you click on the Tricky button.

### But, what is the difference?
Open your actual application and inspect the account.html in the browser. You should see an hidden element like below in the `<form>` element:
```
<input type="hidden" name="_csrf" value="c621d314-e95f-4955-b4cb-355a00bc4464">
```
Definitely, we didn't put any HTML code like this into our account.html. This is done during the server side rendering operation. There is no way, that the attacker app can know this UUID and can make a successful request to the actual application. 
