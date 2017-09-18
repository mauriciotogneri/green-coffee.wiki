In order to use Green Coffee, add the following dependency to your `build.gradle` file:

```groovy
dependencies
{
    androidTestCompile 'com.android.support.test:runner:1.0.1'
    androidTestCompile 'com.mauriciotogneri:greencoffee:2.9.0'
}
```

And the following test instrumentation runner:
```groovy
defaultConfig
{
    testInstrumentationRunner 'android.support.test.runner.AndroidJUnitRunner'
}
```

Visit [this](https://bintray.com/mauriciotogneri/maven/greencoffee/_latestVersion) page to know what is the latest version of the library.

Next chapter: [How it works](https://github.com/mauriciotogneri/green-coffee/wiki/How-it-works)