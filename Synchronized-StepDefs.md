[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

This feature introduces a `@Synchronized` annotation for [StepDefs](/gwen-interpreter/gwen/wiki/Meta-Features#compostable-steps). All the steps in a `StepDef` with this annotation would then run in a single feature thread when called by multiple features in the case of parallel execution. 

For example, the 3 steps in the following step definition would execute for one feature only at any one time when called by multiple features running in parallel.

```gherkin
@Synchronized
@StepDef
Scenario: I run in a single feature thread
    Given step 1
     When step 2
     Then step 3
```

The `@Synchronized` annotation is ignored when features are executed in serial (non parallel) mode.
