The Atlantis library is made available through JCenter, which is the default repository for Android Gradle projects. This means you don't have to add any extra maven repository to your gradle config, you just need to define your dependency.

```groovy
dependencies {
    compile 'com.echsylon.atlantis:atlantis:1.4.0'
}
```

(Yes, you really should state your desired version explicitly, rather than pointing to the latest release, like above)

#### Starting Atlantis

You "activate" Atlantis by calling a static `start()` method, like so:

```java
mServer = Atlantis.start(context, configAsset, successCallback, errorCallback);
```

This will return an Atlantis instance object to you, which you can use for further analysis of served responses and to stop that particular Atlantis server.

* The **`context`** is used for reading asset files, including the configuration JSON asset. Atlantis will hold on to this context during it's entire life time in order to be able to serve your configured assets. Be careful how you reference the returned instance object, and which context you feed it with, to avoid memory leaks. You can read more on Android and memory leaks in [this](http://android-developers.blogspot.se/2009/01/avoiding-memory-leaks.html) still highly relevant blog post by Romain Guy.

* The **`configAsset`** is the path to the Atlantis configuration JSON file, relative to the `assets` folder. For details see the [configuration Wiki page](https://github.com/echsylon/atlantis/wiki/Configure-the-library).

* The **`successCallback`** and **`errorCallback`** are your (optional) callback implementations. Atlantis will notify you about success or failures during the startup process through these channels. Any runtime issues are delivered as `4xx` or `5xx` network responses.

#### Analyzing runtime activity

As of version 1.1.0 you can also start and stop capturing sessions in Atlantis. When in a capturing session, Atlantis will keep a history stack of served requests. You can then analyze this stack in order to verify the network behavior of your own code in automated test cases.

You use capturing sessions like so:

```java
mServer.startCapturing();

// Perform your network requests as your app normally does,
// maybe through Volley, or HttpURLConnection or any other
// HTTP client.
URL url = new URL("http://localhost:8080/path");
HttpURLConnection connection = (HttpURLConnection) url.openConnection();
connection.getResponseCode();

// Stop capturing to prevent distorting of your test data
// Note that Atlantis will keep the history stack until
// you start a new capturing session.
mServer.stopCapturing();
Stack<Request> history = mServer.getCapturedRequests();

// Verify the history content according to your use case
// be it test code or actual implementation.
assertThat(history.size(), is(1));
```

Atlantis will keep the captured history stack until you start a new session or until you manually clear it by calling the `clearCapturedRequests()` method.

And that's about it! You're ready to go!