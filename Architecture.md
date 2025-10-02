## Architecture

The **Jodag** project consists of two modules:
- **jodag-core** (Java-based)
- **jodag-spring** (Spring Boot-based)

`jodag-spring` depends on `jodag-core` to generate entity instances.

By separating the core functionality from the framework integration, `jodag-core` can be used independently in projects that do not rely on Spring.

The key considerations in developing this project were:
- **Extensibility**: This is the most important characteristic. Since `jodag-spring` supports multi-ORM integration, more ORM technologies can be added in the future. Users can also register custom Generators, allowing for flexible data generation.
- **Usability**: Users should be able to adapt quickly to the project. Significant effort has been made to simplify Generator registration and usage to ensure ease of configuration.

[Overall Architecture Diagram]

---

## Module Architecture

### [jodag-core Architecture](jodag-core)
> Core library module  
Provides the essential functionality for entity generation and data generators.  
It is framework-agnostic and can be used independently without Spring or other dependencies.

---

### [jodag-spring Architecture](jodag-spring)
> Spring integration module  
Depends on `jodag-core` for functionality.  
Provides entity auto-generation and injection features within a Spring environment.
