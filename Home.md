## Jodag - Java Object Data Automatic Generator

Project Jodag is a java library for automatically generating ORM entities.

### Introduction
Jodag generates ORM entities for testing, simulation, and initial data seeding. <br>
Instead of preparing dummy data, Jodag creates realistic data with various types and constraints applied.


```java
Generator<Member> generator = springGeneratorFactory.getGenerator(Member.class);
Member member = generator.get();
```


### Key features
<ul>
    <li><strong>Random Data Generation</strong> : Supports basic types like String, Number, Date, as well as Email, PhoneNumber, Name, Ip Address, and more</li>
    <li><strong>Entity Automatic Generation</strong> : Easily instantiate entity objects for ORM</li>
    <li><strong>Multi ORM Supports</strong> : Jodag automatically detects ORM framework (Hibernate, MyBatis) and scans entity classes to generate appropriate instances</li>
    <li><strong>Entity Association Support:</strong> Jodag not only generates entities but also creates their relationships with associated entities.</li>    <li>Extensibility : Implement your own generators to add new data types seamlessly</li>
    <li><strong>Test Optimization</strong> : Generate large amounts of objects automatically to accelerate unit and integration testing</li>
</ul>


### Use Cases
<ul>
    <li><strong>Test Data Preparation</strong> : Write unit tests without repetitive dummy data setup</li>
    <li><strong>Development Environment Seeding</strong> : Quickly inject sample data into local databases.</li>
    <li><strong>Data Migration / Simulation</strong> : Validate systems with realistic data patterns</li>
</ul>



### Notes
- Requires Java 17 +
- Works with Spring Boot 3.x (for jodag-spring)
- Check [Usage](Guides.md) for examples.
