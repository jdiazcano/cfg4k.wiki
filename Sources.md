A source is just a really simple interface which will be the one that will get the file from wherever needs to be fetched. The interface will just have a method that returns an `InputStream` which will hold the stream of bytes of the configuration.

```kotlin
interface ConfigSource {
    fun read(): InputStream
}
```

---

There are plenty of configuration sources already built in. Here's a list (in core):
1. File system
1. Classpath
1. Git
1. URL
1. S3
1. Bitbucket
1. Github
1. String
1. StringRotation
1. Function
1. StringFunction
1. InputStream
