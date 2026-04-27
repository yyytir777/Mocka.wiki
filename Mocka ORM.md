## ORM Module of Mocka

![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/mocka-orm)

The ORM Module provides the foundation of Mocka — 
responsible for generating ORM entity instances within the Spring Framework.
It supports **Hibernate** and **MyBatis** as ORM frameworks.


### Configuration (application.yaml)
Mocka ORM can be configured through your Spring application’s application.yaml or application.properties file.

Below is an example configuration:
```yaml
mocka:
  orm:
    orm-type: mybatis, hibernate # ORM types to enable (available multiple select)
    association-size: 5 # number of elements to generate for collection associations (default : 5)
```

| Property Key	              | Type            | Description                                                                        |
|----------------------------|-----------------|------------------------------------------------------------------------------------|
| mocka.orm.orm-type         | List<ORMType>   | Specifies which ORM(s) to use (HIBERNATE, MYBATIS)                                 |
| mocka.orm.association-size | Integer  	      | Defines how many elements are generated for entity collections such as List<Child> |


### EnableMocka
After importing the library, you must add the annotation `@EnableMocka` to your Spring Configuration class.
This annotation automatically configures the base package for scanning entity classes, enabling automatic entity instance generation.

```java
@EnableMocka
@SpringBootApplication
public class MockaSpringApplication {

    public static void main(String[] args) {
        SpringApplication.run(MockaSpringApplication.class, args);
    }
}
```


### EntityGenerator
In the Spring module, there is extended generator called EntityGenerator.
Its generation strategy varies depending on the entity’s relationships and the ORM framework in use.


| Method                                          | Return Type | Description                                                                                |
|-------------------------------------------------|-------------|--------------------------------------------------------------------------------------------|
| get()                                           | T           | Returns a random entity instance with the default GeneratorType.SELF                       |
| get(GenerateType generateType)                  | T           | Returns a random entity instance with the given GenerateType                               |
| get(ORMType ormType)                            | T           | Returns a random entity instance with the given ORMType and the default GeneratorType.SELF |
| get(ORMType ormType, GenerateType generateType) | T           | Returns a random entity instance with the given ORMType and GenerateType                   |


### SpringGeneratorFactory
`SpringGeneratorFactory` is the main entry point for retrieving Entity Generators.
- It extends the `GeneratorFactory` class from the Core Module.
- Managed as a Spring Bean, it requires dependency injection for entity instantiation.
- on application startup, it automatically detects the active ORM, analyzes entities accordingly, and registers generators for each entity during the initialization process.

#### Instance Methods
| Method                       | Return Type        | Description                                                          |
|------------------------------|--------------------|----------------------------------------------------------------------|
| getGenerator(Class<T> clazz) | EntityGenerator<T> | Retrieves the EntityGenerator associated with the given entity class |
| getEntityGeneratorNames()    | List<Class<?>>     | Returns a list of scanned entity class names                         |
| getOrmCreator()              | ORMCreator         | Returns the resolved ORMCreator instance                             |


### GeneratorType
When generating entity instances, you can specify the GenerateType to control how associated entities are created.

