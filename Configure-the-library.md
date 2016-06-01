You have a wide spectra of configuration options at your hand with the Atlantis library. Some of them affect the actual behavior of Atlantis, while most of them only affect what and how to respond to (some) HTTP requests.

You inject your configuration into Atlantis when you start it and you can, of course, also set a different configuration to your running Atlantis instance.

When Atlantis then detects a network request targeting the `http://localhost:8080` domain, it will start looking for a matching request definition in your configuration and, if found one, serve a corresponding response.

#### Global configuration

These options affect the actual behavior of the Atlantis library.

* **`request filters`** have the responsibility to match request configurations against a set of input parameters (like urls, headers and alike). They can be written in Java and then either injected from code or referenced from your JSON configuration file.

* **`fallback base url`**, if given, allows Atlantis to fall back on a real world request for those requests which don't have any matching configurations. Atlantis will internally take the value given here and append the corresponding request's `path`, `query` and `fragment` (in that order) and pass this new URL to the world.

#### Request configuration

When looking for a matching request configuration, Atlantis will by default consider the below aspects.

* **`url`** is a mandatory field and is partially matched as:

 * **`scheme`** isn't tested for

 * **`host`** isn't tested for

 * **`port`** isn't tested for

 * **`path`** must match exactly, including case.

 * **`query`** must match exactly-ish, as the query parameters (keys and corresponding values) must be exactly the same, but the order of appearance is ignored, meaning that both `?abc=yes&xyz=no` and `?xyz=no&abc=yes` would contribute to a match, while neither `?abc=yes&xyz=no&extra=yes` nor `?abc=yes` would as they both have too many or too few query parameters.

 * **`fragment`** must match exactly.

* **`method`**, as in HTTP request method, is a mandatory field. If you omit it, Atlantis will understand it as a request with explicitly no method, which no self respecting HTTP client in the world would allow (most would default to "GET", which wouldn't match your configuration). 

* **`headers`** are optional and, if present, are also matched exactly-ish: The request being analyzed is allowed to provide more headers than what is configured to pass the test, as long as all configured headers are present.

When all above criteria are met, the detected request is considered to have a matching configuration and a corresponding response is served. If no matching request configuration could be found, or there is a request but it doesn't have any configured responses, Atlantis defaults to a `404 Not found` response. Would anything go wrong internally, say an unexpected run time exception, then a `500 Internal error` response is served.

Your request configuration could additionally provide:

* **`responses`** which would be a list of response configurations. Technically this can be an empty list, but to make sense you should provide at least one response configuration. You can define more than one too, and provide a custom response filter which would define the logic for which response to serve.

* **`response filter`** to have custom Java logic to pick a response to serve. The default implementation will always return the first response.

#### Response configuration

Atlantis offers the below configuration options for a response:

* **`status code`** is mandatory and defines the response status for the response.

* **`headers`** are optional and describe the served response headers.

* **`mime type`** will be the content type for the response body. It's up to the user (i.e. you) to make sure your content type matches your actual content. Atlantis will not do any validation or so for you.

* **`text`** is an optional convenience field, containing any clear text UTF-8 content for your response body. Atlantis will favor this field when serving a response if both `text` and `asset` is provided.

* **`asset`** is also optional and points to an asset file in your apps context that you wish to return as a byte array content body. This may be any type of file, even a larger JSON file which you just don't want to include directly in the configuration JSON file. Be careful how you pick your `mime` field, though.

* **`delay`** is an optional file that, when given alone, defines the amount of milliseconds to wait before serving the given response. This time is not to be confused with any sort of turn-around times. It is the time Atlantis will idle after a request has been matched, before serving the corresponding response.

* **`max delay`** is also optional. Alone it's ignored, but in conjunction with a `delay` the pair will define a time span. Atlantis will then pick a random delay time within this time span before serving a response.

#### How to define the configurations

Atlantis offers no less than two ways of defining your configurations, suitable for slightly different use cases. Both ways will have the same result, but offer different angles of convenience to you as a developer.

##### JSON based configuration

One way is to [[provide a JSON based asset|JSON-Based-Configuration]], where you simply configure Atlantis, your requests and corresponding responses as a JSON tree.

This approach is convenient when you wish to do the configuration "once and for all" and relatively rarely (well...) change it, e.g. during the early phases of new development, while waiting for the server implementation to mature. This approach also implies a minimal effort from a code perspective as you don't have to write any extra code.

##### Java Object based configuration

The other way is to [[build up a Java `Object` tree|Object-based-configuration]] by programmatically creating a `Configuration` object and `Request` and `Response` objects and attach them as you see fit.

This way is preferable when you only want to define a very small and targeted set of configurations, say during testing, where you want to define a well known targeted response for a well known targeted request.

