## The Architecture of ODM Module

This page describes the architecture of `Mocka` ODM.

The ODM module follows the same architectural principles as the ORM module — separating document loading, creation, and field value generation into distinct components.

In this architecture:
- **Dashed lines** represent *inheritance or implementation* relationships.
- **Solid lines** represent *references or method invocations* between components.

---


### ODMResolver
```java
public interface ODMResolver {

    List<ODMCreator> getCreators();
}
```

- `ODMResolver` manages the list of registered `ODMCreator` instances.
- It determines which creator to use based on the configured `odm-type` in `application.yaml`, or falls back to auto-detection via bean presence.


### ODMCreator
```java
public interface ODMCreator {

    <T> T create(Class<T> clazz, GenerateType generateType);

    <T> T create(Class<T> clazz, Map<String, Object> caches, Set<VisitedPath> visited);

    Set<Class<?>> load();
}
```

- `ODMCreator` is responsible for the actual creation of document instances.
- The `create(Class, GenerateType)` method generates documents for all GenerateType strategies except `ALL`.
- The `create(Class, Map, Set)` method is used for `GenerateType.ALL` and handles circular reference prevention via `caches` and `visited`.
- The `load()` method internally invokes `ODMLoader` to scan and register all `@Document` classes.


### MongodbCreator
`MongodbCreator` is the concrete implementation of `ODMCreator` for MongoDB.

- Detects `@DBRef` fields and resolves association direction based on `GenerateType`:
  - **Collection `@DBRef`** → child direction: populated for `CHILD`, `CHILDREN`
  - **Single `@DBRef`** → parent direction: populated for `PARENT`, `PARENTS`
  - **`SELF`** → all `@DBRef` fields skipped
- For `GenerateType.ALL`, uses `caches` (class name → instance) and `visited` (`VisitedPath` set) to prevent infinite recursion in bidirectional relationships.
- Delegates field value generation to `MongodbFieldValueGenerator`.


### ODMLoader
```java
public interface ODMLoader {

    Set<Class<?>> load();
}
```

- `ODMLoader` scans the application classpath for classes annotated with `@Document`.
- On application startup, detected classes are registered in `DocumentGeneratorFactory`.


### MongodbFieldValueGenerator
```java
public interface FieldValueGenerator {
    Object get(Field field);
}
```

- `MongodbFieldValueGenerator` implements `FieldValueGenerator` for MongoDB.
- Analyzes each field's type and annotation to generate an appropriate value.
- Supports all standard Java types (primitives, java.time, enums, arrays) plus MongoDB-specific types:

| Category   | Types                                                                                    |
|------------|------------------------------------------------------------------------------------------|
| BSON       | ObjectId, Binary, Decimal128, BSONTimestamp                                              |
| Geo        | Point, Box, Circle, Polygon                                                              |
| GeoJSON    | GeoJsonPoint, GeoJsonMultiPoint, GeoJsonLineString, GeoJsonMultiLineString, GeoJsonPolygon, GeoJsonMultiPolygon |


### ODMGeneratorFactory / GeoFactory
- `ODMGeneratorFactory` extends `GeoFactory` and provides unified access to all MongoDB-specific type generators.
- `BsonGenerator`, `GeoGenerator`, and `GeoJsonGenerator` are composed within this factory and used by `MongodbFieldValueGenerator` during field value generation.

```
ODMGeneratorFactory
  └── GeoFactory
        ├── BsonGenerator      (ObjectId, Binary, Decimal128, BSONTimestamp)
        ├── GeoGenerator       (Point, Box, Circle, Polygon)
        └── GeoJsonGenerator   (GeoJsonPoint, GeoJsonPolygon, ...)
```


### DocumentGeneratorFactory
- `DocumentGeneratorFactory` is the Spring bean entry point for retrieving `DocumentGenerator<T>` instances.
- On startup, it uses `ODMResolver` to obtain creators, calls `load()` on each, and registers a `DocumentGenerator` per scanned `@Document` class.
