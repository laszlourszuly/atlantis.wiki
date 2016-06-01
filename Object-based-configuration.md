The Atlantis library offers means of building up a configuration from Java objects. At your hands you have the root `Configuration.Builder` class, the `Request.Builder` class and the `Response.Builder` class. They implement a construction pattern which resembles very much the [Builder Pattern](https://en.wikipedia.org/wiki/Builder_pattern).

You could build a Java configuration like this:

```java
Configuration configuration = new Configuration.Builder()
        .withRequestFilter(new CustomRequestFilter())
        .withFallbackBaseUrl("http://api.service.com")
        .withRequest(new Request.Builder()
                .withUrl("/path/to/resource")
                .withMethod("get")
                .withResponseFilter(new RandomResponseFilter())
                .withResponse(new Response.Builder()
                        .withStatus(200, "OK")
                        .withMimeType("application/json")
                        .withContent("{}")))
                .withResponse(new Response.Builder()
                        .withStatus(404, "Not found")
                        .withMimeType("text/plain")
                        .withContent("Couldn't find the resource")));
```

And then simply inject it in Atlantis, either during start up:

```java
mServer = Atlantis.start(context, configuration, null, null);
```

or on an already running instance:

```java
mServer.setConfiguration(context, configuration);
```

For the complete set of features, see the [JavaDoc](http://echsylon.github.io/atlantis/javadoc/index.html).