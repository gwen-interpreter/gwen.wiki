[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
Evaluation Engines
==================

Gwen delegates all processing to evaluation engines that map incoming [steps](https://github.com/cucumber/cucumber/wiki/Given-When-Then) to functions and operations on target systems. Automation is achieved by:  

- Creating conditions (_Givens_)
- Performing actions (_Whens_)
- Asserting expectations (_Thens_)

Every engine implementation prescribes its own supported DSL.

### Available engines
We have developed and shared the following web engine. You can download and install it, and [start using it](Command-Line-Interface) straight away?

- [Gwen-web](https://github.com/gwen-interpreter/gwen-web/wiki)
  - A Gwen engine that maps Gherkin features to [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver) instructions to automate web pages and web application testing

### Many other engines can be built
Gwen is not limited to just the engines above. Any custom or public engine implementation can be mixed into the interpreter. Once the interpreter has been loaded with an engine, it can readily execute both individual steps and complete feature files. If you would like to use Gherkin features to drive a different type of automation, then you can [develop a new engine](Development-Guide) for that and mix it in.

Data Scopes
-----------

Dynamically scoped attributes provide engines with a flexible means of binding 
data to memory. Your evaluation engines can make use of this facility to 
manage scoped data between steps and scenarios in the feature evaluation 
lifecycle.