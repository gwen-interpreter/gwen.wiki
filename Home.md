[![Gwen logo](wiki/img/gwen-attractor.png)](wiki/The-Gwen-Logo)
Gwen
====
Gwen is a [Gherkin DSL](https://github.com/cucumber/cucumber/wiki/Gherkin) interpreter that accepts plain text [features](https://github.com/cucumber/cucumber/wiki/Feature-Introduction) as input and produces automation instructions as output. It has an abstracted [evaluation engine]( https://github.com/gwen-interpreter/gwen/wiki/Evaluation-Engines) allowing any type of automation to be mixed in.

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

The Gwen interpreter reads Gherkin features and parses them into an abstract syntax tree for validation and correctness. It then traverses all scenarios and dispatches the processing of each step to a mixed in evaluation engine. The engine performs the automation work on the target system. Gwen then captures and reports the results.

Core Requirements
-----------------

- Java 8+

Gwen is written in [Scala](http://www.scala-lang.org) and runs on 
[Java](https://www.oracle.com/java).

Key Features
------------

- [Gherkin grammar](wiki/Supported-Grammar)
- [Evaluation engines](wiki/Evaluation-Engines)
- [Evaluation reports](wiki/Evaluation-Reports)
- [Command line interface](Command-Line-Interface)
- [REPL console](wiki/REPL-Console)
- [Serial execution](wiki/Execution-Modes#serial-execution)
- [Parallel execution](wiki/Execution-Modes#parallel-execution)
- [Data driven execution](wiki/Execution-Modes#data-driven-execution)
- [Dry run execution and validation](wiki/Execution-Modes#dry-run-validation)
- [Meta features](wiki/Meta-Features)
- [Composable step definitions](wiki/Meta-Features#composable-step-definitions)
- [Runtime settings](wiki/Runtime-Settings)
- [User settings](wiki/User-Settings)
- [String interpolation](wiki/String-Interpolation)
- [SQL data bindings](wiki/SQL-Data-Bindings)
- [Implicit attributes](wiki/Implicit-Attributes)
- [Workspaces](https://gweninterpreter.wordpress.com/2017/12/18/gwen-workspaces/)
- [Template matching](wiki/Template-Matching)
- [Synchronized StepDef execution](wiki/Synchronized-StepDefs)

Links and Resources
-------------------
- [Gwen web engine](https://github.com/gwen-interpreter/gwen-web/wiki)
- [Gwen blog](https://gweninterpreter.wordpress.com)