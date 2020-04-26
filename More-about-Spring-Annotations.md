# Overview
I have written about `@Autowired` annotation on the last page. Therefore, I am going to introduce to you other core annotations offered by Spring framework.

# Core Spring Framework Annotations

## @Required
This annotation is applied to bean setter methods. Consider a scenario where you need to enforce a required property. The `@Required` annotation indicates that the affected bean must be populated at configuration time with the required property. Otherwise, an exception of type `BeanInitializationException` is thrown.

```
public class Student {
   private String name;

   @Required
   public void setName(String name) {
      this.name = name;
   }
   public String getName() {
      return name;
   }
}
```

## @Qualifier
This annotation is used alongside with `@Autowired` annotation. `Qualifier` is used to avoid confusion when there are multiple implementations of bean with the same type. This annotation allows you to have more control when performing dependency injection

Consider an example where an interface **BeanInterface** is implemented by two beans `BeanB1` and `BeanB2`.
```
@Component
public class BeanB1 implements BeanInterface {
  //
}

@Component
public class BeanB2 implements BeanInterface {
  //
}
```

Now if `BeanA` autowires this interface, Spring will not know which one of the two implementations to inject.
One solution to this problem is the use of the `@Qualifier` annotation.

```
@Component
public class BeanA {
  @Autowired
  @Qualifier("beanB2")
  private BeanInterface dependency;
  ...
}
```

## @Bean
This annotation is used at the method level. `@Bean` annotation works with `@Configuration` to create Spring beans. As mentioned earlier, `@Configuration` will have methods to instantiate and configure dependencies. Such methods will be annotated with `@Bean`. The method annotated with this annotation works as bean ID and it creates and returns the actual bean.

```
@Bean
public Meme meme(){
    return new CoffinDance();
}
```

## @Configuration
This annotation is used on classes which define beans. `@Configuration` is an analog for XML configuration file – it is configuration using Java class. Java class annotated with `@Configuration` is a configuration by itself and will have methods to instantiate and configure the dependencies.

You can think of the class having this annotation to be the same as `ApplicationContext.xml` file.

```
@Configuration
public class DataConfig{ 
  @Bean
  public DataSource source(){
    DataSource source = new OracleDataSource();
    source.setURL();
    source.setUser();
    return source;
  }
  @Bean
  public PlatformTransactionManager manager(){
    PlatformTransactionManager manager = new BasicDataSourceTransactionManager();
    manager.setDataSource(source());
    return manager;
  }
}
```
## @Component
This annotation is used on classes to indicate a Spring component. The `@Component` annotation marks the Java class as a bean or say component so that the component-scanning mechanism of Spring can add into the application context.

```
@Component
public class DataItem implements Item {
    //
}
```

You can also define the name of the component which you can refer to later on.

The component without an explicit name definition will have the same name as the class name (DataItem >> dataItem)
```
@Component(betterItem)
public class Food implements Item {
    //
}
```

## @ComponentScan
This annotation is used with `@Configuration` annotation to allow Spring to know the packages to scan for annotated components. `@ComponentScan` is also used to specify base packages using `basePackageClasses` or `basePackage` attributes to scan. If specific packages are not defined, scanning will occur from the package of the class that declares this annotation.

This annotation will tell Spring to scan the package and add components found to the application context.

```
@Configuration
@ComponentScan(basePackages = { "com.example.*" })
public class JavaConfig {

    @Bean
    public Item item1(){
        return new FoodItem();
    }

    @Bean
    public Item item2(){
        return new DateItem();
    }
}
```

## @Value
This annotation is used at the field, constructor parameter, and method parameter level. The `@Value` annotation indicates a default value expression for the field or parameter to initialize the property with. As the `@Autowired` annotation tells Spring to inject object into another when it loads your application context, you can also use `@Value` annotation to inject values from a property file into a bean’s attribute. It supports both #{...} and ${...} placeholders.

This annotation is used alongside with `@PropertySource` (see the example)
```
@Configuration
@ComponentScan(basePackages = { "com.example.*" })
@PropertySource("classpath:user.properties")
public class CoffinDance {

    private String name;

    @Autowired
    public void setName(@Value("${meme1.name}") String name){
        this.name = name;
    }
}
```
And `meme.properties` file
```
meme1.name=CoffinDance
```

## Conclusion
Annotations provide us tremendous capabilities in how we configure the behaviors of the Spring Framework.

There are still many more annotations that I have talked about, but I will cover them later on in this tutorial.

References: <br> [1]: https://springframework.guru/spring-framework-annotations/ <br> [2]: https://www.tutorialspoint.com/spring/spring_required_annotation.htm