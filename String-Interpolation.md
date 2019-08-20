[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
String Interpolation
====================

It is often useful to reference provided properties, captured values, and string literals throughout your features. Gwen provides two interpolation mechanisms for doing this:

- [Substitution](#interpolation-by-substitution)
- [Concatenation](#interpolation-by-concatenation)

Interpolation occurs in the interpreter on every step in a feature before it is passed to the [engine](Evaluation-Engines) layer for execution.

#### Named Values

For interpolation purposes, a named value can be any one of the following:

- An environment variable (since gwen-web 2.36.0)
  - example: `${env.USER}` for the `USER` variable
- A system property
  - Passed to Gwen through a `-D` JVM argument
- A [user setting](User-Settings)
- A [runtime setting](Runtime-Settings)
- A launch property
  - A property in a properties file passed to Gwen through the `-p` or `--properties` [launch option](Command-Line-Interface#launch-options)
- A bound attribute
  - An attribute bound in the local, global, or current [data scope](Evaluation-Engines#data-scopes)
 
## Examples

In the examples below..
- `my.property` is a property
- `my mechanism` is an attribute assigned to a literal

### Interpolation by Substitution

> This is the recommended interpolation approach

Substitution involves replacing named value placeholders with their values.

```gherkin
 Feature: String Interpolation

Scenario: By Substitution
    
    Given my mechanism is "substitution"
      And my value is "${my.property}"
      And my proposition is "By ${my mechanism}, my value is ${my value}"
     Then my proposition should be "By substitution, my value is ${my.property}"
```

### Interpolation by Concatenation

Concatenation involves joining string literals and named values together.

```gherkin
 Feature: String Interpolation

Scenario: By Concatenation
    
    Given my mechanism is "concatenation"
      And my value is "" + my.property
      And my proposition is "By " + my mechanism + ", my value is " + my value
     Then my proposition should be "By concatenation, my value is " + my.property
```
