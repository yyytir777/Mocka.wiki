## ODM Module of Mocka

![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/mocka-odm)

The ODM Module is responsible for generating MongoDB document instances within the Spring Framework.
It supports MongoDB-specific types including BSON, Geo, and GeoJSON alongside all standard Java types.


### Configuration (application.yaml)
Mocka ODM can be configured through your Spring application's `application.yaml` or `application.properties` file.

```yaml
mocka:
  odm:
    odm-type: mongodb          # ODM type to enable
    association-size: 5        # number of elements to generate for collection associations (default: 5)
```

| Property Key                 | Type      | Description                                                                         |
|------------------------------|-----------|-------------------------------------------------------------------------------------|
| mocka.odm.odm-type           | ODMType   | Specifies which ODM to use (MONGODB)                                                |
| mocka.odm.association-size   | Integer   | Defines how many elements are generated for document collections such as List<Child> |


### EnableMocka
After importing the library, you must add the `@EnableMocka` annotation to your Spring Configuration class.

```java
@EnableMocka
@SpringBootApplication
public class MockaApplication {

    public static void main(String[] args) {
        SpringApplication.run(MockaApplication.class, args);
    }
}
```


### DocumentGenerator
`DocumentGenerator` is the generator for MongoDB document instances.

| Method | Return Type | Description                                      |
|--------|-------------|--------------------------------------------------|
| get()  | T           | Returns a randomly generated document instance   |


### DocumentGeneratorFactory
`DocumentGeneratorFactory` is the main entry point for retrieving Document Generators.
- Managed as a Spring Bean, it requires dependency injection.
- On application startup, it automatically detects `@Document` classes, analyzes them, and registers a generator for each.

#### Instance Methods
| Method                           | Return Type           | Description                                                             |
|----------------------------------|-----------------------|-------------------------------------------------------------------------|
| getGenerator(Class\<T\> clazz)   | DocumentGenerator\<T\> | Retrieves the DocumentGenerator associated with the given document class |
| getDocumentGeneratorNames()      | List\<Class\<?\>\>    | Returns a list of scanned document class names                          |

```java
@Autowired
DocumentGeneratorFactory documentGeneratorFactory;

DocumentGenerator<Member> generator = documentGeneratorFactory.getGenerator(Member.class);
Member member = generator.get();
```


### MongoDB-Specific Types
Mocka ODM supports MongoDB-specific field types in addition to standard Java types.

#### BSON Types
| Type           | Description                              |
|----------------|------------------------------------------|
| ObjectId       | MongoDB unique document identifier       |
| Binary         | Binary data                              |
| Decimal128     | High-precision decimal number            |
| BSONTimestamp  | MongoDB internal timestamp               |

#### Geo Types (Spring Data MongoDB)
| Type     | Description                        |
|----------|------------------------------------|
| Point    | A 2D point (x, y)                  |
| Box      | A rectangular region               |
| Circle   | A circular region                  |
| Polygon  | A polygonal region                 |

#### GeoJSON Types
| Type                   | Description                          |
|------------------------|--------------------------------------|
| GeoJsonPoint           | A GeoJSON point                      |
| GeoJsonMultiPoint      | Multiple GeoJSON points              |
| GeoJsonLineString      | A GeoJSON line string                |
| GeoJsonMultiLineString | Multiple GeoJSON line strings        |
| GeoJsonPolygon         | A GeoJSON polygon                    |
| GeoJsonMultiPolygon    | Multiple GeoJSON polygons            |


## How to Customize Generated Document Field Values

The same field-level and class-level annotations available in the ORM module are supported in ODM as well.

### ValueSource
```java
@Document
public class Member {
    @ValueSource(generatorKey = "name")
    private String name;
}
```

```java
@Document
public class Member {
    @ValueSource(path = "name.txt", type = String.class)
    private String name;
}
```

If both `generatorKey` and `path`/`type` are specified, `generatorKey` takes precedence.


### RegexSource
```java
@Document
public class Member {
    @RegexSource(pattern = "\\d{3}-\\d{4}-\\d{4}")
    private String tel;
}
```


### FileSource
Supports `CSV`, `JSON`, `XML`, `YAML`, and `XLSX` formats.

```java
@Document
@FileSource(path = "member.yaml")
public class Member {
    private String name;
    private String email;
}
```


## How To Integrate With JUnit

### `@Mocka` + `MockaOdmExtension`
Use the `@Mocka` annotation at the field level with `MockaOdmExtension` to automatically inject document instances before each test.

```java
@SpringBootTest
@ExtendWith(MockaOdmExtension.class)
public class MockaOdmTest {

    @Mocka(GenerateType.ALL)
    Parent parent;

    @Test
    void assert_parent_is_not_null() {
        assertThat(parent).isNotNull();
        assertThat(parent.getChildren()).isNotEmpty();
        assertThat(parent.getGrandParent()).isNotNull();
    }
}
```

### `@MockaOdmConfig`
Use `@MockaOdmConfig` to customize the generation behavior at the class level.

- `size` : Specifies how many document instances should be generated for `1:n` associations. (Default: 5)
- `odmType` : Specifies which ODM implementation to use. (Default: MONGODB)

```java
@SpringBootTest
@ExtendWith(MockaOdmExtension.class)
@MockaOdmConfig(size = 10, odmType = ODMType.MONGODB)
public class MockaOdmConfigTest {

    @Mocka(GenerateType.CHILD)
    Parent parent;

    @Test
    void generate_children_with_given_size() {
        assertThat(parent.getChildren()).hasSize(10);
    }
}
```

### GenerateType
GenerateType controls how associated documents are created. The same strategies as ORM apply.

| GenerateType | Description                                                      |
|--------------|------------------------------------------------------------------|
| SELF         | Generates only the specified document (associations are null)    |
| CHILD        | Generates the document and its direct child documents            |
| CHILDREN     | Recursively generates the document and all descendant documents  |
| PARENT       | Generates the document and its direct parent document            |
| PARENTS      | Recursively generates the document and all ancestor documents    |
| ALL          | Generates the document and all related documents (both directions)|

For a visual explanation of each GenerateType, refer to the [Mocka ORM](https://github.com/yyytir777/Mocka/wiki/Mocka-ORM#generatortype) page.
