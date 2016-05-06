The configuration file is a simple JSON file with a defined pattern. You state what an expected request should look like in terms of a URL, an HTTP request method, any (optional) headers and a desired response.

A full example could look something like this:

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

 * **`scheme`** not matched against

 * **`host`** not matched against

 * **`port`** not matched against

 * **`path`** is matched exactly, i.e. the detected request must have a path that says `/path/to/resource` according to above example

 * **`query`** is matched exactly-ish, as the query parameters (keys and corresponding values) must be exactly the same, but the order of appearance is ignored, meaning that both `/path/to/resource?abc=yes&xyz=no` and `/path/to/resource?xyz=no&abc=yes` would contribute to a match

 * **`fragment`** is matched exactly

* **`headers`** are optional and, if present, are also matched exactly-ish. The request being analyzed is allowed to provide more headers than what is configured in the configuration file, as long as all configured headers (`Content-Type: text/plain` and `X-Request: custom` in our example) are present.

When all above criteria are met, the detected request is considered to have a matching configuration. If no response exists or no matching request configuration could be found, the tool defaults to a `404 Not found` response. Would anything go wrong internally, say an unexpected exception, then a `500 Internal error` response is served.

#### Response configuration

When serving a mocked response, Atlantis will currently pick the first response configuration for a matched request and return it. The configuration will be read as:

* **`responseCode`**, the HTTP status code with a corresponding description

* **`headers`**, the list of key/value pairs

* **`mime`**, the content type of your response body

* **`text`**, a convenience field containing any clear text UTF-8 content for your response

* **`asset`** points to the asset file in your app you wish to return as a byte array content. This may be any type of file, even a larger json file you just don't want to include directly in the configuration file. Be careful how you pick your `mime` field above.

Would your configuration provide both a `text` field and an `asset` field, then the `text` field would gain precedence.

As a lucky coincidence the config file protocol just happens to coincide with the output from [Postman](https://www.getpostman.com/) when downloading a collection as JSON.