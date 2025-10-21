The **Mocka** project consists of two modules:
- **Mocka Core** (Java Based)
- **Mocka Spring** (Spring Boot Based)

`Mocka Spring` depends on `Mocka Core` to generate entity instances.

By separating the core functionality from the framework integration, `Mocka Core` can be used independently in projects that do not rely on Spring.

The key considerations in developing this project were:
- **Extensibility**: This is the most important characteristic. Since `Mocka Spring` supports multi-ORM integration, more ORM technologies can be added in the future. Users can also register custom Generators, allowing for flexible data generation.
- **Usability**: Users should be able to adapt quickly to the project. Significant effort has been made to simplify Generator registration and usage to ensure ease of configuration.

The overall workflow of the `Mocka` project is as follows.
![Architecture Diagram](https://github.com/yyytir777/Mocka/wiki/images/Mocka%20Architecture.png)


---


## Module Architecture

### [Mocka Core Architecture](https://github.com/yyytir777/Mocka/wiki/Core-Architecture)
> Core library module  
Provides the essential functionality for entity generation and data generators.  
It is framework-agnostic and can be used independently without Spring.


### [Mocka Spring Architecture](https://github.com/yyytir777/Mocka/wiki/Spring-Architecture)
> Spring integration module  
Depends on `Mocka Core` for functionality.
Provides entity auto-generation and injection features within a Spring environment.