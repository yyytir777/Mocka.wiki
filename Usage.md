## Import the Jodag Library 
[![Maven Central - jodag core](https://img.shields.io/maven-central/v/io.github.yyytir777/jodag-core.svg?label=Maven%20Central%20-%20Jodag%20Core&color=brightgreen)](https://central.sonatype.com/artifact/io.github.yyytir777/jodag-core)
[![Maven Central - jodag core](https://img.shields.io/maven-central/v/io.github.yyytir777/jodag-core.svg?label=Maven%20Central%20-%20Jodag%20Spring&color)](https://central.sonatype.com/artifact/io.github.yyytir777/jodag-core)

This page explains how to add Jodag to your project.
You can use it with **Gradle** or **Maven**.

Note that jodag-spring depends on jodag-core, so you must include both modules when using the Spring integration.

### Maven
```xml
<dependencies>
  <dependency>
    <groupId>io.github.yyytir777</groupId>
    <artifactId>jodag-core</artifactId>
    <version>1.0.0</version>
  </dependency>
  <dependency>
    <groupId>io.github.yyytir777</groupId>
    <artifactId>jodag-spring</artifactId>
    <version>1.0.0</version>
  </dependency>
</dependencies>
```

### Gradle
```groovy
dependencies {
    implementation "io.github.yyytir777:jodag-core:1.0.0"
    implementation "io.github.yyytir777:jodag-spring:1.0.0"
}
```
If you are using the Kotlin DSL (`build.gradle.kts`)
```groovy
dependencies {
    implementation("io.github.yyytir777:jodag-core:1.0.0")
    implementation("io.github.yyytir777:jodag-spring:1.0.0")
}
```

