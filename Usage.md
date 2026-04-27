## Import the Mocka Library 

![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/mocka-core)
![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/mocka-orm)
![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/mocka-odm)

This page explains how to use **Mocka** in your project.
You can use it with **Gradle** or **Maven**.

Note that both `mocka-orm` and `mocka-odm` depend on `mocka-core`, so you must include both modules when using each integration.

### Maven

#### ORM (Hibernate / MyBatis)
```xml
<dependencies>
  <dependency>
    <groupId>io.github.yyytir777</groupId>
    <artifactId>mocka-core</artifactId>
    <version>1.4.0</version>
  </dependency>
  <dependency>
    <groupId>io.github.yyytir777</groupId>
    <artifactId>mocka-orm</artifactId>
    <version>1.4.0</version>
  </dependency>
</dependencies>
```

#### ODM (MongoDB)
```xml
<dependencies>
  <dependency>
    <groupId>io.github.yyytir777</groupId>
    <artifactId>mocka-core</artifactId>
    <version>1.4.0</version>
  </dependency>
  <dependency>
    <groupId>io.github.yyytir777</groupId>
    <artifactId>mocka-odm</artifactId>
    <version>1.4.0</version>
  </dependency>
</dependencies>
```

### Gradle

#### ORM (Hibernate / MyBatis)
```groovy
dependencies {
    implementation "io.github.yyytir777:mocka-core:1.4.0"
    implementation "io.github.yyytir777:mocka-orm:1.4.0"
}
```

#### ODM (MongoDB)
```groovy
dependencies {
    implementation "io.github.yyytir777:mocka-core:1.4.0"
    implementation "io.github.yyytir777:mocka-odm:1.4.0"
}
```

### @EnableMocka
After importing the library, you must add the annotation `@EnableMocka` to your Spring Configuration class.
This annotation automatically configures the base package for scanning entity/document classes, enabling automatic instance generation.

```java
@EnableMocka
@SpringBootApplication
public class MockaApplication {

    public static void main(String[] args) {
        SpringApplication.run(MockaApplication.class, args);
    }
}
```

## Generate Data In Core Module
All data is generated through the `get()` method of a `Generator`.
Generators are registered and retrieved via the `GeneratorFactory`, ensuring consistent access to various data generators.

It supports both common data generators (e.g., names, phone numbers, lorem ipsum text, emails) and ORM/ODM-related generators used in each module.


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

More built-in data generators will be added in future versions.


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
Assertions.assertThat(tel).matches("\\d{3}-\\d{4}-\\d{4}");
```

### File-Based Custom Generation
You can also create and register your own file-based generators using `RegistrableGenerator`.
```java
GeneratorFactory.putGenerator(new RegistrableGenerator<>("test", "test.txt", String.class));
Generator<String> generator = GeneratorFactory.getGenerator("test");
```

Additionally, all the built-in generators mentioned above can be accessed directly through instance methods in GeneratorFactory.

```java
GeneratorFactory generatorFactory = new GeneratorFactory();
StringGenerator generator = generatorFactory.asString();
EmailGenerator generator = generatorFactory.asEmail();
BigIntegerGenerator generator = generatorFactory.asBigInteger();
```

For a complete list of available generator methods, refer to the [Mocka Core](https://github.com/yyytir777/Mocka/wiki/Mocka-Core) documentation page.

## Generate Entity Instance In ORM Module
All entity instances are generated using the `get()` method of the `EntityGenerator`.
Mocka automatically detects the ORM framework (Hibernate or MyBatis) and performs the appropriate entity scanning.

```yaml
mocka:
  orm:
    orm-type: hibernate
```

```java
@Autowired
EntityGeneratorFactory entityGeneratorFactory;

Generator<Member> generator = entityGeneratorFactory.getGenerator(Member.class);
Member member = generator.get();
```

For more details, see the [Mocka ORM](https://github.com/yyytir777/Mocka/wiki/Mocka-ORM) documentation page.

## Generate Document Instance In ODM Module
All document instances are generated using the `get()` method of the `DocumentGenerator`.
Mocka automatically detects MongoDB document classes and registers generators for each.

```yaml
mocka:
  odm:
    odm-type: mongodb
```

```java
@Autowired
DocumentGeneratorFactory documentGeneratorFactory;

DocumentGenerator<Member> generator = documentGeneratorFactory.getGenerator(Member.class);
Member member = generator.get();
```

For more details, see the [Mocka ODM](https://github.com/yyytir777/Mocka/wiki/Mocka-ODM) documentation page.
