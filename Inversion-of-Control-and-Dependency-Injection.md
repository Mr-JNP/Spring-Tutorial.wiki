## What is Inversion of Control

`Inversion of Control is a principle in software engineering by which the control of objects or portions of a program is transferred to a container or framework. It's most often used in the context of object-oriented programming.`

By contrast with traditional programming, in which our custom code makes calls to a library, IoC enables a framework to take control of the flow of a program and make calls to our custom code. To enable this, frameworks use abstractions with additional behavior built-in. **If we want to add our own behavior, we need to extend the classes of the framework or plugin our own classes.**

__The advantages of this architecture are:__

* decoupling the execution of a task from its implementation
* making it easier to switch between different implementations
* greater modularity of a program
* greater ease in testing a program by isolating a component or mocking its dependencies and allowing components to communicate through contracts

Inversion of Control can be achieved through various mechanisms such as: Strategy design pattern, Service Locator pattern, Factory pattern, and Dependency Injection (DI).

***

## What is Dependency Injection
`Dependency injection is a pattern through which to implement IoC, where the control being inverted is the setting of object's dependencies.`

The act of connecting objects with other objects, or “injecting” objects into other objects, is done by an assembler rather than by the objects themselves.

Here's how you would create an object dependency in traditional programming:

```
public class Store {
    private Item item;
  
    public Store() {
        item = new ItemImpl1();    
    }
}
```

In the example above, we need to instantiate an implementation of the Item interface within the Store class itself.

By using DI, we can rewrite the example without specifying the implementation of Item that we want:

```
public class Store {
    private Item item;
    public Store(Item item) {
        this.item = item;
    }
}
```
***
# Types of Dependency Injection
## 1. Constructor-Based

In the case of constructor-based dependency injection, the container will invoke a constructor with arguments each representing a dependency we want to set. This way, we don't have to manually instantiate the component because Spring will look at the `configuration` file and inject the required dependency for you.

You can do this by using Spring annotations or XML

Using annotations
```
@Configuration
public class ApplicationConfig {
 
    @Bean
    public Item item1() {
        return new ItemImplimentation();
    }
 
    @Bean
    public Store store() {
        return new Store(item1());
    }
}
```

Or by XML
```
<bean id="item1" class="com.example.store.ItemImplimentation" /> 
<bean id="store" class="com.example.store.Store"> 
    <constructor-arg type="ItemImplimentation" index="0" name="item" ref="item1" /> 
</bean>
```

## 2. Setter-Based

For setter-based DI, the container will call setter methods of our class, after invoking a no-argument constructor or no-argument static factory method to instantiate the bean. Let's create this configuration using annotations:

```
@Bean
public Store store() {
    Store store = new Store();
    store.setItem(item1());
    return store;
}
```
In XML
```
<bean id="store" class="org.baeldung.store.Store">
    <property name="item" ref="item1" />
</bean>
```
## 3. Field-Based
In case of Field-Based DI, we can inject the dependencies by marking them with an @Autowired annotation:

While constructing the Store object, if there's no constructor or setter method to inject the Item bean, the container will use reflection to inject Item into Store.

```
public class Store {
    @Autowired
    private Item item; 
}
```

We can also achieve this using XML configuration.

This approach might look simpler and cleaner but is not recommended to use because it has a few drawbacks such as:

This method uses reflection to inject the dependencies, which is costlier than constructor-based or setter-based injection
It's really easy to keep adding multiple dependencies using this approach. If you were using constructor injection having multiple arguments would have made us think that the class does more than one thing which can violate the Single Responsibility Principle.

***
References: [1]: https://www.baeldung.com/inversion-control-and-dependency-injection-in-spring
