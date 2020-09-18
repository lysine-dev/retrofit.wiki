Retrofit is pluggable allowing different serialization formats and their libraries to be used for converting Java types to their HTTP representation and parsing HTTP entities back into Java types.

These are called **converters**, and Retrofit includes a few first-party modules for popular frameworks:

* [Gson](https://github.com/google/gson) - `com.squareup.retrofit2:converter-gson`
* [Jackson](https://github.com/FasterXML/jackson-dataformat-xml) - `com.squareup.retrofit2:converter-jackson`
* [Moshi](https://github.com/square/moshi) - `com.squareup.retrofit2:converter-moshi`
* [Protobuf](https://developers.google.com/protocol-buffers/) - `com.squareup.retrofit2:converter-protobuf`
* [Wire](https://github.com/square/wire) - `com.squareup.retrofit2:converter-wire`
* [Simple Framework](http://simple.sourceforge.net/) - `com.squareup.retrofit2:converter-simplexml`
* [Scalars](https://github.com/square/retrofit/tree/master/retrofit-converters/scalars) - `com.squareup.retrofit2:converter-scalars`

Two _delegating_ converters are also provided:

* Guava's `Optional<T>` - `com.squareup.retrofit2:converter-guava`
* Java 8's `Optional<T>` - `com.squareup.retrofit2:converter-java8`

These differ from the normal converters in that they don't actually convert bytes to object. Instead, they delegate to a normal converter for that and then wrap the optionally-nullable resulting value into an `Optional`.

Various third-party converters have been created by the community for other libraries and serialization formats:

* [MessagePack](https://github.com/komamitsu/retrofit-converter-msgpack) - `org.komamitsu:retrofit-converter-msgpack:1.1.0`
* [LoganSquare](https://github.com/aurae/retrofit-logansquare) - `com.github.aurae.retrofit2:converter-logansquare`
* [FastJson](https://github.com/ZYRzyr/FastJsonConverter) - `com.github.ZYRzyr:FastJsonConverter`
* [FastJson](https://github.com/ligboy/retrofit-converter-fastjson) - `org.ligboy.retrofit2:converter-fastjson` or `org.ligboy.retrofit2:converter-fastjson-android`
* [Thrifty](https://github.com/infinum/thrifty-retrofit-converter) - `co.infinum:retrofit-converter-thrifty`
* [jspoon](https://github.com/DroidsOnRoids/jspoon/tree/master/retrofit-converter-jspoon) (HTML)- `pl.droidsonroids.retrofit2:converter-jspoon`
* [Fruit](https://github.com/ghuiii/Fruit/tree/master/converter-retrofit) - `me.ghui:fruit-converter-retrofit`
* [kotlinx.serialization](https://github.com/JakeWharton/retrofit2-kotlinx-serialization-converter/) - `com.jakewharton.retrofit:retrofit2-kotlinx-serialization-converter`
* [JakartaEE JsonB](https://github.com/cchacin/jsonb-retrofit-converter/) - `io.github.cchacin:jsonb-retrofit-converter`