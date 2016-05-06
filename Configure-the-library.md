The Atlantis configuration file is a simple JSON file with a well defined pattern. You simply state what an expected request should look like in terms of a URL, an HTTP request method, any (optional) headers and a desired response.

As a "lucky coincidence" the configuration protocol just happens to overlap with the output from [Postman](https://www.getpostman.com/) when downloading a collection as JSON from it.

A full example of the Atlantis configuration file could look something like this:

```json
{
    "requests": [{
        "headers": "Content-Type: text/plain\nX-Request: custom\n",
        "url": "http://localhost:8080/path/to/resource?abc=yes&xyz=no#my-phunny-fragment",
        "method": "GET",
        "responses": [{
            "responseCode": {
                "code": 200,
                "name": "OK"
            },
            "headers": [{
                "key": "X-Header-1",
                "value": "value1"
            }, {
                "key": "X-Header-2",
                "value": "value2"
            }],
            "mime": "application/json",
            "text": "{\"attr\": \"value\"}",
            "asset": "mySong.mp3"
        }]
    }]
}
```

When Atlantis detects a network request targeting the `http://localhost:8080` domain, it will start looking for any matching request definitions in your configuration file and if found one, it will return a corresponding response. 

#### Request configuration

When looking for a matching request configuration, Atlantis will consider these aspects:

* **`method`** as in HTTP request method ("GET", "POST", ...). This field is mandatory in your configuration file. If you omit it, Atlantis will understand it as a request with explicitly no method, which no self respecting HTTP client in the world would allow (most would default to "GET", which wouldn't match your configuration). 

* **`url`** is also mandatory and partially matched according to:

 * **`scheme`** isn't matched against.

 * **`host`** isn't matched against.

 * **`port`** isn't matched against.

 * **`path`** is matched exactly, i.e. the detected request must have a path that says `/path/to/resource` according to above example.

 * **`query`** is matched exactly-ish, as the query parameters (keys and corresponding values) must be exactly the same, but the order of appearance is ignored, meaning that both `/path/to/resource?abc=yes&xyz=no` and `/path/to/resource?xyz=no&abc=yes` would contribute to a match.

 * **`fragment`** is matched exactly.

* **`headers`** are optional and, if present, are also matched exactly-ish. The request being analyzed is allowed to provide more headers than what is configured in the configuration file, as long as all configured headers (`Content-Type: text/plain` and `X-Request: custom` in our example) are present.

When all above criteria are met, the detected request is considered to have a matching configuration. If no response exists or no matching request configuration could be found, Atlantis defaults to a `404 Not found` response. Would anything go wrong internally, say an unexpected exception, then a `500 Internal error` response is served.

#### Response configuration

When serving a mocked response, Atlantis will currently pick the first response configuration for a matched request and return it. The configuration will be read as:

* **`responseCode`** as the HTTP status of the response.

* **`headers`** as a list of key/value pairs to set as response headers.

* **`mime`** will be the content type of the response body.

* **`text`** is a convenience field, containing any clear text UTF-8 content for your response body. This field takes precedence if both `text` and `asset` is provided.

* **`asset`** points to a asset file in your app resources you wish to return as a byte array content body. This may be any type of file, even a larger JSON file you just don't want to include directly in the configuration file. Be careful how you pick your `mime` field, though.