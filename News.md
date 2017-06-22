## Version 2.4.1

* Fixes an internal settings merge issue.
 
## Version 2.4.0

* Expands the responsibilities of the `settings` infrastructure. It's now also responsible for holding any custom `TokenHelper`, `TransformationHelper`, `RequestFilter` and `ResponseFilter` definitions. Also the `fallbackBaseUrl` has moved in here. See the [[JSON API|JSON-Configuration-File]] for further details.

* Enables means to override any `settings` at a much finer granular level. You can now override the global `settings` at both request as well as response level by simply re-defining them in the settings object at the corresponding level. See the [[JSON API|JSON-Configuration-File]] for further details.

## Version 2.3.12

* Fixes an occasional content reading crash bug. Atlantis crashed miserably when trying to read a content body shorter than 7 characters, but not any more.

## Version 2.3.11

* Fixes a broken fallback flow. A response fetched from the real world and then "mockified" didn't have a proper content reader attached to it when it was passed to the `TokenHelper` and `TransformationHelper` implementations.

* Fixes broken gzip content handling. In the beginning of time Atlantis was written to operate on JSON data only. In that effort content was internally handled as Strings. Later on Atlantis was refactored to operate on byte arrays, but at some code points there was still a few unfortunate `byte[]` <-> `String` back-and-forth conversions, which unintentionally distorted any encoded content.

## Version 2.3.6

* Fixes too eager Atlantis started state flags; Atlantis claimed to be up and running when it in fact wasn't really so at the time being.

## Version 2.3.5

* Fixes token helper bug. Prior to this version the configured mock request (e.g. `url = "/path?id=.*"`) was passed to the token helper implementation rather than the actual intercepted request (i.e. `url = "/path?id=1234"`)

* Fixes a mock response body bug. The body content wasn't served properly (or at all).

## Version 2.3.4

* Fixes mock response header JSON parsing.

* Allows omitting the "fallbackBaseUrl" JSON attribute. Prior to this fix Atlantis would crash if omitting said attribute. A known workaround would be to set an empty string value if no fallback behavior was desired.

## Version 2.3.3

* Fixes `NullPointerException` crash when serving empty mock response body.

## Version 2.3.2

* Fixes mock response body parsing bug. Prior to this fix, the mock response "source" was wrongfully returned instead of the body.

## Version 2.3.1

* Fixes SettingsManager JSON parse bug

## Version 2.3.0

* Exposes a feature where you can tell Atlantis to skip real world responses (when recording such) that return with an HTTP error status. The added benefit is that your app is allowed to retry a request, if you have such features implemented. This skipping setting is applied to the Atlantis instance directly, not through a configuration you inject. It's reflected in the [Atlantis Extra](https://github.com/echsylon/atlantis-extra) UI as well, allowing you to turn it on or off as your app is running.

* Fixes bug where multiple headers with the same key weren't propagated properly to the real world (when allowing to do so).

## Version 2.2.0

* Adds the `TokenHelper` feature. You can now define your own set of tokens and evaluate them runtime to serve even more dynamic mock content. Extra interesting when considering dates and times.

* Adds the `TransformationHelper` feature. This enables you to adjust data when a request is relayed to a real world server. Given your application you may want to switch the base URL of a `Location` header from "http://localhost:8080" to, say, "https://api.myservice.com" on the way out and vice versa when serving the recorded response.

* Exposes alternative constructors for the `Configuration`, `MockRequest` and `MockResponse` `Builder`s. You can now create a builder from an existing instance of the corresponding object and set alternative values to it. The `Builder` will then create a new instance with the copied values.

## Version 2.1.1

* Fixes an internal JSON parsing bug.

## Version 2.1.0

* Exposes a setting controlling whether to follow redirects or not.
* Exposes means of setting default headers and settings. These defaults will be applied to all mock responses. The added benefit is that you don't have to configure the same metrics over-and-over, for all responses but can do so once on a root level. A mock response configuration will always have precedence over defaults, however.
* Fixes a content body write bug.

## Version 2.0.2

* Fixes a content body reading related bug.

## Version 2.0.1

* Bug fixes
* Moves the [Atlantis Extra](https://github.com/echsylon/atlantis-extra) and [Atlantis Sample](https://github.com/echsylon/atlantis-demo) projects to repositories of their own.

## Version 2.0.0

This version marks the second heart-beat of the Atlantis project.

* The backend of Atlantis has changed fundamentally. Previously Atlantis was relying on [NanoHttpd](https://github.com/NanoHttpd/nanohttpd), but is now using its own `ServerSocket` implementation. This may be seen as a bold move, but in the long run it offers more in-house control and enables features that simply weren't feasible to achieve with the old implementation.

* The 2.0 branch is not compatible with the 1.0 branch API. The 1.0 branch will be maintained for some time, but only for reported bug fixes, hence, no 1.7.x version should be expected.

## Older versions

These are the dark ages. We don't talk about the dark ages. The really curious reader may check the commit or tag history for details.
