[![Gwen logo](https://github.com/gwen-interpreter/gwen/blob/master/doc/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)
Gwen
====
Gwen is a [Gherkin DSL](https://github.com/cucumber/cucumber/wiki/Gherkin) interpreter that accepts [feature specifications](https://github.com/cucumber/cucumber/wiki/Feature-Introduction) as input and produces automation  instructions as output. It has an abstracted evaluation engine allowing any type of automation to be mixed in.

> Gwen is a [G]iven [W]hen Th[en] automation platform

### Available Engines

- [Gwen-web](https://github.com/gwen-interpreter/gwen-web/wiki)
  - An evaluation engine that maps Gherkin features to [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver) instructions to automate web pages and web application testing through specifications instead of code

### Automation by Interpretation

```gherkin    
   Feature: Gwen Interpreter
    
  Scenario: Automate
      Given a Gherkin feature
        And a target system
       When Gwen is launched
       Then the feature is interpreted
        And the steps are executed
        And the system is evaluated
```

The gwen interpreter reads Gherkin features and parses them into an abstract 
syntax tree for validation and correctness. It then traverses all scenarios 
and dispatches the processing of each step to a mixed in evaluation engine. 
The engine performs the automation work on the target system. Gwen then 
captures and reports the results.

Key Features
------------

- [Gherkin 3](https://github.com/cucumber/gherkin3) feature parser
  - See [supported Grammar](https://github.com/gwen-interpreter/gwen/wiki/Supported-Grammar)
- [Evaluation engines](https://github.com/gwen-interpreter/gwen/wiki/Evaluation-Engines)
- [Evaluation reports](https://github.com/gwen-interpreter/gwen/wiki/Evaluation-Reports)
- [Execution Modes](https://github.com/gwen-interpreter/gwen/wiki/Execution-Modes)
  - [REPL console](https://github.com/gwen-interpreter/gwen/wiki/REPL-Console)
  - Batch
    - Serial 
    - Parallel (`--parallel`)
  - Dry Run (`--dry-run` validation mode)
  - Data driven (csv data feeds)
- [Meta features](https://github.com/gwen-interpreter/gwen/wiki/Meta-Features)
  - Composable step definitions (@StepDef's)
- Tagged features and scenarios
- See also: [CHANGELOG](https://github.com/gwen-interpreter/gwen/blob/master/CHANGELOG)

Core Requirements
-----------------

- Java SDK 7+
- Scala 2.11.x, 2.10.x (for dev environment only)