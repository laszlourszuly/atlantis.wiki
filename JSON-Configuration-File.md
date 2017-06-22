```javascript
{
    /**
     * Enables means of injecting custom request validation logic to
     * Atlantis. Would you like to have a different filtering behavior
     * for your requests to mock, then you can implement the Request#Filter
     * interface and state your implementations fully qualified name here.
     */
    "requestFilter": "com.myapp.atlantis.filter.MyRequestFilter",

    /**
     * Enables means of injecting custom token management logic to
     * Atlantis. Token helpers must implement the Atlantis#TokenHelper
     * interface. Atlantis itself doesn't define any token notation.
     * That's up to the user to define and maintain.
     */
    "tokenHelper": "com.myapp.atlantis.token.MyTokenHelper",

    /**
     * Enables means of injecting custom request transformation logic to
     * Atlantis. This feature is only interesting when having a fallback
     * base URL defined (see response "settings" attribute) and there is
     * a need to change some values, e.g. a "Host" or "Location" headers.
     * Consider the "Location" header example where the app will use the
     * header value for further requests, then the base URL of the header
     * value also needs to be changed from "https://api.service.com/..."
     * to "http://localhost:8080" in order to further serve mock responses
     * for it as well.
     */
    "transformationHelper": "com.myapp.atlantis.transformation.MyTransformationHelper",

    /**
     * Enables means of configuring settings that will be applied to
     * all requests and responses. If a request or response re-defines
     * a particular setting, then that setting will be honored instead.
     * This attribute follows the exact same pattern as described for
     * the response settings attribute below.
     */
    "defaultSettings": {
    },

    /**
     * Enables means of configuring headers that will be applied to all
     * responses. If a mock response re-defines a particular header, then
     * that header will be honored instead. This configuration follows the
     * exact same patterns and rules as described for the response headers
     * attribute below.
     */
    "defaultResponseHeaders": {
    },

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
        "method": "GET",

        /**
         * Describes any mandatory request headers. By default Atlantis will
         * check for all headers listed here. Order is not matched, nor are
         * regular expressions supported.
         *
         * Meanwhile a dictionary (-ish) style is recommended, the headers
         * can be expressed in two more ways:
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
            "key_two": "value_two, value_three"
            "key_four": [
                "value_four",
                "value_five",
                "value_six"
            ]
        },

        /**
         * Enables means of configuring settings that will be applied to
         * all responses for this request. If a response re-defines a
         * particular setting, then that setting will be honored instead.
         * This attribute follows the exact same pattern as described for
         * the response settings attribute below.
         */
        "settings": {
        },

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
        "responseFilter": "com.myapp.atlantis.filter.MyResponseFilter",

        /**
         * Lists all mock responses that can be served to the current request.
         */
        "responses": [{

            /**
             * Defines the response code of the response.
             */
            "code": 200,

            /**
             * Defines the corresponding response phrase.
             */
            "phrase": "OK",

            /**
             * Defines the response content body. This can either be an
             * "asset://..." reference, a "file://..." path or clear text.
             * No validation is made whether the content matches any other
             * response metrics (such as a "Content-Type" header etc).
             * Atlantis will add a "Content-Length" header, unless you have
             * already added one manually, in which case your header will
             * be honored.
             */
            "text": "{\"key\": \"value\"}",

            /**
             * Defines the headers to deliver along the served response.
             * The same rules apply for response header definitions as
             * for the request headers.
             */
            "headers": {
                "my_key_1": "my_value_1",
                "my_key_2": "my_value_2"
            },

            /**
             * Defines the physical characteristics of the response.
             * These values will mock the actual "server behavior" as
             * in *how* the actual response bytes are delivered; how
             * slow the server is, and in the future; how stable the
             * connection is.
             */
            "settings": {
                /**
                 * Defines a base url for "real" resources. If this attribute is
                 * given Atlantis will try to request a real resource from the real
                 * world if a given request can't be found in the configuration.
                 */
                "fallbackBaseUrl": "http://realurl.com",

                /**
                 * Constrains whether redirects should be followed
                 * automagically or not. Default is true.
                 */
                "followRedirects": "true",

                /**
                 * Defines the number of bytes of the response body to
                 * send before pausing as defined below. Defaults to
                 * Long.MAX_VALUE.
                 */
                "throttleByteCount": "2400",

                /**
                 * Describes the response delay metrics. If given,
                 * Atlantis will pause for this amount of milliseconds
                 * before it continues serving the above stated amount
                 * of bytes from the response body. If also the
                 * "throttleMaxDelayMillis" attribute is given, then a
                 * random amount of time between these two will be the
                 * delay.
                 */
                "throttleMinDelayMillis": "100",
                "throttleMaxDelayMillis": "2500"
            }
        }]
    }]
}
```
