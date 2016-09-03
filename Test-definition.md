A test definition is a class that extends from `GreenCoffeeTest` and its goal is to declare:
* The Activity that will be instantiated to run the tests
* The feature that will be parsed to extract the scenarios to execute
* The step definitions that will be used during the test

### Example
```java
@RunWith(Parameterized.class)
public class LoginFeatureTest extends GreenCoffeeTest
{
    @Rule
    public ActivityTestRule<LoginActivity> activity = new ActivityTestRule<>(LoginActivity.class);

    public LoginFeatureTest(Scenario scenario)
    {
        super(scenario);
    }

    @Parameters
    public static Iterable<Scenario> data() throws IOException
    {
        return new GreenCoffeeConfig()
                        .withFeatureFromAssets("assets/login.feature")
                        .scenarios();
    }

    @Test
    public void test()
    {
        start(new LoginSteps());
    }
}
```

Be aware that all test definitions have to use the annotation `@RunWith(Parameterized.class)`, extend from `GreenCoffeeTest` and have the following constructor:
```java
public TestDefinitionClass(Scenario scenario)
{
    super(scenario);
}
```

#### Activity declaration
In the previous example we can see that the tests will be executed using an instance of the activity `LoginActivity`:

```java
@Rule
public ActivityTestRule<LoginActivity> activity = new ActivityTestRule<>(LoginActivity.class);
```

The declared activity will be used just as an entry point for the tests and of course we can start new activities during the tests.

#### Feature declaration

#### Step definitions declaration

Next chapter: [Step definitions](https://github.com/mauriciotogneri/green-coffee/wiki/Step-definitions)