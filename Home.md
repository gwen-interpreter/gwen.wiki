[![Gwen logo](wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)
Gwen
====
Gwen is a [Gherkin DSL](https://github.com/cucumber/cucumber/wiki/Gherkin) interpreter that accepts plain text [features](https://github.com/cucumber/cucumber/wiki/Feature-Introduction) and [steps](https://github.com/cucumber/cucumber/wiki/Given-When-Then) as input and produces automation instructions as output. It has an abstracted engine allowing any type of automation to be mixed in.

> Gwen is a [G]iven [W]hen Th[en] automation platform

### Automation by Interpretation

```gherkin    
   Feature: Gwen Interpreter
    
  Scenario: Automate
      Given a Gherkin feature
        And a target system
       When Gwen is launched
       Then the feature is interpreted
        And its steps are executed
        And the system is evaluated
```

The Gwen interpreter reads Gherkin features and parses them into an abstract 
syntax tree for validation and correctness. It then traverses all scenarios 
and dispatches the processing of each step to a mixed in evaluation engine. 
The engine performs the automation work on the target system. Gwen then 
captures and reports the results.

Core Requirements
-----------------

- Java 7+
- Scala 2.11.x, 2.10.x

Gwen is written in [Scala](http://www.scala-lang.org) and runs on 
[Java](https://www.oracle.com/java).

Features
--------

- [Gherkin grammar](https://github.com/gwen-interpreter/gwen/wiki/Supported-Grammar)
- [Evaluation engines](https://github.com/gwen-interpreter/gwen/wiki/Evaluation-Engines)
- [Evaluation reports](https://github.com/gwen-interpreter/gwen/wiki/Evaluation-Reports)
- [REPL console](https://github.com/gwen-interpreter/gwen/wiki/REPL-Console)
- Serial and parallel execution
- Dry run validation
- CSV data feeds
- [Meta features](https://github.com/gwen-interpreter/gwen/wiki/Meta-Features)
- Composable `@StepDef`s
- Tagged features and scenarios
