Welcome to the **Jodag API Docs**.

## Javadoc
This page provides links to the official Javadoc and 
For the complete class and method documentation, please visit the **[Javadoc API Reference](https://yyytir777.github.io/jodag/)**.

## Jodag Core
The **core library** for generating data.<br>
**[View jodag-core Javadoc](https://yyytir777.github.io/jodag/jodag-core/)**
### GenerateFactory

### GeneratorRegistry

### ~ Generator

#### methods1
- asdfasdf
- saa

#### methods2
- asdf
- ㄹㅈㄷㄹ


## Jodag Spring
The **Spring Boot integration module**, generates entity instances using jodag-core module.<br>
**[View jodag-spring Javadoc](https://yyytir777.github.io/jodag/jodag-spring/)**

### SpringGeneratorFactory


### EntityGenerator


### GeneratorType
```java
public enum GenerateType {
    ALL,
    SELF,
    CHILD,
    CHILDREN,
    PARENT,
    PARENTS;

    public GenerateType next() {
        return switch (this) {
            case SELF -> null;
            case ALL -> ALL;
            case PARENTS -> PARENTS;
            case CHILD, PARENT -> SELF;
            case CHILDREN -> CHILDREN;
        };
    }
}
```