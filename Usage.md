## Import the Entity Instantiator Library 
[![Maven Central - Entity Instantiator Core](https://img.shields.io/maven-central/v/io.github.yyytir777/jodag-core.svg?label=Maven%20Central%20-%20Entity%20Instantiator%20Core&color=brightgreen)](https://central.sonatype.com/artifact/io.github.yyytir777/entity-instantiator-core)
[![Maven Central - Entity Instantiator Spring](https://img.shields.io/maven-central/v/io.github.yyytir777/jodag-core.svg?label=Maven%20Central%20-%20Entity%20Instantiator%20Spring&color=brightgreen)](https://central.sonatype.com/artifact/io.github.yyytir777/entity-instantiator-spring)

This page explains how to use **Entity Instantiator** to your project.
You can use it with **Gradle** or **Maven**.

Note that `entity-instantiator-spring` depends on `entity-instantiator-core`, so you must include both modules when using the Spring integration.

### Maven
```xml
<dependencies>
  <dependency>
    <groupId>io.github.yyytir777</groupId>
    <artifactId>entity-instantiator-core</artifactId>
    <version>0.0.4</version>
  </dependency>
  <dependency>
    <groupId>io.github.yyytir777</groupId>
    <artifactId>entity-instantiator-spring</artifactId>
    <version>0.0.4</version>
  </dependency>
</dependencies>
```

### Gradle
```groovy
dependencies {
    implementation "io.github.yyytir777:entity-instantiator-core:0.0.4"
    implementation "io.github.yyytir777:entity-instantiator-spring:0.0.4"
}
```

### @EnableEntityInstantiator
After importing the library, you must add the annotation `@EnableEntityInstantiator` to your Spring Configuration class.
This annotation automatically configures the base package for scanning entity classes, enabling automatic entity instance generation.

```java
@EnableEntityInstantiator
@SpringBootApplication
public class EntityInstantiatorSpringApplication {

    public static void main(String[] args) {
        SpringApplication.run(EntityInstantiatorSpringApplication.class, args);
    }
}
```

## Generate Data In Core Module
All data is generated through the `get()` method of a `Generator`.
Generators are registered and retrieved via the `GeneratorFactory`, ensuring consistent access to various data generators.

It supports both common data generators (e.g., names, phone numbers, lorem ipsum text, emails) and ORM-related generators used in the Spring module.


### Common Data Generation
Below are the common data generators provided by default.

| Category       | Type                          | Generator Name    |
|----------------|-------------------------------|-------------------|
| Name           | Name                          | "name"            |
| Email          | Email                         | "email"           |
| Lorem Ipsum    | Lorem Ipsum                   | "lorem_ipsum"     |
| Country        | Country                       | "country"         |
| PhoneNumber    | PhoneNumber                   | "phone_number"    |
| NetworkAddress | IPv4, IPv6, MAC, HOST, DOMAIN | "network_address" |
| Date           | Date                          | "date"            |

More build-in data generators will be added in future versions.



#### Supported SQL-Compatible Data Generation
The following generators cover SQL-Compatible and commonly used Java data types:

| Category             | Type                                                                                                                                |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Primitive            | Boolean (boolean), Short (short), Byte (byte), Integer (int), Long (long), Float (float), Double (double), Character (char), String |
| Numeric              | BigInteger, BigDecimal                                                                                                              |
| DateTime (java.time) | LocalDate, LocalTime, LocalDateTime, OffsetTime, OffsetDateTime, Instant                                                            |
| DateTime (java.util) | Date, Calendar                                                                                                                      |
| DateTime (java.sql)  | Date, Time, Timestamp                                                                                                               |
| Enum                 | EnumType.STRING                                                                                                                     |
| Array                | Character[] (char[]), Byte[] (byte[])                                                                                               |

### Regex Pattern Generation
You can generate random strings that match specific regular expression patterns using `RegexGenerator`.

```java
GeneratorFactory generatorFactory = new GeneratorFactory();
RegexGenerator regexGenerator = generatorFactory.asRegex();
String tel = regexGenerator.get("\\d{3}-\\d{4}-\\d{4}");
Assertions.asserThat(tel).matches("\\d{3}-\\d{4}-\\d{4}");
```

### File-Based Custom Generation
You can also create and register you own file-based generators using `RegistrableGenerator`.
```java
GeneratorFactory.putGenerator(new RegistrableGenerator<>("test", "test.txt", String.class));
Generator<String> generator = GeneratorFactory.getGenerator("test");
```

or equivalently:
```java
Registrable<String> registrable = new RegistrableGenerator<>("test", "test.txt", String.class);
GeneratorFactory.putGenerator(registrable);
Generator<String> generator = GeneratorFactory.getGenerator("test");
```

Additionally, all the built-in generators mentioned above can be accessed directly through instance methods in GeneratorFactory.
Each generator can be obtained using an as~ prefixed method for convenience.

For example:
```java
GeneratorFactory generatorFactory = new GeneratorFactory();
StringGenerator generator = generatorFactory.asString(); // returns StringGenerator
EmailGenerator generator = generatorFactory.asEmail(); // returns EmailGenerator
BigIntegerGenerator generator = generatorFactory.asBigInteger(); // returns BigIntegerGenerator
```

This allows quick and type-safe access to the most commonly used generators without manually registering them.

For a complete list of available generator methods, refer to the Entity Instantiator Core documentation page.

## Generate Entity Instance In Spring Module
All entity instances are generated using the get() method of the EntityGenerator implementation.
The core module provides generators for every data type supported by ORM frameworks.

Entity Instantiator automatically detects the ORM framework (Hibernate or MyBatis)
and performs the appropriate entity scanning.
If you want to explicitly specify which ORM to use, configure it as follows:
```yaml
entity-instantiator:
  orm:
    orm-type: hibernate
```

You can also specify multiple ORMs:
```yaml
entity-instantiator:
  orm:
    orm-type: hibernate, mybatis
```

### Using EntityGenerator in Spring
Entity generators are retrieved via the SpringGeneratorFactory,
which is registered as a Spring bean. You can inject it into your own Spring beans or tests.
```java
public class EntityInstantiatorTest {

    @Autowired SpringGeneratorFactory springGeneratorFactory;

    @Test
    public void generates_entity_instance() {
        Generator<Member> generator = springGeneratorFactory.getGenerator(Member.class);
        Member member = generator.get();
    }
}
```

If your entity class has no additional configuration,
its fields will be automatically initialized with random data that matches their types.

For generating entities with relationships, or for configuring class-level and field-level generators,
see the Entity Instantiator Spring documentation page.