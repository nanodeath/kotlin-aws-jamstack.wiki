You don't _have_ to change any of the built-in names, of course, but you might want to anyway.

# Build System

* In the root `build.gradle.kts`, the root project is named `kotlin-aws-jamstack`.

# Backend Module

* In `build.gradle.kts`:
  * the `group` is given as `org.jamstack`.
  * the `proguard` task mentions `org.jamstack`.
* The entire source tree is under the `org.jamstack.**` namespace.

# Frontend Module

* In `build.gradle.kts`, the `group` is given as `org.jamstack`.

# CDK Module

* In `JamApp.kt`, the id of the main stack is `KotlinAwsJamStack`.
* The entire source tree is under the `org.jamstack.**` namespace.

---

There are a few other references to the name "jamstack" scattered about, but the ones above are the main ones and the most interesting ones to change.