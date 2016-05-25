The Atlantis configuration file is a simple JSON file with a well defined pattern. You simply state what an expected request should look like in terms of a URL, an HTTP request method, any (optional) headers and a desired response.

As a "lucky coincidence" the configuration protocol just happens to also overlap with the output from [Postman](https://www.getpostman.com/) when downloading a collection as JSON from it.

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

When you're done configuring, you just copy the configuration file to the assets folder of your app and provide the file name (relative to the assets folder) as you initialize Atlantis.

When Atlantis detects a network request targeting the `http://localhost:8080` domain, it will start looking for a matching request definition in your configuration and, if found one, it will serve the corresponding response. 

#### Request configuration

When looking for a matching request configuration, Atlantis will consider these aspects:

* **`url`** is a mandatory field and is partially matched as:

 * **`scheme`** isn't tested for

 * **`host`** isn't tested for

 * **`port`** isn't tested for

 * **`path`** must match exactly, including case.

 * **`query`** must match exactly-ish, as the query parameters (keys and corresponding values) must be exactly the same, but the order of appearance is ignored, meaning that both `?abc=yes&xyz=no` and `?xyz=no&abc=yes` would contribute to a match, but neither `?abc=yes&xyz=no&extra=yes` nor `?abc=yes` would.

 * **`fragment`** must match exactly.

* **`method`** as in HTTP request method ("GET", "POST", ...). This field is mandatory in your configuration file. If you omit it, Atlantis will understand it as a request with explicitly no method, which no self respecting HTTP client in the world would allow (most would default to "GET", which wouldn't match your configuration). 

* **`headers`** are optional and, if present, are also matched exactly-ish: The request being analyzed is allowed to provide more headers than what is configured in the configuration file, as long as all configured headers are present.

When all above criteria are met, the detected request is considered to have a matching configuration. If no response exists or no matching request configuration could be found, Atlantis defaults to a `404 Not found` response. Would anything go wrong internally, say an unexpected exception, then a `500 Internal error` response is served.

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