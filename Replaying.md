To enable/disable event replaying, in the client's configuration scope you can change the `enableEventReplaying` option _(enabled by default)_.

```kotlin
val client = DeckClient("INSERT_YOUR_TOKEN_HERE") {
    enableEventReplaying = false
}
```

If enabled, whenever the bot unexpectedly disconnects from the gateway, it'll try to find a "checkpoint" and replay all missed events from there. When it is finished replaying these events, deck will trigger a `ResumeEvent`.