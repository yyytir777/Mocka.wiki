# jodag-spring

The **jodag-spring** library provides the core functionality of the Jodag project:  
it enables random entity instance generation regardless of whether Hibernate or MyBatis is used.

Here, "random" values can either be truly random or drawn flexibly from user-defined pools or files, depending on the configuration.

[High-level jodag-spring Architecture Diagram]

---

## How jodag-spring Works

1. **Configure ORM**  
   The ORM to be used is determined either from the `application.yaml` configuration or automatically detected from the ORM libraries imported by the user.  
   One or more ORMs may be selected and used simultaneously.

2. **Scan Entities**  
   The selected ORM(s) are scanned to initialize entity information, enabling instance generation for user-defined entities.

3. **Obtain a Generator**  
   A generator is retrieved for a specific entity class using the `springGeneratorFactory`.

4. **Generate an Entity Instance**  
   The generator returns an entity instance.  
   At this stage, options for creating entity relationships can also be specified.

---

## GenerateType

`GenerateType` is an enum that defines the strategy for entity instance generation.  
There are six available strategies:

[Entity Relationship Diagram Example]  
Let’s assume the entities are related as shown above.

### GenerateType.SELF
The most basic strategy.  
Only the target entity instance is created; no related entities are generated.

### GenerateType.CHILD
Generates the target entity along with its direct child entities.

### GenerateType.CHILDREN
Recursively generates the target entity and all descendant entities (children, grandchildren, etc.) without limit.

### GenerateType.PARENT
Generates the target entity along with its direct parent entities.

### GenerateType.PARENTS
Recursively generates the target entity and all ancestor entities (parents, grandparents, etc.) without limit.

### GenerateType.ALL
Traverses both parent and child relationships to generate all related entities.  
