##Version 2.0 has been released!

There are some significant changes under the hood in this release;

* The 2.0 branch is not compatible with the 1.0 branch API. The 1.0 branch will be maintained for some time, but only for bug fixes, hence, no 1.7.x version should be expected.

* The third party local web server has been replaced with a custom implementation. This allows for much more control over *how* the mocked content is delivered. Soon we will see settings for simulating dropped connections,
slow network etc.

* Parts of the public API has changed. This is mainly a result of a clean-up effort.

* A helper layer - [`Atlantis Extra`](https://github.com/echsylon/atlantis-extra) - has been created, which takes responsibility for hosting a runtime environment for Atlantis. The practical meaning of this is that you no longer have to hold the `Atlantis` instance in a long living context, such a custom `Application` object or a `Service`. That is now taken care of for you.

* The sample application, which previously was included in this project, has found [a new home](https://github.com/echsylon/atlantis-demo) and is now using the `Atlantis Extra` layer instead.

Check out the "Reference" section in the side bar for the technical documentation, and the "HowTo" section for updated examples.

Feel free to raise a ticket for any bugs, feature requests or just a topic you'd like to discuss.