![GenerateType.png](https://github.com/yyytir777/Mocka/wiki/images/GenerateType.png)

In the diagram above, entity A and B have a 1:N relationship, and B and C also have a 1:N relationship.
Let’s use this to explain each GenerateType strategy.

---

#### GenerateType.SELF
Generates only the specified entity instance.<br>
Even if relationships exist, they are initialized as null.

```java
Generator<B> generator = springGenerator.getGenerator(B.class);
B b = generator.get(GenerateType.SELF);
```
If you generate entity B with `GenerateType.SELF`, only B will be created; associated entities will not be generated.

![GenerateType SELF.png](https://github.com/yyytir777/Mocka/wiki/images/GenerateType%20SELF.png)

---

#### GenerateType.CHILD
Generates the specified entity and its direct child entities.

```java
Generator<B> generator = springGenerator.getGenerator(B.class);
B b = generator.get(GenerateType.CHILD);
```
If you generate entity B with `GenerateType.CHILD`, both B and its child entity C will be created.

![GenerateType CHILD.png](https://github.com/yyytir777/Mocka/wiki/images/GenerateType%20CHILD.png)

---

#### GenerateType.CHILDREN
Recursively generates the specified entity and all its descendant entities.

```java
Generator<A> generator = springGenerator.getGenerator(A.class);
A a = generator.get(GenerateType.CHILDREN);
```
If you generate entity A with `GenerateType.CHILDREN`, entities A, B, and C will all be created recursively.

![GenerateType CHILDREN.png](https://github.com/yyytir777/Mocka/wiki/images/GenerateType%20CHILDREN.png)

---

#### GenerateType.PARENT
Generates the specified entity and its direct parent entity.

```java
Generator<B> generator = springGenerator.getGenerator(B.class);
B b = generator.get(GenerateType.PARENT);
```
If you generate entity B with `GenerateType.PARENT`, both B and its parent entity A will be created.

![GenerateType PARENT.png](https://github.com/yyytir777/Mocka/wiki/images/GenerateType%20PARENT.png)

---

#### GenerateType.PARENTS
Recursively generates the specified entity and all its ancestor entities.

```java
Generator<C> generator = springGenerator.getGenerator(C.class);
C c = generator.get(GenerateType.PARENTS);
```
If you generate entity C with `GenerateType.PARENTS`, entities C, B, and A will all be created recursively.

![GenerateType PARENTS.png](https://github.com/yyytir777/Mocka/wiki/images/GenerateType%20PARENTS.png)

---

#### GenerateType.ALL
Recursively generates the specified entity and all related entities, both parents and children.

```java
Generator<B> generator = springGenerator.getGenerator(B.class);
B b = generator.get(GenerateType.ALL);
```
If you generate entity B with `GenerateType.ALL`, entities A, B, and C will all be created together.

![GenerateType ALL.png](https://github.com/yyytir777/Mocka/wiki/images/GenerateType%20ALL.png)

## How to Customize Generated Entity Field Values
The `Mocka` library supports automatic generation of ORM entity instances.
However, it initially had a limitation — all fields were randomly initialized.
We recognized that developers might want more control over how each field is generated.
To address this, `Mocka` provides annotations at both the class and field levels to customize generation.


### ValueSource
The @ValueSource annotation allows you to assign such data sources at the field level by referencing a file or a registered generator.
When an entity is instantiated, fields annotated with @ValueSource will be populated with values retrieved from the corresponding file or generator.
```java
@Entity
public class Member {
    @ValueSource(generatorKey = "name")
    private String name;
}
```
In the example above, the field references a generator through the generatorKey attribute.


```java
@Entity
public class Member {
    @ValueSource(path = "name.txt", type = String.class)
    private String name;
}
```
Alternatively, you can specify a file and its value type directly to use dataset values from the file.


If both generatorKey, path, and type are specified at the same time,
the generatorKey takes precedence over the file-based configuration.


### RegexSource
The @RegexSource annotation is used when you want a specific field in an entity to follow a certain pattern,
serving as a simpler alternative to @ValueSource for regex-based values.

```java
@Entity
public class Member {
    @RegexSource(pattern = "\\d{3}-\\d{4}-\\d{4}")
    private String tel;
}
```
In this example, the tel field will be initialized with a random value matching the pattern `\\d{3}-\\d{4}-\\d{4}`,
such as `010-1234-5678`.

This annotation helps avoid repetitive or monotonous field initialization during entity creation.

### FileSource
The @FileSource annotation is used at the class level when you want to initialize an entire entity from a dataset,
rather than assigning datasets to individual fields.


It supports various file formats including `CSV`, `JSON`, `XML`, `YAML`, and `XLSX`,
each capable of containing multiple records.

```java
@Entity
@FileSource(path = "member.xlsx")
public class Member {
    private String name;
    private String email;
    private String tel;
}
```
When declared as above, if the member.xlsx file contains properly formatted data,
entity instances of Member will be automatically generated based on the records within the file.
If multiple records exist, one record will be randomly selected for initialization.


Below are examples of data file formats supported by @FileSource.

#### CSV
```csv
name,email,tel
wonjae1,exmaple@example.com1,tel1
wonjae2,exmaple@example.com2,tel2
wonjae3,exmaple@example.com3,tel3
wonjae4,exmaple@example.com4,tel4
wonjae5,exmaple@example.com5,tel5
```


#### JSON
JSON files should start directly with an array (no root object is needed),
since the mapped entity type is already known.
```json
[
  {
    "name": "wonjae1",
    "email" : "exmaple@example.com1",
    "tel" : "tel1"
  },
  {
    "name": "wonjae2",
    "email" : "exmaple@example.com2",
    "tel" : "tel2"
  },
  {
    "name": "wonjae3",
    "email" : "exmaple@example.com3",
    "tel" : "tel3"
  },
  {
    "name": "wonjae4",
    "email" : "exmaple@example.com4",
    "tel" : "tel4"
  },
  {
    "name": "wonjae5",
    "email" : "exmaple@example.com5",
    "tel" : "tel5"
  }
]
```
 

#### XML
Due to XML’s structural rules, a root tag and entity tags must be provided.
The root tag must be named `mocka`, otherwise parsing will fail.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<mocka>
    <Member>
        <name>wonjae1</name>
        <email>exmaple@example.com1</email>
        <tel>tel1</tel>
    </Member>
    <Member>
        <name>wonjae2</name>
        <email>exmaple@example.com2</email>
        <tel>tel2</tel>
    </Member>
    <Member>
        <name>wonjae3</name>
        <email>exmaple@example.com3</email>
        <tel>tel3</tel>
    </Member>
    <Member>
        <name>wonjae4</name>
        <email>exmaple@example.com4</email>
        <tel>tel4</tel>
    </Member>
    <Member>
        <name>wonjae5</name>
        <email>exmaple@example.com5</email>
        <tel>tel5</tel>
    </Member>
</mocka>
```


#### YAML
Like JSON, YAML files begin directly with a list of records.
The entity type does not need to be specified since it is inferred from the class annotation.
```yaml
- name: wonjae1
  email: exmaple@example.com1
  tel: tel1
- name: wonjae2
  email: exmaple@example.com2
  tel: tel2
- name: wonjae3
  email: exmaple@example.com3
  tel: tel3
- name: wonjae4
  email: exmaple@example.com4
  tel: tel4
- name: wonjae5
  email: exmaple@example.com5
  tel: tel5
```


### XLSX
| name    | email                | tel  |
|---------|----------------------|------|
| wonjae1 | exmaple@example.com1 | tel1 |
| wonjae2 | exmaple@example.com2 | tel2 |
| wonjae3 | exmaple@example.com3 | tel3 |
| wonjae4 | exmaple@example.com4 | tel4 |
| wonjae5 | exmaple@example.com5 | tel5 |


Using these file formats, the entity can be fully mapped and instantiated.


If the file contains fields that do not exist in the entity, they will simply be ignored during initialization.


## How To integrate With JUnit

### `@Mocka`
- You can use the `@Mocka` annotation at the field level in a test class.
- It must be used together with the `MockaExtension`.
- To enable `@Mocka`, you must extend `MockaExtension`.

```java
@SpringBootTest
@ExtendWith(MockaOrmExtension.class)
public class MockaTest {

    @Mocka(GenerateType.CHILD)
    Parent parent;

    @Test
    void assert_parent_is_not_null() {
        assertThat(parent).isNotNull();
    }
}
```