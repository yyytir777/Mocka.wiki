## The Architecture of Spring Module

This page describe the Architecture of `Mocka` Spring.

First, the following diagram illustrates the internal structure and relationships between key components, such as `SpringGeneratorFactory`, `ORMCreator`, `EntityInstanceCreator`, and so on.

<p align="center">
    <img src="https://github.com/yyytir777/Mocka/wiki/images/mocka%20spring%20architecture.png" width="700"/>
</p>

In this architecture:
- **Dashed lines** represent *inheritance or implementation* relationships.
- **Solid lines** represent *references or method invocations* between components.

---


### ORMCreator
```java
/**
 * {@code ORMCreator} is responsible for managing and delegating entity creation
 * to the appropriate {@link ORMResolver} based on the configured ORM type(s).
 * <p>
 * It supports multiple ORM frameworks (Hibernate and MyBatis) and determines
 * which resolver to use either automatically (via entity annotations) or
 * explicitly (via {@link ORMType} parameter).
 * </p>
 *
 * <p>This class is registered as a Spring {@link org.springframework.stereotype.Component}
 * and is constructed with available ORM beans and configuration properties.</p>
 */
@Component
public class ORMCreator {

    /**
     * Spring {@link BeanFactory} used to detect the presence of ORM-related beans.
     */
    private final BeanFactory beanFactory;

    /**
     * A registry mapping {@link ORMType} to the corresponding {@link ORMResolver}.
     */
    private Map<ORMType, ORMResolver> ormResolver = new HashMap<>();

}
```

- `ORMCreator` component detects the ORM framework associated with the entity to be generated and delegates the creation process to the appropriate logic accordingly.  
- Through this mechanism, Mocka enables **consistent entity instance generation** even in projects that utilize **multiple ORM technologies** simultaneously.


### ORMResolver
```java
public interface ORMResolver {

    <T> T create(Class<T> clazz, GenerateType generateType);

    <T> T create(Class<T> clazz, Map<String, Object> caches, Set<VisitedPath> visited);

    Set<Class<?>> load();
}
```

- `ORMResolver` is responsible for the actual creation of entity instances. It defines the contract for how entities should be generated within each ORM framework.

- The `load()` method internally invokes the `ORMLoader` to scan and load entity metadata, ensuring that all entity classes managed by a specific ORM (e.g., Hibernate, MyBatis) are properly detected before generation begins.

- Each ORM framework (such as `HibernateResolver` or `MyBatisResolver`) provides its own implementation of this interface, allowing `Mocka` to generate entities consistently across different ORM environments.

### ORMLoader
```java
public interface ORMLoader {

    Set<Class<?>> load();
}
```

- `ORMLoader` is responsible for the internal logic of scanning domain model.

- When the application starts, the `ORMLoader` performs a scan based on the ORM framework specified in `application.yaml` (or the default ORM if not specified).

- It analyzes the detected entity classes and outputs logs summarizing the scan results. The logs show how many entities or mappers were detected and how long the scan took, for example:

```text
2025-10-21T17:23:59.218+09:00  INFO 10315 --- [           main] m.g.orm.hibernate.HibernateLoader        : Finished scanning entity classes in 7ms. Add 35 entities in SpringGeneratorFactory
2025-10-21T17:23:59.234+09:00  INFO 10315 --- [           main] m.generator.orm.mybatis.MyBatisLoader    : Finished parsing Mapper.xml in 16ms. Add 4 mappers in SpringGeneratorFactory
```

### FieldValueGenerator
```java
public interface FieldValueGenerator {
    Object get(Field field);
}
```

- `FieldValueGenerator` is the component responsible for generating values for individual entity fields.

- It analyzes various attributes of the field — such as its data type, annotations, and metadata — to determine and return an appropriate value for initialization during entity creation.
