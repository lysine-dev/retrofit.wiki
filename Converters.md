Retrofit is pluggable allowing different serialization formats and their libraries to be used for converting Java types to their HTTP representation and parsing HTTP entities back into Java types.

These are called **converters**, and Retrofit includes a few first-party modules for popular frameworks:

* [Gson](https://github.com/google/gson) - `com.squareup.retrofit2:converter-gson`
* [Jackson](http://wiki.fasterxml.com/JacksonHome) - `com.squareup.retrofit2:converter-jackson`
* [Moshi](https://github.com/square/moshi) - `com.squareup.retrofit2:converter-moshi`
* [Protobuf](https://developers.google.com/protocol-buffers/) - `com.squareup.retrofit2:converter-protobuf`
* [Wire](https://github.com/square/wire) - `com.squareup.retrofit2:converter-wire`
* [Simple Framework](http://simple.sourceforge.net/) - `com.squareup.retrofit2:converter-simpleframework`
* Scalars - `com.squareup.retrofit2:converter-scalars`

Various third-party converters have been created by the community for other libraries and serialization formats:

* [LoganSquare](https://github.com/aurae/retrofit-logansquare) - `com.github.aurae.retrofit2:converter-logansquare`
* [FastJson](https://github.com/ligboy/retrofit-converter-fastjson) - `compile 'org.ligboy.retrofit2:converter-fastjson'` or `compile 'org.ligboy.retrofit2:converter-fastjson-android`
