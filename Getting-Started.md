To add deck to your project, you're going add the Jitpack repository and then implement deck in your dependencies scope:

#### Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.SrGaabriel.deck</groupId>
        <artifactId>deck-core</artifactId>
        <version>{VERSION_HERE}</version>
    </dependency>
</dependencies>
```

#### Gradle (Groovy)
```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.SrGaabriel.deck:deck-core:{VERSION_HERE}'
}
```

#### Gradle (Kotlin DSL)
```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.SrGaabriel.deck:deck-core:${VERSION_HERE}")
}
```

You can replace the {VERSION_HERE) with the latest version (`0.4.1-BOT`), alongside with the module. You can replace `deck-core` (rest + gateway) with `deck-common` (only basic objects), with `deck-rest` (common + rest stuff), with `deck-gateway` (common + gateway stuff), or you can try using different combinations of them.