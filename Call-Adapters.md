Retrofit is pluggable allowing different execution mechanisms and their libraries to be used for performing the HTTP call. This allows API requests to seamlessly compose with any existing threading model and/or task framework in the rest of your app.

These are called **call adapters**, and Retrofit includes a few first-party modules for popular frameworks:

* [RxJava `Observable` & `Single`](https://github.com/ReactiveX/RxJava/) - `com.squareup.retrofit2:adapter-rxjava`
* [RxJava2 `Observable`, `Flowable`, `Single`, `Completable` & `Maybe`](https://github.com/ReactiveX/RxJava/) - `com.squareup.retrofit2:adapter-rxjava2`
* [RxJava3 `Observable`, `Flowable`, `Single`, `Completable` & `Maybe`](https://github.com/ReactiveX/RxJava/) - `com.squareup.retrofit2:adapter-rxjava3`
* [Guava `ListenableFuture`](https://github.com/google/guava/) - `com.squareup.retrofit2:adapter-guava`
* [Java 8 `CompletableFuture`](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html) - `com.squareup.retrofit2:adapter-java8`
* [Kotlin `suspend` functions] - No dependency needed!

Various third-party adapters have been created by the community for other libraries:

 * [Bolts](https://github.com/zeng1990java/retrofit-bolts-call-adapter)
 * [Agera](https://github.com/drakeet/retrofit-agera-call-adapter)
 * [Project Reactor](https://github.com/JakeWharton/retrofit2-reactor-adapter)