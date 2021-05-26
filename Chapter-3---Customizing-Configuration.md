### 3.1 Override Spring Boot auto-configuration
1. All things need to do is just to write an explicit configuration.
2. e.g. the SecurityConfig overrides two methods of WebSecurityConfigurerAdaptor, HttpSecurity one is to specify the request mapping and AuthenticationManagerBuilder is to specify the authentication services.
