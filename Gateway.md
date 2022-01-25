While deck's gateway is still lacking some events (see #7), there we cover the majority of guilded's events (81). But that is not the case for the `core`, where we have wrapped only a handful of events (see #11).

### Gateway Events

When trying to use `client.on`, you will come across 2 different functions. One of them handles the raw gateway events, while the other handles translated/wrapped core events.

```kotlin
// All wrapped events start with `Deck`
client.on<DeckMessageCreateEvent> {
    channel.sendMessage("Hello, World!")
}
// While the raw events start with `Gateway`
client.gateway.on<GatewayChatMessageCreatedEvent> {
    client.rest.channelRoute.sendMessage(...)
}
```

### Voice

There's no current support for voice.