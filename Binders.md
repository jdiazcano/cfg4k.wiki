Binders are the ones that will act as _Man in the middle_ between the [[Providers]] and your own interface. With this approach, you won't have to know which property name you have to call, instead, you just have to use the interface as an implementation (proxy or real) will take place.

```kotlin
fun main(args: Array<String>) {
    val source = ClassPathConfigSource("global.properties")         // Create source
    val loader = PropertyConfigLoader(source)                       // Create loader
    val provider = ProxyConfigProvider(loader)                      // Create provider
    val databaseConfig = provider.bind<DatabaseConfig>("database")  // bind and use

    println("Name: ${databaseConfig.name()}")
    println("Url: ${databaseConfig.url()}")
    println("Port: ${databaseConfig.port()}")
}
```

---

Built in binders:
1. ProxyBinder: Uses Java `InvocationHandler` in order to implement the interface and intercept the calls to return the correct value.
1. ByteBuddyBinder: Uses `ByteBuddy` to create a class that implements the interface and returns the value.
