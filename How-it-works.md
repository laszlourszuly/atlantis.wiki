Atlantis is built for Android. You simply add a gradle dependency and you're ready to go:

```groovy
compile 'com.echsylon.atlantis:atlantis:1.5.2'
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
You "activate" Atlantis by calling a static start() method, like so:

```java
// This would be the name of configuration JSON file
// in your apps "assets" folder.
String configAsset = "atlantis_config.json";
mServer = Atlantis.start(context, configAsset, null, null);
```