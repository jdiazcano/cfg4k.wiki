Loaders basically is what knows how to load whatever comes from the source. For example, you can use a `FileConfiSource` and then load it with a `JsonConfigLoader`. It is just an interface that defines two methods, `get` and `reload` (for those that can be reloaded)

```kotlin
fun get(key: String): ConfigObject?
fun reload()
```

If you have a custom format that you need to load, you can implement this interface in order to extend the library.