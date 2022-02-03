Deck's content API covers every content type in guilded, on top of being intuitive and idiomatic. Here we will go through all of its options and features, explaining each one in detail with image examples.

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

![image](https://i.imgur.com/zNO473l.png)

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
   paragraph {
       + "Guilded: "
       + link("https://www.guilded.gg/")
   }
   // Legacy API
   + reaction(before = "Flushed: ", id = 90000067, after = "!")
   + link(before = "Guilded: ", url = "https://www.guilded.gg/")
}
```

Both codes will result in the same content, `Flushed: :flushed:` and `Guilded: https://www.guilded.gg/`, skipping a line for each paragraph. And besides the `paragraph` method, you can also use `text`.

The difference between the two is that while `paragraph` builds a single `PARAGRAPH`node and adds subnodes to it, `text` will build a `TEXT` node with multiple leaves (which is ideal for adding multiple markdown marks in a single sentence without creating new paragraphs).

![image](https://i.imgur.com/JviPETt.png)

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

Examples using `paragraph` and `text`, in the same order:

![image](https://i.imgur.com/8qCNDDo.png)
![image](https://i.imgur.com/59Pv8b8.png)

### Mentions

There are many ways of adding mentions to your message, and they're all very similar to the previously seen `emoji` and `reaction` API. We support all known mention types in guilded: user, role and channel. Let's take a look at the example below:

```kotlin
channel.sendContent {
    // Legacy API
    + sender
    + user(before = "", id = sender.id, after = "")
    + channel
    + channel(before = "", id = channel.id, after = "")
    + roleExample
    + role(before = "", id = roleExample.id, after = "")
    paragraph {
        + "Mention example: "
        + sender
        + user(sender)
        + ". Now role mentions: "
        + roleExample
        + role(roleExample.id)
        + ". Finally, channel mentions: "
        + channel
        + channel(channel)
        + channel(channel.id)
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

![image](https://i.imgur.com/KMQwsrW.png)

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

![image](https://i.imgur.com/j8JP43b.png)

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

![image](https://i.imgur.com/J38wffX.png)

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

![image](https://i.imgur.com/nOy5XQ3.png)

### Code blocks

For code blocks, you have two options of attachment. The first one is through a String, where deck will skip/break lines according to Kotlin's [List.lines()](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.text/lines.html) method. The second is by DSL, where you'll be using `unaryPlus()` to add new lines.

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

![image](https://i.imgur.com/E7km8FK.png)