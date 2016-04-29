The library is developed in Android Studio, which in turn relies on the Gradle build system. To build the Atlantis library from source you simply issue the following command from your favorite terminal:

```groovy
./gradlew clean assemble
```

The output archives of the library are then to be found in the `{PROJ_ROOT}/library/build/outputs/aar` directory for Android archives and `{PROJ_ROOT}/library/build/outputs/jar` directory for Java archives.

There are several built Java archives, most of them self explanatory by their names, with the exception for the "fat" archive, maybe. The "fat" archive contains all it's internal dependencies as well, which means that you won't need to satisfy those constraints from your own app. Note, though, that if your app itself has dependencies to the same libraries, you will get naming conflicts if using the "fat" JAR.

There is also a set of tests for the project. You can run the entire suite by issuing the following command from the same (or any other) favorite terminal:

```
./gradlew clean test
```

Make sure you have a device connected or an emulator running.

Any test results are found in the `{PROJ_ROOT}/sdk/build/reports/` directory. Note that code coverage can only be generated on rooted devices or the emulator.