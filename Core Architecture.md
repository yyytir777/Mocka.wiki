## The Architecture of Core Module

This page describe the Architecture of `Mocka` Core.

First, the following diagram illustrates the internal structure and relationships between key components, such as `GeneratorFactory`, `Generator`, and `GeneratorRegistry`.

<p align="center">
    <img src="https://github.com/yyytir777/Mocka/wiki/images/mocka%20core%20architecture.png" width="700"/>
</p>

In this architecture:
- **Dashed lines** represent *inheritance or implementation* relationships.
- **Solid lines** represent *references or method invocations* between components.

---

### GeneratorRegistry
```java
public class GeneratorRegistry {

    protected static final Map<String, Generator<?>> GENERATOR_MAP = new ConcurrentHashMap<>();

    static {
        // CommonFactory
        putGenerator(EmailGenerator.getInstance());
        putGenerator(NameGenerator.getInstance());
        putGenerator(LoremIpsumGenerator.getInstance());
        putGenerator(CountryGenerator.getInstance());
        putGenerator(PhoneNumberGenerator.getInstance());
        putGenerator(NetworkAddressGenerator.getInstance());
        putGenerator(DateGenerator.getInstance());

        // PrimitiveFactory
        putGenerator(BooleanGenerator.getInstance());
        putGenerator(ByteGenerator.getInstance());
        putGenerator(ShortGenerator.getInstance());
        putGenerator(IntegerGenerator.getInstance());
        putGenerator(LongGenerator.getInstance());
        putGenerator(CharacterGenerator.getInstance());
        putGenerator(DoubleGenerator.getInstance());
        putGenerator(FloatGenerator.getInstance());
        putGenerator(StringGenerator.getInstance());
    }
    
    ...
}
```

- `GeneratorRegistry` is responsible for managing all registered `Generator` instances used by Mocka. It maintains a global registry (`GENERATOR_MAP`) that stores both built-in and user-defined generators.

- The default generators (e.g., `EmailGenerator`, `IntegerGenerator`, `DateGenerator`, etc.) are initialized and registered statically when the class is loaded.

- In addition, developers can register **custom generators** dynamically at runtime through provided instance methods, enabling flexible extension of Mocka’s value generation system.

  
### Generator
```java
public interface Generator<T> {

    T get();
}
```
- `Generator` is the top-level interface implemented by both `EntityGenerator` and `RegistrableGenerator`. It defines the basic contract for all value generators in Mocka.

- The `get()` method returns a randomly selected value from the available dataset or value source, serving as the fundamental mechanism for generating randomized field data.


### AbstractGenerator
```java
public abstract class AbstractGenerator<T> implements Generator<T> {

    protected final RandomProvider randomProvider;
    protected final String key;
    protected final Class<T> type;
    
    ...
}
```
- `AbstractGenerator` serves as the base abstract class that provides common functionality for all generator implementations. It supplies shared components such as a `RandomProvider`, a unique generator `key`, and the target `type`, allowing subclasses to focus solely on implementing the actual data generation logic.

- By extending `AbstractGenerator`, developers can easily create custom generators without having to handle repetitive setup or utility logic.


### RegistrableGenerator
```java
public class RegistrableGenerator<T> extends AbstractGenerator<T> {

    private final List<T> data;
    private final String path;

    @SuppressWarnings("unchecked")
    public RegistrableGenerator(String key, String resourcePath, Class<T> type) {
        super(key, type);
        this.path = resourcePath;
        InputStream is = PathResourceLoader.getPath(resourcePath);
        this.data = (List<T>) new BufferedReader(new InputStreamReader(is))
                .lines().toList();
    }

    @Override
    public T get() {
        return data.get(randomProvider.getInt(data.size()));
    }

    public String getPath() {
        return path;
    }
}
```

- `RegistrableGenerator` extends `AbstractGenerator` and represents a **registerable, file-based generator**.

- It allows developers to define custom datasets by specifying a resource file path.

- The generator reads the file contents into memory and randomly returns one of the listed values when `get()` is called.

- This enables developers to easily create **custom, domain-specific generators** (such as names, countries, or product codes) by simply providing a text file with predefined data entries.