### 3.1 Override Spring Boot auto-configuration
1. All things need to do is just to write an explicit configuration.
2. e.g. the SecurityConfig overrides two methods of WebSecurityConfigurerAdaptor, HttpSecurity one is to specify the request mapping and AuthenticationManagerBuilder is to specify the authentication services.
### 3.2 
1. This list is in order of precedence. That is, any property set from a source higher in the list will override the same property set on a source lower in the list.
2. Spring Boot’s property resolver is clever enough to treat camel-cased properties as interchangeable with similarly named properties with
hyphens or underscores.
3. spring.profiles.active=[production/development] with application-production.properties and application-development.properties to make it work for dev or production environment.