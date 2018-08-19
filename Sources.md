A source is just a really simple interface which will be the one that will get the file from wherever needs to be fetched. The interface will just have a method that returns an `InputStream` which will hold the stream of bytes of the configuration.

```kotlin
interface ConfigSource {
    fun read(): InputStream
}
```

---

There are plenty of configuration sources already built in. Here's a list (in core):
1. URLConfigSource
1. StringConfigSource
1. StringRotationConfigSource
1. FunctionConfigSource
1. StringFunctionConfigSource
1. FileConfigSource
1. ClasspathConfigSource
