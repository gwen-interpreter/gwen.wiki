[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
String Interpolation
====================

Sometimes it can be useful to reuse named values across feature steps. Gwen provides two interpolation mechanisms for doing this:

- [Substitution](#interpolation-by-substitution)
- [Concatenation](#interpolation-by-concatenation)

#### Named Values

For interpolation purposes, a named value can be any one of the following:

- A system property
- A runtime setting
- A user property
- A value in a passed in properties file
- A bound data attribute

### Interpolation by Substitution

Substitution involves replacing named placeholders in strings with their named values.

```
 Feature: String Interpolation

Scenario: By substitution
    
    Given my mechanism is "substitution"
      And my system property is "${system.property.name}"
      And my runtime setting is "${runtime-setting-name}"
     When my bound data is "By ${my mechanism} I get ${my system property} and ${my runtime setting}"
     Then my bound data should start with "By substitution"
      and my bound data should contain "${system.property.name}"
      And my bound data should end with "${runtime-setting-name}"
```

### Interpolation by Concatenation

Concatenation involves joining strings and named values together in any combination.

```
 Feature: String Interpolation

Scenario: By Concatenation
    
    Given my mechanism is "concatenation"
      And my system property is "" + system.property.name
      And my runtime setting is "" + runtime-setting-name
     When my bound data is "By " + my mechanism " + I get " + my system property + " and " + my runtime setting
     Then my bound data should start with "By concatenation"
      and my bound data should contain "" + system.property.name
      And my bound data should end with "" + runtime-setting-name
```
