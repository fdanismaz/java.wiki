Source Folder: /java/jpa-specification

Tech Stack:
* spring-boot
* spring-mvc
* spring-data
* hibernate
* postgresql
* hibernate-c3p0
* mapstruct (for model conversion)
* log4j2 (slf4j impl)
* project lombok

This is a ready-to-use Maven Java project template with the libraries listed above. 

### Problems Solved
* ORM with hibernate
* Logging with Slf4j with Log4J2
* Monitoring entities with Spring Data and AuditorAware (@CreatedBy, @CreatedDate, @LastModifiedBy, @LastModifiedDate)
* Connection pooling C3P0
* Model mapping (without reflection) with MapStruct
* Passing LocalDate & LocalDateTime from Client to an endpoint (jackson-datatype-jsr310.jar needed for this)
* Using JPA specification API instead of writing Query