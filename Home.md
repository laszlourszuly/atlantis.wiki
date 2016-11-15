#### Introduce it to your app
Atlantis is built for Android. You simply add a Gradle dependency and you're ready to go:

```groovy
compile 'com.echsylon.atlantis:atlantis:1.5.3'
```

#### Mock the Internet
You need to define which requests you want to intercept and what mock response you want to serve to them. You can either do this in a JSON configuration file (suitable during development) or you can create a `Configuration` object runtime (suitable when testing).

A minimal JSON configuration example could look something like this:

```javascript
{
    "requests": [{
        "url": "/path/to/resource\\?id=[0-9]+",
        "method": "get",
        "responses": [{
            "text": "{\"key\": \"value\"}",
            "responseCode": {
                "code": 200,
                "name": "OK"
            },
            "headers": {
                "Content-Type": "application/json",
                "Date": "Mon, 14 Nov 2016 11:28:57 GMT"
            }
        }]
    }]
}
```

The same example built in Java would look like this:
```java
Configuration config = new Configuration.Builder()
        .withRequest(new Request.Builder()
                .withUrl("/path/to/resource\\?id=[0-9]+")
                .withMethod("get")
                .withResponse(new Response.Builder()
                        .withContent("{\"key\": \"value\"}")
                        .withStatus(200, "OK")
                        .withHeader("Content-Type", "application/json")
                        .withHeader("Date", "Mon, 14 Nov 2016 11:28:57 GMT")
                        .build())
                .build())
        .build();
```

You can find some documentation on the JSON [[here|JSON-Configuration-File]] and some JavaDoc [here](http://echsylon.github.io/atlantis/javadoc/index.html).

#### Unleashing Atlantis
Atlantis listens for requests targeting `http://localhost:8080`. Hence, you need to somehow switch the domain of your app's URLs. Typically you would do this by defining different `buildType`s or `flavor`s in your gradle script each of which would define a custom base URL in a designated `buildConfigField`.

Once you have control over your base URL you "activate" Atlantis by calling a static `start()` method, like so:

```java
// This would be the name of configuration JSON file
// in your apps "assets" folder.
String configAsset = "atlantis_config.json";
mServer = Atlantis.start(context, configAsset, null, null);
```

This returns an Atlantis instance to you, which you can use for further analysis of served responses etc. There is a similar `start()` method that takes a `Configuration` object instead of an asset name as well.

#### Checking up on Atlantis
If you need to verify which requests have been served by Atlantis (could be interesting in your test cases), you can do it like this:

```java
mServer.startCapturing();

// Perform your network requests as your app normally does,
// maybe through Volley, or HttpURLConnection or any other
// HTTP client.
String urlString = String.format("%s/path/to/resource?id=%d",
        BuildConfig.BASE_URL, 123456);
URL url = new URL(urlString);
HttpURLConnection connection = (HttpURLConnection) url.openConnection();
connection.getResponseCode();

// Stop capturing to prevent distorting of your test data
// Note that Atlantis will keep the history stack until
// you start a new capturing session.
mServer.stopCapturing();
Stack<Request> history = mServer.getCapturedRequests();

// Verify the history content according to your use case
// be it test code or actual implementation.
assertThat(history.size(), is(1));
```

#### Straining the beast
When you're no longer interested in serving mock responses, you simply stop Atlantis by calling:

```java
mServer.stop();
```
