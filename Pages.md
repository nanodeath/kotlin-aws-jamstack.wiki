You'll have at least several .html files that you need to render. To do that, you'll want to create new Pages.

In the `frontend` module, there's a `pages` package containing Homepage.kt that you can copy. The most basic page might look like this:

```kotlin
fun Site.basicPage() = object : Page(this) {
    override fun HTML.apply() {
        // generate HTML
    }
}
```

This will render a completely blank page, since the `apply` implementation is empty.

Use kotlinx.html ([documentation](https://github.com/kotlin/kotlinx.html/wiki)) to render the HTML you want. `Streaming` mode doesn't make sense, so check the "DOM trees"-related documentation.

Once you create a page, you need to tell the application to render it and where you want it rendered. In `Application.kt` you'll want to invoke your new extension function (Page) and then `writeTo` the file you want.