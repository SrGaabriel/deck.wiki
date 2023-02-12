To add deck to your project you need to have the maven central repository registered, and then implement deck in your dependencies scope:

#### Maven
```xml
<dependencies>
    <dependency>
        <groupId>io.github.srgaabriel.deck</groupId>
        <artifactId>deck-core</artifactId>
        <version>{VERSION_HERE}</version>
    </dependency>
</dependencies>
```

#### Gradle (Groovy)
```groovy
dependencies {
    implementation 'io.github.srgaabriel.deck:deck-core:{VERSION_HERE}'
}
```

#### Gradle (Kotlin DSL)
```kotlin
dependencies {
    implementation("io.github.srgaabriel.deck:deck-core:${VERSION_HERE}")
}
```

You can replace `{VERSION_HERE)` with the latest version (`0.8.11`), alongside the module with another one (see [Modules](https://github.com/SrGaabriel/deck/wiki/Modules)).