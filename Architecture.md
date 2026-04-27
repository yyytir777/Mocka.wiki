The **Mocka** project consists of three modules:
- **Mocka Core** (Java Based)
- **Mocka ORM** (Spring Boot Based)
- **Mocka ODM** (Spring Boot Based)

Both `Mocka ORM` and `Mocka ODM` depend on `Mocka Core` to generate field values.

By separating the core functionality from the framework integration, `Mocka Core` can be used independently in projects that do not rely on Spring.

The key considerations in developing this project were:
- **Extensibility**: This is the most important characteristic. Since `Mocka ORM` supports multi-ORM integration, more ORM technologies can be added in the future. Similarly, `Mocka ODM` can be extended to support additional document databases. Users can also register custom Generators, allowing for flexible data generation.
- **Usability**: Users should be able to adapt quickly to the project. Significant effort has been made to simplify Generator registration and usage to ensure ease of configuration.

The overall workflow of the `Mocka` project is as follows.
![Architecture Diagram](https://github.com/yyytir777/Mocka/wiki/images/Mocka%20Architecture.png)


---


## Module Architecture

### [Mocka Core Architecture](https://github.com/yyytir777/Mocka/wiki/Core-Architecture)
> Core library module  
Provides the essential functionality for entity generation and data generators.  
It is framework-agnostic and can be used independently without Spring.


### [Mocka ORM Architecture](https://github.com/yyytir777/Mocka/wiki/ORM-Architecture)
> ORM integration module  
Depends on `Mocka Core` for functionality.  
Provides entity auto-generation for Hibernate and MyBatis within a Spring environment.


### [Mocka ODM Architecture](https://github.com/yyytir777/Mocka/wiki/ODM-Architecture)
> ODM integration module  
Depends on `Mocka Core` for functionality.  
Provides document auto-generation for MongoDB within a Spring environment, including BSON, Geo, and GeoJSON type support.
