There are two ways to configure the mock data of Atlantis. One is to write a configuration JSON, which is injected into Atlantis and the other is to build a `Configuration` object from code.

The two approaches have different beneficial properties. The former is convenient when you wish to configure your mock content "once-and-for-all", say like a demo flavor or during early development, and then just run your app, forgetting about the back-end. The latter is maybe more convenient when you temporarily need a known behavior or frequently need to change the behavior, say when unit testing your app.

#### The JSON Configuration File
```javascript
{
    /**
     * Defines a base url for "real" resources. If this attribute is
     * given Atlantis will try to request a real resource from the real
     * world if a given request can't be found in the configuration.
     * This is an incubation feature. Use with caution.
     */
    "fallbackBaseUrl": "http://realurl.com",

    /**
     * Enables means of injecting custom request validation logic to
     * Atlantis. Would you like to have a different filtering behavior
     * for your requests to mock, then you can implement the Request#Filter
     * interface and state your implementations fully qualified name here.
     */
    "requestFilter": "com.myapp.atlantis.filters.MyRequestFilter",

    /**
     * Lists a description of all requests that should be served with
     * mocked responses.
     */
    "requests": [{

        /**
         * Describes the request URL. The default Request#Filter
         * implementation allows you to express your URL's with regular
         * expressions.
         */
        "url": "/path/[a-zA-Z_]+/whatever",

        /**
         * Describes the request method. The default Request#Filter includes
         * the method when searching for requests to serve mocked content.
         */
        "method": "get",

        /**
         * Enables means of injecting logic to pick a mocked response to
         * serve. There are default implementations for this, available to
         * use:
         * 
         * DefaultResponseFilter - will always deliver the first response
         *     defined for any given request.
         * RandomResponseFilter - will deliver a random response from the
         *     defined responses for any given request.
         * SerialResponseFilter - will deliver "the next response" from the
         *     defined responses for any given request.
         */
        "responseFilter": "com.myapp.atlantis.filters.MyResponseFilter",

        /**
         * Describes any mandatory request headers. The default Request#Filter
         * will check for all headers listed here. Order is not matched, nor
         * are regular expressions supported.
         *
         * Meanwhile a dictionary style is recommended, the headers can be
         * expressed in two more ways:
         *
         * As a single string:
         * "headers": "key1:value1 \n key2:value2"
         *
         * As a list of objects:
         * "headers": [{
         *     "key": "my_key",
         *     "value": "my_value"
         * }]
         */
        "headers": {
            "key_one": "value_one",
            "key_two": "value_two"
        },

        /**
         * Lists all mock responses that can be served to the current
         * request.
         */
        "responses": [{

            /**
             * Defines the response code of the response
             */
            "responseCode": {
                "code": 200,
                "name": "OK"
            },

            /**
             * The mime type of the response.
             *
             * This field is deprecated. The mime type of the response
             * should be controlled with the Content-Type header instead.
             */
            "mime": "application/json",

            /**
             * Defines the response content as clear text. No validation
             * is made on whether the content matches any other response
             * definitions (such as a Content-Type header definition).
             */
            "text": "{\"key\": \"value\"}",

            /**
             * Points to an external asset. The asset will be read as a
             * byte array. No further validation is made here either. The
             * asset can be stored in a Android asset resource, in which
             * case this value is to be prefixed with "asset://", or a
             * file somewhere on the file system, in which case it should
             * be prefixed with "file://".
             */
            "asset": "asset://response_1.json",

            /**
             * Describes the response delay metrics. If given, Atlantis
             * will wait for this amount of milliseconds before serving
             * this response. If also the "maxDelay" attribute is given,
             * then Atlantis will wait a random amount of time between
             * "delay" and "maxDelay" before serving this response.
             */
            "delay": 20,
            "maxDelay": 25000,

            /**
             * Defines the headers to deliver along the served response.
             * The same rules apply for response header definitions as
             * for the request headers.
             */
            "headers": {
                "my_key_1": "my_value_1",
                "my_key_2": "my_value_2"
            }
        }]
    }]
}
```

#### The Java Configuration Object
```java
Configuration configuration = new Configuration.Builder()
        .withRequestFilter(new CustomRequestFilter())
        .withFallbackBaseUrl("http://api.service.com")
        .withRequest(new Request.Builder()
                .withUrl("/path/to/resource")
                .withMethod("get")
                .withResponseFilter(new RandomResponseFilter())
                .withResponse(new Response.Builder()
                        .withStatus(200, "OK")
                        .withMimeType("application/json")
                        .withContent("{}")
                        .build()))
                .withResponse(new Response.Builder()
                        .withStatus(404, "Not found")
                        .withMimeType("text/plain")
                        .withContent("Couldn't find the resource")
                        .build())
                .build())
        .build();
```