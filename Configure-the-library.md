The configuration file is a simple JSON file with a defined pattern. You state what an expected request should look like in terms of a URL, an HTTP request method, any (optional) headers and a desired response.

A full example could look something like this:

```json
{
    "requests": [{
        "headers": "Content-Type: text/plain\nX-Request: custom\n",
        "url": "http://localhost:8080/path/to/resource?abc=yes&xyz=no",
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
            "text": "{\"attr\": \"value\"}"
        }]
    }]
}
```

When the tool detects a network request, it starts looking for corresponding request definitions in your configuration file. It will look for matching:

* **method**, ignoring case ("GET" == "get")

* **url**, partially matched according to:

 * **path** exactly, i.e. the detected request must have a path that says `/path/to/resource` according to above example.

 * **query** exactly-ish, as the query parameters (keys and corresponding values) must be exactly the same, but the order of appearance is ignored, meaning that the detected query could look either like `/path/to/resource?abc=yes&xyz=no` or `/path/to/resource?xyz=no&abc=yes` in order produce a match.

* **headers** exactly-ish. The detected request can have more headers than what is configured in the JSON structure, as long as all configured headers (`Content-Type: text/plain` and `X-Request: custom` in our example) are present.

When all above criteria are met, the detected request is considered to have a match in your configuration file and the first configured response is returned by the tool. If no response exists or no matching request has been configured, the tool defaults to a "404 Not found" response or a "500 Internal error" response, would an unexpected exception take place.

As a lucky coincidence the config file protocol just happens to coincide with the output from [Postman](https://www.getpostman.com/) when downloading a collection as JSON.