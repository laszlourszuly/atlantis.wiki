The configuration file is a simple JSON file with a known pattern. You simply state how a request looks like in terms of a URL, an HTTP request method and headers and - of course - a desired response.

As a lucky coincidence the config file protocol just happens to coincide with the output from Postman when downloading a collection as JSON.

A full example could look something like this:

```json
{
    "requests": [{
        "headers": "Content-Type: text/plain\nX-Request: custom\n",
        "url": "http://localhost:8080/path/to/resource?query=yes",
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