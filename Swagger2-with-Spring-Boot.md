# Problems Solved
* REST API documentation.

# Swagger Configuration in a Spring Boot App
## Adding Dependencies
```
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger2</artifactId>
    <version>${springfox-swagger2.version}</version>
</dependency>

<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger-ui</artifactId>
    <version>${springfox-swagger2.version}</version>
</dependency>
```

## Docket Bean Configuration
```
@Bean
public Docket producApi() {
    Docket productApi = new Docket(DocumentationType.SWAGGER_2)
				.select()
				.apis(RequestHandlerSelectors.basePackage(this.swaggerDocumentationBase))
				.paths(regex(this.swaggerApiBase))
				.build();

    if (this.swaggerApiInfoEnabled) {
        productApi = productApi.apiInfo(this.metaInfo());
    }

    return productApi;
}

@Bean
public ApiInfo metaInfo() {
    return new ApiInfo(
        this.title,
	this.description,
	this.version,
	this.termsOfServiceUrl,
	new Contact(this.contactName, this.contactUrl, this.contactEmail),
            this.licenseName,
            this.licenseUrl, Collections.emptyList());
}
```

```
swagger.doc.base=com.myapp.myapi
swagger.api.base=/.*
swagger.api.info.enabled=false
swagger.api.info.title=...
swagger.api.info.description"=...
swagger.api.info.version=...
swagger.api.info.terms_of_service_url=...
swagger.api.info.contact.name=...
swagger.api.info.contact.url=...
swagger.api.info.contact.email=...
swagger.api.info.license.name=...
swagger.api.info.license.url=...
```

