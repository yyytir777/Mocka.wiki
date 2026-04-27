## Mocka - Easily Generate ORM/ODM Entity Instances

The Mocka project is a Spring-based library designed to automatically generate ORM/ODM entity instances with random field values.


### Introduction
**Mocka** provides automatic entity and document instance generation for testing, simulation, and data population.
Instead of manually preparing dummy data, it generates random-field data across various types.


This project consists of three modules:
- **Mocka Core** – generates field values when instantiating entities and documents.
- **Mocka ORM** – handles the logic for generating ORM entity instances (Hibernate, MyBatis).
- **Mocka ODM** – handles the logic for generating ODM document instances (MongoDB).

Please visit the GitHub Pages for detailed usage of each module.

| module           | version                                                                                             | Github Page                                                                   |
|------------------|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| **Mocka Core**   | ![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/mocka-core)    | [**Core Github Page**](https://github.com/yyytir777/Mocka/wiki/Mocka-Core)    |
| **Mocka ORM**    | ![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/mocka-orm)     | [**ORM Github Page**](https://github.com/yyytir777/Mocka/wiki/Mocka-ORM)      |
| **Mocka ODM**    | ![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/mocka-odm)     | [**ODM Github Page**](https://github.com/yyytir777/Mocka/wiki/Mocka-ODM)      |


### Key Features
- **ORM/ODM Instance Auto Generation** : Easily instantiate ORM entities and ODM documents without manually assigning fields.
- **Multi-ORM Support** : Automatically detects ORM frameworks (Hibernate, MyBatis) and scans entity classes to generate appropriate instances.
- **MongoDB Support** : Generates MongoDB document instances including BSON types, Geo types, and GeoJSON types.
- **Random Data Generation** : Supports basic types such as String, Number, and Date, as well as Email, Lorem Ipsum, Name, IP Address, and more.
- **Regex Pattern Generation** : Supports generating strings that match the given regular expression patterns.
- **Relationship Support** : Not only generates entities/documents but also creates associated ones recursively.
- **Extensibility** : Implement your own custom generators to support new data types seamlessly.
- **Flexibility** : Map entity fields or entire classes to specific datasets or files for tailored instance generation.
- **Test Optimization** : Automatically generate large volumes of instances to accelerate unit, integration, and data-populating tests.


### Notes
- Requires Java 17 +
- Works with Spring Boot 3.x
- Check [**Usage**](https://github.com/yyytir777/Mocka/wiki/Usage) for examples.
