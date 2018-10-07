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


# 2. Bringing Spring Session into Play
In this section, we will use Spring Session backed by Redis instead of HttpSession so that the session will still be alive even if the application crashes (until session timeout). 


# 3. Stateless Authentication with JWT