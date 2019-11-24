[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

State Levels
============

Gwen maintains state for features and scenarios during execution based on your configured [`gwen.state.level`](https://github.com/gwen-interpreter/gwen/wiki/Runtime-Settings#gwenstatelevel) setting. If not configured, then Gwen will use feature level state by default.

Feature Level State
-------------------
> [`gwen.state.level`](https://github.com/gwen-interpreter/gwen/wiki/Runtime-Settings#gwenstatelevel)` = feature` (default)

With feature level state, each feature will get a new state during execution. The same state will be shared across scenarios. So scenarios can share data between each other and access other feature-global data.

Scenario Level State
-------------------
> [`gwen.state.level`](https://github.com/gwen-interpreter/gwen/wiki/Runtime-Settings#gwenstatelevel)` = scenario`

With scenario level state, each scenario will get a new state during execution. The same state will never be shared across scenarios. So scenarios cannot share data between each other and no feature-global data is available.

---

See also: 
- How the state level affects [parallel execution](https://github.com/gwen-interpreter/gwen/wiki/Execution-Modes#parallel-execution).
- [Going from feature to scenario level](https://gweninterpreter.wordpress.com/2019/11/24/going-from-feature-to-scenario-level-state-with-gwen/)


