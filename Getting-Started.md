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

You can replace `{VERSION_HERE)` with the latest version ![GitHub release (latest by date)](https://img.shields.io/github/v/release/SrGaabriel/deck?style=social)
, or the module with another one of your choice (see [Modules](https://github.com/SrGaabriel/deck/wiki/Modules)).