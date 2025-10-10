The **Entity Instantiator** project consists of two modules:
- **Entity Instantiator Core** (Java Based)
- **Entity Instantiator Spring** (Spring Boot Based)

`Entity Instantiator Spring` depends on `Entity Instantiator Core` to generate entity instances.

By separating the core functionality from the framework integration, `Entity Instantiator Core` can be used independently in projects that do not rely on Spring.

The key considerations in developing this project were:
- **Extensibility**: This is the most important characteristic. Since `Entity Instantiator Spring` supports multi-ORM integration, more ORM technologies can be added in the future. Users can also register custom Generators, allowing for flexible data generation.
- **Usability**: Users should be able to adapt quickly to the project. Significant effort has been made to simplify Generator registration and usage to ensure ease of configuration.

[Overall Architecture Diagram]

---

## Module Architecture

### [Entity Instantiator Core Architecture](jodag-core)
> Core library module  
Provides the essential functionality for entity generation and data generators.  
It is framework-agnostic and can be used independently without Spring.

---

### [Entity Instantiator Spring Architecture](jodag-spring)
> Spring integration module  
Depends on `Entity Instantiator Core` for functionality.
Provides entity auto-generation and injection features within a Spring environment.