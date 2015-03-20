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
    compile 'com.db.williamchart:library:1.7.0'
}
```
### Gradle import from Maven Central

If you are a user of the library not a developer then you have the other option to just use what is available on Maven Central. Once downloaded your local Gradle cache will hold the artifact to enable offline work.

build.gradle (Project)

```
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:1.1.0'

        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        mavenCentral()
    }
}
```

build.gradle (app)
```
...
dependencies {
    compile 'com.diogobernardino:williamchart:1.7.0'
}
```