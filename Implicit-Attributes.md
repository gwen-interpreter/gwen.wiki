[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
Implicit Attributes
===================
As of Gwen v[2.10.0](https://github.com/gwen-interpreter/gwen/releases/tag/v2.10.0) and Gwen-web v[2.12.0](https://github.com/gwen-interpreter/gwen-web/releases/tag/v2.12.0), the following attributes are implicitly available to all features at runtime by reference or [interpolation](https://github.com/gwen-interpreter/gwen/wiki/String-Interpolation):
- `gwen.feature.file.name`
  - The feature file name
- `gwen.feature.file.path`
  - The feature file path (as provided to Gwen on command line)
- `gwen.feature.file.absolutePath`
  - The absolute feature file path
- `gwen.feature.name`
  - The feature name (as specified in Feature clause)
- `gwen.scenario.name`
  - The current scenario name (as specified in Scenario clause)
- `gwen.rule.name` (since gwen v2.21.0)
  - The current rule name (as specified in Rule clause)