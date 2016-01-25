Retrofit is pluggable allowing different execution mechanisms and their libraries to be used for performing the HTTP call. This allows API requests to seamlessly compose with any existing threading model and/or task framework in the rest of your app.

These are called **adapters**, and Retrofit includes a few first-party modules for popular frameworks:

* [RxJava `Observable` & `Single`](https://github.com/ReactiveX/RxJava/) - `com.squareup.retrofit2:adapter-rxjava`
* (Coming soon) [Guava `ListenableFuture`](https://github.com/google/guava/) - `com.squareup.retrofit2:adapter-guava`
* (Coming soon) [Java 8 `CompleteableFuture`](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html) - `com.squareup.retrofit2:adapter-java8`

Various third-party converters have been created by the community for other libraries:

**Coming soon!**