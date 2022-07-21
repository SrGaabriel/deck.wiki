# Set up

After you've implemented the core, to start using deck you're going to create a Kotlin file with a suspend function called `main`. When your program starts, the `main` function will be the first one to be executed.

There you will create and set up a `DeckClient`:

```kotlin
suspend fun main() {
    val client = DeckClient("INSERT_YOUR_TOKEN_HERE")
    client.login()
}
```

Done! After the login function call, your bot is now listening to gateway events!

![image](https://user-images.githubusercontent.com/58668092/180230274-4a564a1e-56b7-40a4-84e0-ab994fe04c88.png)

After you've received both these logs, it means your bot has logged in and is ready for events.