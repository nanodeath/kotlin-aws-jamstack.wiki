Controllers are classes that implement the [`Controller`](https://github.com/nanodeath/kotlin-aws-jamstack/blob/master/backend/src/main/kotlin/org/jamstack/engine/Controller.kt) interface and produce APIGateway-compatible responses.

# Defining the Controller

Let's take a look at the provided ClockController, pasted in its entirety below:

```kotlin
package org.jamstack

import com.amazonaws.services.lambda.runtime.events.APIGatewayProxyResponseEvent
import kotlinx.serialization.Serializable
import kotlinx.serialization.encodeToString
import kotlinx.serialization.json.Json
import org.jamstack.engine.Controller
import software.amazon.awssdk.http.HttpStatusCode
import java.time.Clock
import java.time.format.DateTimeFormatter

@Serializable
data class ClockResponse(val human: String, val unixTimeMs: Long)

/**
 * Sample controller that returns the current time. It does not use the request object.
 */
class ClockController(
    private val clock: Clock
) : Controller {
    override fun invoke(): APIGatewayProxyResponseEvent {
        val time = clock.instant()
        val response = ClockResponse(DateTimeFormatter.ISO_INSTANT.format(time), time.toEpochMilli())
        return APIGatewayProxyResponseEvent()
            .withBody(Json.encodeToString(response))
            .withStatusCode(HttpStatusCode.OK)
    }
}
```

For the class itself, notice that the `invoke` function doesn't allow for any arguments. Any kind of context you need will need to be passed into the constructor. In this case, only a `Clock` needs to be provided; this makes it easier to use dependency injection in tests. You can also inject the request object here, as `ReverseStringController` does.

The returned `APIGatewayProxyResponseEvent` object must have at least a status code set, and you typically want to set the body as well (the text returned to the caller).

# Telling Koin how to instantiate the controller

Koin is our dependency injection framework that constructs most of our instances and knows how to fetch and inject the dependencies a particular class needs.

You have to create an explicit binding in Koin to tell it about your controller. (We could possibly do this automagically, but that kind of scan tends to hurt cold start performance).

Navigate to your [`KoinConfig`](https://github.com/nanodeath/kotlin-aws-jamstack/blob/master/backend/src/main/kotlin/org/jamstack/config/KoinConfig.kt) file and add your controller to `configureRequestBindings`. These are re-instantiated on every request, which is typically needed because constructor injection is the primary way to load context into your controllers.

> Since ClockController doesn't actually take inputs, it technically could go in `configureSingletonBindings`, but the vast majority of controllers _will_ take inputs, so that's why it's in `configureRequestBindings`.

You can read up on how Koin modules work on [their docs](https://doc.insert-koin.io/#/koin-core/definitions).

# Mapping a URL to your controller

Lastly, you have to tell the engine when to invoke your controller.

Navigate to [RouteConfig](https://github.com/nanodeath/kotlin-aws-jamstack/blob/master/backend/src/main/kotlin/org/jamstack/config/RouteConfig.kt) and update the `configure` method with a new mapping (using `add`) that maps a URL to a controller. While optional, you'll probably want to define interceptors that postprocess the response from the controller to do things like add headers. In particular, you'll need to add CORS headers to ensure your static site can hit your API Gateway endpoint.

# Summary

That's it.

1. Create your controller.
2. Tell Koin about your controller.
3. Add a route to your controller.