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

When using emojis or links, there will be times when you won't want to skip a line to attach a new item, and to achieve this goal, we can use the `paragraph` method. Let's take a look at the example below:

```kotlin
channel.sendContent {
   // Current API
   + paragraph {
       + "Flushed: "
       + reaction(90000067) // 90000067 is the flushed emoji id
       + "!"
   }
   + paragraph {
       + "Guilded: "
       + link("https://www.guilded.gg/")
   }
   // Legacy API
   + reaction(before = "Flushed: ", id = 90000067, after = "!")
   + link(before = "Guilded: ", url = "https://www.guilded.gg/")
}
```

Both codes will result in the same content, `Flushed: :flushed:` and `Guilded: https://www.guilded.gg/`.

**Note:** When using the current API, do not forget to add the unary plus (`+`) before `paragraph {`, otherwise it won't be added to the message.

### Images

While they look simple on other platforms, here images require extra attention. Except inside embeds, guilded will only accept and read images from its CDN, so if you provide an external image link to the message, it won't be added.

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

Here we are using `channel.sendEmbed`, but we can also use `+ embedBuilder {}` when inside `ContentBuilder` scopes.

### Other

Unfortunately, there is no current support for markdown.