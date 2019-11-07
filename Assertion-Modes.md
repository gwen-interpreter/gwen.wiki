[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)

Assertion Modes
===============

Hard, Soft, and Sustained Assertions
------------------------------------

As of **gwen** version 2.18 and **gwen-web** version 2.30.0, hard, soft, and sustained assertions are supported through the following [runtime setting](Runtime-Settings):

- [`gwen.assertion.mode`](Runtime-Settings#gwenassertionmode)
  - This setting controls whether or not hard, soft or sustained assertions are enabled. Valid values include:
    - `hard` to halt execution on first assertion error and report failure (default)
    - `soft` to collect all assertion errors and continue execution whilst reporting them as failures
    - `sustained` to collect all assertion errors and continue execution without reporting them as failures

Assertion modes only apply to steps that perform actual assertions. Step that do not perform assertions will continue to report failure and terminate execution as usual regardless of the settings above.

### Hard assertions (default)

> `gwen.assertion.mode=hard`

With hard assertions, the first assertion error to be detected will be reported as a failure and execution will halt.

<img width="786" alt="screen shot 2019-01-25 at 8 23 24 pm" src="https://user-images.githubusercontent.com/1369994/51736795-2316bf80-20df-11e9-948d-cdc0d78306cc.png">

### Soft assertions

> `gwen.assertion.mode=soft`

With soft assertions, every assertion error that is detected is collected and reported as a failure without halting execution.

<img width="788" alt="screen shot 2019-01-25 at 8 24 11 pm" src="https://user-images.githubusercontent.com/1369994/51736833-36c22600-20df-11e9-8649-914f01ba8f86.png">

### Sustained assertions

> `gwen.assertion.mode=sustained`

With sustained assertions, every assertion error that is detected is collected and reported as a sustained error without halting execution or raising failure.

<img width="784" alt="screen shot 2019-01-25 at 8 24 43 pm" src="https://user-images.githubusercontent.com/1369994/51736859-493c5f80-20df-11e9-8cae-2859cc644de6.png">
