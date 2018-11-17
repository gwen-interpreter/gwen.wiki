[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
Supported Grammar
=================

Internally, Gwen uses the [Gherkin](https://docs.cucumber.io/gherkin/reference/) parser to read in Gherkin features. The following subset of the Gherkin grammar is supported (shown here in [EBNF](http://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_Form) notation).

```
      
  spec         = feature, 
                 [background], 
                 {scenario}
                 {outline}
  feature      = {tag}, 
                 "Feature:", name
                 [description]
  background   = "Background:", name
                 [description]
                 {step}
  scenario     = {tag}, 
                 "Scenario:", name
                 [description]
                 {step}
  outline       = {tag}, 
                 "Scenario Outline:", name
                 [description]
                 {examples}
  examples     = "Examples:", name
                 [description]
                 {table}
  table        = {tablerow}
  tablerow     = {tablecol}
  tablecol     = [colseparator],data,colseparator
  colseparator = "|"
  data         = expression
  tag          = "@", name
  step         = keyword, expression
  keyword      = "Given" | "When" | "Then" | "And" | "But"
  name         = expression
  description  = {expression}
  comment      = "#", expression
  expression   = character, {character}
 
```