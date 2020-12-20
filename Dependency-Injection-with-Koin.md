[Koin](https://start.insert-koin.io/) is a dependency injection framework that's used in various places in `kotlin-aws-jamstack`, namely to construct controllers and injectors. I highly recommend reading the documentation for Koin to understand how it and modules work.

There's two places we reference Koin: instantiation and configuration.

# Instantiation

We use Koin to instantiate various classes, and in fact this all occurs in [LambdaHandler](https://github.com/nanodeath/kotlin-aws-jamstack/blob/master/backend/src/main/kotlin/org/jamstack/engine/LambdaHandler.kt). The KoinApplication is constructed [here](https://github.com/nanodeath/kotlin-aws-jamstack/blob/master/backend/src/main/kotlin/org/jamstack/engine/LambdaHandler.kt#L55-L58) and anywhere you see `koin`, we're probably using it to instantiate something nearby.

# Configuration

We configure module bindings in four places:

* [engine singleton bindings](https://github.com/nanodeath/kotlin-aws-jamstack/blob/fdff21a971161c1bf832df406ea00c24bece6448/backend/src/main/kotlin/org/jamstack/engine/LambdaHandler.kt#L30): built-in bindings that are constructed exactly once.
* [engine request bindings](https://github.com/nanodeath/kotlin-aws-jamstack/blob/fdff21a971161c1bf832df406ea00c24bece6448/backend/src/main/kotlin/org/jamstack/engine/LambdaHandler.kt#L44): built-in bindings that are constructed every request.
* [user singleton bindings](https://github.com/nanodeath/kotlin-aws-jamstack/blob/fdff21a971161c1bf832df406ea00c24bece6448/backend/src/main/kotlin/org/jamstack/config/KoinConfig.kt#L17): user bindings that are constructed exactly once.
* [user request bindings](https://github.com/nanodeath/kotlin-aws-jamstack/blob/fdff21a971161c1bf832df406ea00c24bece6448/backend/src/main/kotlin/org/jamstack/config/KoinConfig.kt#L31): user bindings that are constructed every request.

The user bindings are not really special, they're just a convenient place for you to put bindings in a place separately from the core framework, which should make updates down the line easier.

When deciding where to put a binding, ask yourself the following question: do you need to access any request state? If yes, put it in the `user request bindings`, otherwise put it in `user singleton bindings`.