A provider is just the presentation layer. It will convert the String that comes from the Loader and give you the object type that you are asking for. It will make the conversion every time you ask as you can ask for a different type (String/Int/Long/BigInteger for a number, for example), if you want to avoid this, take a look at [[CachedConfigProvider]]

You can create your own `Provider` by implementing `ConfigProvider` or extending `DefaultConfigProvider`, keep in mind that the default provider already has the parsing so it is always a good practice to extend it.

Examples and core implementations [here](https://github.com/jdiazcano/cfg4k/tree/master/cfg4k-core/src/main/kotlin/com/jdiazcano/cfg4k/providers)