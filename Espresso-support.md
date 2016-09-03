Although you can choose how to interact with the UI once a step definition is invoked, the library includes a set of methods that make it more readable using [Espresso](https://google.github.io/android-testing-support-library/docs/espresso/). You can choose to use these helper methods or use directly Espresso. A class that extends from `GreenCoffeeSteps` will have access to the following methods:

* `onViewWithId(int resourceId)`
* `onViewWithText(int resourceId)`
* `onViewWithText(String text)`

These helper methods are used to obtain a reference to an object that can perform operations on a UI element. For example:

```java
onViewWithId(R.id.login_input_username);
onViewWithText(R.string.login_credentials_error);
onViewWithText("Some text");
```

All these methods return an object of the class `ActionableView`. 