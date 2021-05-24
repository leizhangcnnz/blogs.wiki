### 2.1 The new initialized spring boot project structure
1. Maven files
2. XXXApplication.java - bootstrap class and primary spring configuration class. The @SpringBootApplication annotation enables three configurations: @Configuration tells using Spring configuration, @ComponentScan enables automatic scanning, discover and register beans in the spring context, @EnableAutoConfiguration.
3. application.properties
4. test files

### 2.2 Starter dependency
1. Specifying facet-based dependency. It addresses project dependency complexity.
2. There is no need to specify versions for starter dependency, the version is determined by the version of the spring boot you are using. Use mvn dependency:tree to view the backend dependencies.
3. It's able to selectively override transitive dependency versions, exclude transitive dependency or specify dependencies for libraries that are not covered by spring boot.

### 2.3 Using automatic configuration
1. Spring Boot auto-configuration is a runtime (more accurately, application startup-time) process that considers several factors to decide what Spring configuration should and should not be applied.
2. Implement Condition interface and override its matches() method to customize conditional Spring configuration. Suported from Spring 4.0
3. As it directly pertains to the example in this chapter, the following configuration desisions are made by the conditions in auto-configuration:

   3.1 H2 is in classpath, so an embeded database bean (java.sql.Datasource) will be created. Hibernate(the implementation of JPA) uses this bean to access database.

   3.2 Hibernate Entity Manager (transitively via Spring Data JPA) is in classpath, so auto-configuration will configure beans, like LocalContainerEntityManagerFactoryBean and JpaVendorAdapter, to support Hibernate.

   3.3 Spring Data JPA is in classpath, repository implementations from repository interface will be automatically created.

   3.4 Thymeleaf is in classpath, so a Thymeleaf template resover, template engine and view resolver will be created. Template resolver is used to resolve /template relative to the root of classpath.

   3.5 Spring MVC is in classpath, so the Spring dispatcherServlet will be configured and Spring MVC will be enabled.

   3.6 Spring MVC Web is in classpath, so a resource handler will be registered to server resource from /static relative to the root of the classpath.

   3.7 Tomcat is in classpath, so a tomcat will be launched and listen port on 8080(or server.port in application.properties)



