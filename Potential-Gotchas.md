The provided settings make sense for development, but some are somewhat dangerous for production.

# Stacktraces

:oncoming_police_car: By default, stacktraces are returned in AJAX responses if there's an exception. This behavior happens [here](https://github.com/nanodeath/kotlin-aws-jamstack/blob/a203baaba8187c662d65bc7711eed28f78bf393a/backend/src/main/kotlin/org/jamstack/engine/Utils.kt#L25) if the `RETURN_STACKTRACES` stage variable is set to true. However, it's _always_ set to true in the [CDK definition](https://github.com/nanodeath/kotlin-aws-jamstack/blob/a203baaba8187c662d65bc7711eed28f78bf393a/cdk/src/main/java/org/jamstack/BackendStack.kt#L28).

If you don't want stacktraces sent back to your users when exceptions occur, you'll need to modify that behavior.

Simplest option would be to delete the entire line:
```kotlin
.deployOptions(StageOptions.builder().variables(mapOf("RETURN_STACKTRACES" to "true")).build())
```

Or you may conditionally map it to true based on whether it's a development environment or not.