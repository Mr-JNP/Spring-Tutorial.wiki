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
}
```

As an alternative, in Spring XML, it can be enabled by declaring it in Spring XML files like so:

 `<context:annotation-config/>`

# Using @Autowired
Wiring allows the Spring container to automatically resolve dependencies between collaborating beans by inspecting the beans that have been defined.

Once annotation injection is enabled, autowiring can be used on properties, setters, and constructors.

Noted that we only `@Autowired` the component that we implemented in the project. In another word, we do not @Autowired `int` `double` `String` etc.

## 1. @Autowired on Properties
The annotation can be used directly on properties, therefore eliminating the need for getters and setters (This is a very poor practice though!):
```
@Component("item1")
public class Item {
 
    public Item getItem(){
        return "Mashed Potato";    
    }
}
```
```
@Component
public class Store {
 
    @Autowired
    private Item item;
 
}
```

If there's more than one bean of the same type, we can use the `@Qualifier` annotation to reference a bean by name:

```
@Component
public class Store {
     
    @Autowired
    @Qualifier("item1")
    private Item item;
}
```
## 2. @Autowired on Setters
The `@Autowired` annotation can be used on setter methods. In the below example, when the annotation is used on the setter method, the setter method is called with the instance of Item when Store object is instantiated:

```
@Component
public class Store {
     
    private Item item;
    
    @Autowired
    public void setItem(Item item){
        this.item = item;
    }
}
```

## 3. @Autowired on Constructors
The `@Autowired` annotation can also be used on constructors. In the below example, when the annotation is used on a constructor, an instance of Item is injected as an argument to the constructor when Store is created:
```
@Component
public class Store {
     
    private Item item;
    
    @Autowired
    public Store(Item item){
        this.item = item;
    }
}
```

## Note:
Any type of `@Autowired` aside from autowiring on the field works fine. Just be consistent with your `@Autowired` implementation

References: <br>[1]: https://www.baeldung.com/spring-autowire <br>[2]: https://springframework.guru/spring-framework-annotations/