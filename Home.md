#### Introduce it to your app
Atlantis is built for Android. You simply add a dependency in your Gradle build script and you're almost ready to go:

```groovy
mockCompile 'com.echsylon.atlantis:atlantis:2.2.0'
```

#### A note on design choices
Atlantis listens for requests targeting `http://localhost:8080`, hence, you somehow need to switch the domain of your app's URLs when running with Atlantis. One way could be by utilizing a designated `buildConfigField`:

```groovy
    defaultConfig {
        applicationId 'my.application.id'
        minSdkVersion 16
        targetSdkVersion 25
        versionCode 1
        versionName '1.0'
        buildConfigField 'String', 'BASE_URL', '"http://api.example/v1"'
    }
    buildTypes {
        mock {
            buildConfigField 'String', 'BASE_URL', '"http://localhost:8080"'
        }
    }
```

This way you don't have to add logic to test for the presence of Atlantis. The below code example would work, out-of-the-box, for both your standard configuration(s) and the `mock` build type:

```java
    URL url = new URL(BuildConfig.BASE_URL + "/path/to/resource");
    HttpURLConnection connection = (HttpURLConnection) url.openConnection();
    ...
```

#### Mock the Internet
You need to define which requests you want to intercept and what mock responses you want to have served for them. You can either do this in a JSON configuration file (suitable during development) or you can create a `Configuration` object in code (suitable for automated testing).

A minimal JSON configuration example could look something like this:

```javascript
{
    "requests": [{
        "url": "/path/to/resource\\?id=[0-9]+",
        "method": "GET",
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
        .addRequest(new MockRequest.Builder()
                .setMethod("GET")
                .setUrl("/path/to/resource\\?id=[0-9]+")
                .addResponse(new MockResponse.Builder()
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
Once you have control over your base URL you inject your "mocked internet" into Atlantis when instantiating it and then just `start()` it. The mock environment then lives until you stop it or the garbage collector reclaims your `Atlantis` instance.

```java
// "config.json" would be the name of the configuration JSON
// file in your apps "assets" folder.
AssetManager assetManager = getAssets();
InputStream inputStream = assetManager.open("config.json");
Atlantis atlantis = new Atlantis(context, inputStream);
atlantis.start();
```

or

```java
// "getConfigurationObject()" would in this example produce
// a configuration object, like shown above.
Configuration config = getConfigurationObject();
Atlantis atlantis = new Atlantis(context, config);
atlantis.start();
```

#### Checking up on Atlantis
If you need to verify which requests have been served by Atlantis (could be interesting in your automated test cases), you can do it like this:

```java
atlantis.setRecordServedRequestsEnabled(true);

// Perform your network requests as your app normally does,
// maybe through Volley, or HttpURLConnection or any other
// HTTP client.
String urlString = BuildConfig.BASE_URL + "/path/to/resource?id=" + 123456;
URL url = new URL(urlString);
HttpURLConnection connection = (HttpURLConnection) url.openConnection();
connection.getResponseCode();

// Stop capturing to prevent distorting your test data.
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
