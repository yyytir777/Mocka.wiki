## Entity Instantiator - Easily Generate Entity Instances

The Entity Instantiator project is a Java-based library designed to automatically generate ORM entity instances.


### Introduction
**Entity Instantiator** provides automatic entity instance generation for testing, simulation, and data population.
Instead of manually preparing dummy data, it generates realistic and constraint-aware data across various types.


This project consists of two modules:
- **Entity Instantiator Core** – generates field values when instantiating entities.
- **Entity Instantiator Spring** – handles the logic for generating entity instances.

Please visit the GitHub Pages for detailed usage of each module.

| module                         | version                                                                                                         | Github Page                                                 |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| **Entity Instantiator Core**   | ![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/entity-instantiator-core)   | [**Core Github Page**](Entity%20Instantiator%20Core.md)     |
| **Entity Instantiator Spring** | ![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/entity-instantiator-spring) | [**Spring Github Page**](Entity%20Instantiator%20Spring.md) |


### Key Features
- **Random Data Generation** : Supports basic types such as String, Number, and Date, as well as Email, Lorem Ipsum, Name, IP Address, and more.
- **Regex Pattern Generation** : Supports generating strings that match the given regular expression patterns.
- **Entity Auto Generation** : Easily instantiate ORM-managed entities without manually assigning fields.
- **Multi-ORM Support** : Automatically detects ORM frameworks (Hibernate, MyBatis) and scans entity classes to generate appropriate instances.
- **Entity Relationship Support** : Not only generates entities but also creates associated entities recursively.
- **Extensibility** : Implement your own custom generators to support new data types seamlessly.
- **Flexibility** : Map entity fields or entire classes to specific datasets or files for tailored instance generation.
- **Test Optimization** : Automatically generate large volumes of entities to accelerate unit, integration, and data-populating tests.


### Notes
- Requires Java 17 +
- Works with Spring Boot 3.x (for entity-instantiator-spring)
- Check [**Usage**](https://github.com/yyytir777/EntityInstantiator/wiki/Usage) for examples.