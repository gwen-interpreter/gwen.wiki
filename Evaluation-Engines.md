[![Gwen logo](https://github.com/gwen-interpreter/gwen/blob/master/doc/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)
Evaluation Engines
==================

Gwen delegates all processing to evaluation engines that map incoming [steps](https://github.com/cucumber/cucumber/wiki/Given-When-Then) to functions and operations on target systems. Automation is achieved by:  

- Creating conditions (_Givens_)
- Performing actions (_Whens_)
- Asserting expectations (_Thens_)

### We have built a web engine
We have developed and shared the following web engine that you can download and start using straight away:

- [gwen-web](https://github.com/gwen-interpreter/gwen-web)
  - A Gwen engine that maps Gherkin features to [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver) instructions to automate web pages and web application testing through specifications instead of code

### Many other engines can be built
Any custom or public engine implementation can run inside the interpreter. Once the interpreter has been loaded with an engine, it can readily execute both individual steps and complete feature files. If you would like to use Gherkin features to drive a different type of automation, then you can [develop a new engine](https://github.com/gwen-interpreter/gwen/wiki/Development-Guide) for that requirement and mix it in.

Data Scopes
-----------

Dynamically scoped attributes provide engines with a flexible means of binding 
data to memory. Your evaluation engines can make use of this facility to 
manage scoped data between steps and scenarios in the feature evaluation 
lifecycle.