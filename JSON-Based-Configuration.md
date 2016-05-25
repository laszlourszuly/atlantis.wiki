The Atlantis configuration file is a simple JSON file with a well defined pattern. You simply state what an expected request should look like in terms of a URL, an HTTP request method, any (optional) headers and a desired response.

By a "lucky coincidence" the configuration protocol just happens to overlap with the output from [Postman](https://www.getpostman.com/) when downloading a collection as JSON from it.

A full example of the Atlantis configuration file could look something like this:

```json
{
    "requestFilter": "com.myapp.CustomRequestFilter",
    "requests": [{
        "url": "/path?abc=yes&xyz=no#phunny-fragment",
        "method": "GET",
        "headers": {
            "Content-Type": "text/plain",
            "X-Request": "custom"
        },
        "responseFilter": "com.myapp.CustomResponseFilter",
        "responses": [{
            "responseCode": {
                "code": 200,
                "name": "OK"
            },
            "headers": {
                "X-Header-1": "value1",
                "X-Header-2": "value2"
            },
            "delay": 1000,
            "maxDelay": 12000,
            "mime": "application/json",
            "text": "{\"attr\": \"value\"}"
        }]
    }]
}
```


##### A short note on header configuration

All headers; in request- as well as in response configurations, can be defined in three different ways:

* As a single '\n' separated string (keys and values are separated by ':'). This is how Postman will export headers for requests:
>     "headers": "X-Header-1: value-1\nX-Header-2: value-2"

* As an array of objects with "key" and "value" attributes. This is also Postman style, but for responses:
>     "headers": [{
>         "key": "X-Header-1",
>         "value": "value-1"
>     }]

* And finally as a JSON dictionary, which is what normal people would expect:
>     "headers": {
>         "X-Header-1": "value-1"
>     }

#### Response configuration

When serving a mocked response, Atlantis will currently pick the first response configuration for a matched request and return it. The configuration will be read as:

* **`responseCode`** as the HTTP status of the response.

* **`headers`** as the response headers (same configuration options apply as for requests).

* **`mime`** will be the content type of the response body.

* **`text`** is a convenience field, containing any clear text UTF-8 content for your response body. This field takes precedence if both `text` and `asset` is provided.

* **`asset`** points to an asset file in your app resources that you wish to return as a byte array content body. This may be any type of file, even a larger JSON file which you just don't want to include directly in the configuration file. Be careful how you pick your `mime` field, though.