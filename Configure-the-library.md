There are no less than two ways to configure your Atlantis request/response mappings, both being suitable for slightly different use cases.

One way is to provide a JSON based asset, where you simply configure your requests and corresponding responses as a JSON tree. This approach is convenient when you wish to do the configuration "once and for all" and relatively rarely (well...) change it, e.g. during the early phases of new development, while waiting for the server implementation to mature (given that the API itself is somewhat mature). This approach also implies a minimal effort from a code perspective as you don't have to create a lot of objects from code.

[Link to JSON based configuration Wiki page](https://github.com/echsylon/atlantis/wiki/JSON-Based-Configuration)

The other way is to build up a Java `Object` tree by programmatically creating `Request` and `Response` objects and attach them as you see fit. This way is preferable when you only want to define a very small and targeted set of configurations, say during testing, where you, in your test case, want to define a well known response for a well known request and verify that particular behavior of your app.

[Link to `Object` based configuration Wiki page]()
