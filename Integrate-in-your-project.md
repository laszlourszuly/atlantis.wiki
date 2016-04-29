The Atlantis library is made available through JCenter, which is the default repository for Android Gradle projects. You simply add an entry in the `dependencies` section in your `build.gradle` file, like so:

```groovy
dependencies {
    compile 'com.echsylon.atlantis:atlantis:1.0.1'
}
```

You activate and de-activate the tool by calling a static `start()` or `shutdown()` methods, like so:

```java
Atlantis.start(context, hostName, port, configAssetName, successCallback, errorCallback);
```

* The **`context`** is only used to read the content of the `configAssetName` asset. Atlantis will not hold a long lasting reference to it.

* The **`hostName`** is exactly the host name and nothing else (the `"localhost"` part in `"http://localhost/whatever/path?with=query"`). Failing to give a proper host name will produce runtime exceptions.

* The range for valid **`port`** numbers is between 0 and 65535 inclusive.

* The **`configAssetName`** is the path to the Atlantis configuration JSON file, relative to the `assets` folder. For details see the [configuration Wiki page](https://github.com/echsylon/atlantis/wiki/Configure-the-library).

* The **`successCallback`** and **`errorCallback`** are your (optional) callback implementations. Atlantis will notify you about success or any failures during the startup process through these channels. Any runtime issues are delivered as `4xx` or `5xx` network responses.

And that's it! You're ready to go!
