### Gradle build

To install the sample application to your device run the following task:

```
$ ./gradlew installDebug
```

To deploy the library to your local Maven repository run the following task:

```
$ ./gradlew install
```

Then, to use the library in your project add the following to your `build.gradle`:

``` groovy
dependencies {
    implementation 'com.db.williamchart:library:2.1'
}
```
### Gradle import from Maven Central

If you are a user of the library not a developer then you have the other option to just use what is available on Maven Central. Once downloaded your local Gradle cache will hold the artifact to enable offline work.

build.gradle (app)
``` groovy
dependencies {
    implementation 'com.diogobernardino:williamchart:2.5.0'
}
```