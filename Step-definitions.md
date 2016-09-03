A step definition class must extend from `GreenCoffeeSteps` and its goal is to declare the methods that will be used to match the steps in the scenarios involved in the test.

### Example

```java
public class LoginSteps extends GreenCoffeeSteps
{
    @Given("^I see an empty login form$")
    public void iSeeAnEmptyLoginForm()
    {
        onViewWithId(R.id.login_input_username).isEmpty();
        onViewWithId(R.id.login_input_password).isEmpty();
    }

    @When("^I introduce an invalid username$")
    public void iIntroduceAnInvalidUsername()
    {
        onViewWithId(R.id.login_input_username).type("guest");
    }

    @When("^I introduce an invalid password$")
    public void iIntroduceAnInvalidPassword()
    {
        onViewWithId(R.id.login_input_password).type("1234");
    }

    @When("^I press the login button$")
    public void iPressTheLoginButton()
    {
        onViewWithId(R.id.login_button_doLogin).click();
    }

    @Then("^I see an error message saying 'Invalid credentials'$")
    public void iSeeAnErrorMessageSayingInvalidCredentials()
    {
        onViewWithText(R.string.login_credentials_error).isDisplayed();
    }
}
```

A step definition method has the following template:

```java
@STEP_TYPE_ANNOTATION("REGULAR_EXPRESSION")
public void NAME_OF_THE_METHOD()
{
    // interaction with UI
    // verification of UI state
}
```

#### Step type annotation
Methods used as step definitions must be declared using one of the following annotations:
* `Given`
* `When`
* `Then`
* `And`
* `But`

Be aware that even though a step definition must have only one of them, the annotation itself is not used to match the steps. For example, the following step definition:

```java
@Given("^I see an empty login form$")
public void iSeeAnEmptyLoginForm()
{
    // ...
}
```

Will match both of the following steps:

```gherkin
Given I see an empty login form
```

```gherkin
And I see an empty login form
```

What it counts is that the regular expression declared in the step definition match the text after the keywords in the scenarios' steps.

#### Regular expression
Each of the annotations used to declare a step definition take a string as a parameter. This string represents the regular expression used to match the steps in the scenarios. In order to avoid false positives, a good recommendation is to start all regular expressions with `^` and end them with `$`.

#### Method name
You can name your methods as you want, although to be consistent a good recommendation is to name them based on the regular expression associated. For example:

```java
@Given("^I see an empty login form$")
public void iSeeAnEmptyLoginForm()
{
    // ...
}
```

### Parameters
Step definitions can take parameters based on how their regular expressions are declared. For example:

```java
@When("^I introduce as password (.+)$")
public void iIntroduceAsPassword(String password)
{
    // ...
}
```

The regular expression associated to the step definition contains `(.+)`. Like this, when the step definition matches the corresponding step in the scenario, it will also extract the text captured text defined in the regular expression, in the example, the one between parenthesis. Each group matched in the regular expression will be cast and passed as parameter to the step definition. Methods declaring a step definition can take parameters of type: `String` and all primitive types (and their associated equivalent classes).

Next chapter: [Espresso support](https://github.com/mauriciotogneri/green-coffee/wiki/Espresso-support)