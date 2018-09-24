In order to use Green Coffee, add the following dependency to your `build.gradle` file:

```groovy
dependencies
{
    androidTestImplementation 'androidx.test:runner:1.1.0-alpha4'
    androidTestImplementation 'com.mauriciotogneri:greencoffee:3.4.0'
}
```

And the following test instrumentation runner:
```groovy
defaultConfig
{
    testInstrumentationRunner 'androidx.test.runner.AndroidJUnitRunner'
}
```

Visit [this](https://bintray.com/mauriciotogneri/maven/greencoffee/_latestVersion) page to know what is the latest version of the library.

Next chapter: [How it works](https://github.com/mauriciotogneri/green-coffee/wiki/How-it-works)