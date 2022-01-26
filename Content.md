Deck's content API is pretty intuitive and idiomatic, but there are a lot of functionalities and options, so here we will go through all of them.

### Plain

To send plain texts, we only need to add `+ "text"` to our content scope, and the result message would probably look like this: `1 Hello World!\n2 Hello, World!`. Each time you add a node with `unaryPlus`, you are jumping to a new line.

```kotlin
channel.sendContent {
   + "1 Hello, World!"
   // Here we are skipping a line and creating a new node
   + "2 Hello, World!"
}
```

Another simple alternative would be the method `channel.sendMessage("text")`

### Inline

When using emojis or links, there will be times when you won't want to skip a line to attach a new item, and to achieve this goal, we can use the `paragraph` method. Let's take a look at the example below.

```kotlin
channel.sendContent {
   // Current API
   paragraph {
       + "Flushed: "
       + reaction(90000067) // 90000067 is the flushed emoji id
       + "!"
   }
   text {
       + "Guilded: "
       + link("https://www.guilded.gg/")
   }
   // Legacy API
   + reaction(before = "Flushed: ", id = 90000067, after = "!")
   + link(before = "Guilded: ", url = "https://www.guilded.gg/")
}
```

Both codes will result in the same content, `Flushed: :flushed:` and `Guilded: https://www.guilded.gg/`, skipping a line for each paragraph. And besides the `paragraph` method, you can also use `text`.

The difference between the two is that while `paragraph` builds a single `PARAGRAPH`node and adds subnodes to it, `text` will build a `TEXT` node with multiple leaves (which is ideal for adding multiple markdown marks in a single word).

### Markdown

Markdown is really simple to use, and that's because they can be used via extension functions. And to add multiple marks to the same line or word, you can use the `paragraph {}`.

```kotlin
channel.sendContent {
    + "Hello World in Bold!".bold()
    + "Hello World in Bold and Italic!".bold().italic()
    // You can replace paragraph for text and it would work just the same.
    paragraph {
        + "Hello ".bold()
        + "World ".italic()
        + "in Bold and Italic!"
    }
}
```

### Images

Except inside embeds, guilded will only accept and read images from its CDN, so if you provide an external image link to the message, it won't be added to the message, and will simply be ignored.

To overcome this, you have to upload the message to the CDN, using the `client.uploadFile` function.

```kotlin
// Uploading a file requires a name, url and type.
val media = client.uploadFile(
   name = "google.png",
   url = "https://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Google_2015_logo.svg/1920px-Google_2015_logo.svg.png",
   type = DynamicMediaType.ContentMedia
)
channel.sendContent {
   + media
}
```

Or if you already have a CDN url, you can just add `+ image(url)`.

### Embeds

Embeds are simple to use, they have the same parameters as in Discord, and we already have a builder API for them, take a look at the example:

```kotlin
channel.sendEmbed {
    title = "Hello, World!"
    description = "Embeds are cool!"
    field("foo", "bar", inline = true)
}
```

Here we are using `channel.sendEmbed`, but we can also use `embedBuilder {}` when inside `ContentBuilder` scopes.

### Quotes

The quote builder uses the same class as `sendContent`, and that's because they're really similar. The only difference between the two is that you can not attach lists or images.

```kotlin
channel.sendContent {
    quote {
        + "Quote Line 1!"
        paragraph {
            + "Quote Line 2! "
            + "Still on line 2!"
        }
    }
}
```

### Lists

Lists are also really simple to use and intuitive. They do support inline content (like links or reactions/emojis), but not images, code blocks, etc...
```kotlin
channel.sendContent {
    bulletedList {
        item {
            + "Item!\nStill inside the first item, but in a different line."
        }
    }
    numberedList {
        item {
            + "First item."
        }
        item {
            + "Second item."
        }
    }
}
```

Lists are still in experimental phase, so if you do find bugs, please raise an issue.

### Code blocks

For code blocks, you have two options to attach them to your message. The first one is through a String, where deck will skip/breaking lines according to Kotlin's [List.lines()](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.text/lines.html) method. The second is by DSL, where you'll be using `unaryPlus()` to add new lines.

```kotlin
channel.sendContent {
    codeblock("kotlin") {
        + "suspend fun main() {"
        + """    println("Hello, World!")"""
        + "}"
    }
    codeblock("kotlin", """
        suspend fun main() {
            println("Hello, World!")
        }
    """.trimIndent())
}
```

Both examples produce **EXACTLY** the same result.