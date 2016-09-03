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
Methods used as step definitions must be declared using the following annotations:
* `Given`
* `When`
* `Then`
* `And`
* `But`

Be aware that even though 
 
Next chapter: [Espresso support](https://github.com/mauriciotogneri/green-coffee/wiki/Espresso-support)