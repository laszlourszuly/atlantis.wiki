The library is developed in Android Studio, which in turn relies on the Gradle build system. To build the Atlantis library from source you simply issue the following terminal command from the project root directory:

```groovy
./gradlew clean assemble
```

The different packagings of the library are then to be found in the {PROJ_ROOT}/library/build/outputs/aar directory for Android archives and {PROJ_ROOT}/library/build/outputs/jar directory for Java archives.

There are several built Java archives, most of them self explanatory by their names, with the exception of the "fat" archive, maybe. The "fat" archive contains all it's internal dependencies as well, which means that you won't need to satisfy those constraints from your own app. Note, though, that if your app itself has dependencies to the same libraries, you will get naming conflicts if using the "fat" JAR.