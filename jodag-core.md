## jodag-core Architecture

The primary purpose of the **jodag-core** library is to provide compatibility with **jodag-spring**.

Although there are existing libraries that return random types, they are not designed to generate data intended for SQL insertion. As a result, reprocessing was necessary. To address this, we created the **jodag-core** module, which adheres to the specifications required by **jodag-spring**.

[High-level jodag-core Architecture Diagram]

This architecture allows users to easily create and register custom Generators.  
The managed Generators then help ensure consistent data generation when creating entity instances through **jodag-spring**.

---

### GeneratorRegistry
- A class responsible for managing Generators.
