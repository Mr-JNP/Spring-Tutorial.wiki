#  Overview
Spring introduces a style of dependency injection using `@Autowired` annotation. This annotation allows Spring to resolve and inject collaborating beans into your bean.

# Why annotations?
Prior to annotations, the behavior of the Spring Framework was largely controlled through XML configuration. Today, the use of annotations provide us tremendous capabilities in how we configure the behaviors of the Spring Framework.

# Enabling @Autowired
If you are using Java-based configuration in your application you can enable annotation-driven injection by using AnnotationConfigApplicationContext to load your spring configuration as below:

```
@Configuration
@ComponentScan(basePackages = { "com.example.*" })
public class JavaConfig {
```

As an alternative, in Spring XML, it can be enabled by declaring it in Spring XML files like so:

 `<context:annotation-config/>`

# Using @Autowired