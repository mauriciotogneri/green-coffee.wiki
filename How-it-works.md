In essence, Green Coffee is no more than a Cucumber test runner that you can use for your Android instrumentation tests. To understand this better, let's see the main components involved in a test execution:

### Feature
Features are written using the [Gherkin](https://github.com/cucumber/cucumber/wiki/Gherkin) language. Each feature consists of one or more scenarios that describe different situations in order to test that feature. Each scenario consists of steps that will simulate user interactions with the UI.

### Instrumentation test


### Step definitions

Green Coffee is the glue that interconnects these three components. This is how it works:

1. When we launch the instrumentation test, Green Coffee will parse the feature declared in the test class, parse it and create the list of scenarios that will be used to run the tests
2. For each scenario declared in the feature, the Android platform will automatically create an instance of the Activity that we declared in the test class
3. For each test executed, Green Coffee will automatically match each step in the corresponding scenario with the step definitions declared in the test class
