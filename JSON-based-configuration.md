The Atlantis configuration file is a simple JSON file with a well defined pattern. By a "lucky coincidence" the configuration protocol just happens to overlap with the output from [Postman](https://www.getpostman.com/) when downloading a collection as JSON from it. The Postman output is also enough for a bare minimum configuration.

#### The JSON configuration tree

A full example of the Atlantis configuration file could look something like this:

```json
{
    "requestFilter": "com.myapp.CustomRequestFilter",
    "fallbackBaseUrl": "http://api.service.com",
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


#### A short note on header configuration

All headers; in request- as well as in response configurations, can be defined in three different ways:

* As a single '\n' separated string (keys and values are separated by ':'). This is how Postman will export headers for requests:
>     "headers": "X-Header-1: value-1\nX-Header-2: value-2"

* As an array of objects with "key" and "value" attributes. This is also Postman style output, but for responses:
>     "headers": [{
>         "key": "X-Header-1",
>         "value": "value-1"
>     }]

* And finally as a JSON dictionary, which is what normal people would expect:
>     "headers": {
>         "X-Header-1": "value-1"
>     }

Atlantis support all above formats and will internally convert them to a dictionary (a Java `HashMap<String, String>` to be more specific).