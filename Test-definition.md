A test definition is a class that extends from `GreenCoffeeTest` and it has three goals:
* Declare the Activity that will be instantiated to run the test
* The feature that will be parsed to extract the scenarios to execute
* Declare the step definitions that will be used during the test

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

Next chapter: [Step definitions](https://github.com/mauriciotogneri/green-coffee/wiki/Step-definitions)