[![Gwen logo](https://github.com/gwen-interpreter/gwen/blob/master/doc/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)
Supported Grammar
=================

Internally, Gwen uses the [Gherkin 3](https://github.com/cucumber/gherkin3) parser to read in Gherkin features. The following subset of the Gherkin grammar is supported (shown here in [EBNF](http://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_Form) notation).

```
      
  spec        = feature, 
                [background], 
                {scenario}
  feature     = {tag}, 
                "Feature:", name
                [description]
  background  = "Background:", name
                [description]
                {step}
  scenario    = {tag}, 
                "Scenario:", name
                [description]
                {step}
  tag         = "@", name
  step        = keyword, expression
  keyword     = "Given" | "When" | "Then" | "And" | "But"
  name        = expression
  description   {expression}
  comment     = "#", expression
  expression  = character, {character}
 
```