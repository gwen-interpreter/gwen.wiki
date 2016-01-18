[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
String Interpolation
====================

Sometimes it can be useful to reuse named values across steps. Gwen provides two interpolation mechanisms for doing this:

- [Substitution](#interpolation-by-substitution)
- [Concatenation](#interpolation-by-concatenation)

#### Named Values

For interpolation purposes, a named value can be any one of the following:

- A system property
  - Passed to Gwen as a `-D` JVM argument
- A [runtime setting](Runtime-Settings)
- A [user setting](User-Settings)
- A launch property
  - A property defined in a properties file passed to Gwen through the `p` or `--properties` [launch option](Command-Line-Interface#launch-options)
- A bound attribute
  - An attribute bound in the local, global, or current [data scope](Evaluation-Engines#data-scopes)
  - For example, the `my ???` attributes in the samples below are all bound attributes


### Interpolation by Substitution

Substitution involves replacing named placeholders in strings with their named values.

```
 Feature: String Interpolation

Scenario: By substitution
    
    Given my mechanism is "substitution"
      And my system property is "${system.property}"
     When my bound data is "By ${my mechanism} I get ${my system property}"
     Then my bound data should start with "By ${my mechanism}"
      And my bound data should end with "I get ${system.property}"
      And my bound data should be "By substitution I get ${my system property}"
```

### Interpolation by Concatenation

Concatenation involves joining strings and named values together in any combination.

```
 Feature: String Interpolation

Scenario: By Concatenation
    
    Given my mechanism is "concatenation"
      And my system property is "" + system.property
     When my bound data is "By " + my mechanism + " I get " + my system property
     Then my bound data should start with "By " + my mechanism
      And my bound data should end with "I get " + system.property
      And my bound data should be "By concatenation I get " + my system property
```
