#### Introduce it to your app
Atlantis is built for Android. You simply add a Gradle dependency and you're ready to go:

```groovy
compile 'com.echsylon.atlantis:atlantis:2.0.0'
```

#### Mock the Internet
You need to define which requests you want to intercept and what mock response you want to have served for them. You can either do this in a JSON configuration file (suitable during development) or you can create a `Configuration` object runtime (suitable when testing).

A minimal JSON configuration example could look something like this:

```javascript
{
    "requests": [{
        "url": "/path/to/resource\\?id=[0-9]+",
        "method": "get",
        "responses": [{
            "code": 200,
            "phrase": "OK",
            "text": "{\"key\": \"value\"}",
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
                .setMethod("get")
                .setUrl("/path/to/resource\\?id=[0-9]+")
                .setResponse(new Response.Builder()
                        .setBody("{\"key\": \"value\"}")
                        .setStatus(200, "OK")
                        .addHeader("Content-Type", "application/json")
                        .addHeader("Date", "Mon, 14 Nov 2016 11:28:57 GMT")
                        .build())
                .build())
        .build();
```

You can find more technical details for both the JSON and Java API linked in the sidebar.

#### Unleashing Atlantis
Atlantis listens for requests targeting `http://localhost:8080`. Hence, you need to somehow switch the domain of your app's URLs. Typically you would do this by defining different `buildType`s or `flavor`s in your gradle script each of which would define a custom base URL in a designated `buildConfigField`.

Once you have control over your base URL you "activate" the "mocked internet" by calling either of the `Atlantis#start(Context, InputStream)` or `Atlantis#start(Context, Configuration)` methods. The mock environment then lives until you call `Atlantis#stop()` or the garbage collector reclaims your `Atlantis` instance.

```java
// "config.json" would be the name of the configuration JSON
// file in your apps "assets" folder.
AssetManager assetManager = getAssets();
InputStream inputStream = assetManager.open("config.json");
Atlantis atlantis = new Atlantis(context, inputStream);
```

#### Checking up on Atlantis
If you need to verify which requests have been served by Atlantis (could be interesting in your test cases), you can do it like this:

```java
atlantis.setRecordServedRequestsEnabled(true);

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
atlantis.setRecordServedRequestsEnabled(false);
List<MockRequest> history = atlantis.servedRequests();

// Verify the history content as you see fit.
assertThat(history.size(), is(1));
```

#### Straining the beast
When you're no longer interested in serving mock responses, you simply stop Atlantis by calling:

```java
atlantis.stop();
```
