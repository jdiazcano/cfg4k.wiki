A parser is what knows how to convert from `ConfigObject` to `T` where `T` is any type. It is really simple:

```kotlin
object IntParser : Parser<Int> {
    override fun parse(value: ConfigObject, type: Class<*>, parser: Parser<*>?): Int {
        return value.asString().toInt()
    }
}
```

After that, register your parser in `Parsers` class, method `addParser()`

---

List of the types supported out of the box:
1. Int
1. Long
1. Double
1. Short
1. Float
1. Double
1. Byte
1. String
1. Boolean
1. List<Any>
1. Set<Any>
1. Enum
1. BigInteger
1. BigDecimal
1. LocalDateTime
1. LocalDate
1. ZonedDateTime
1. OffsetDateTime
1. OffsetTime
1. Calendar
1. Date
1. URI
1. URL
1. File
1. Path
1. Class<*>
1. Regex
1. Pattern
1. InetAddress
1. Connection
1. Driver
1. UUID