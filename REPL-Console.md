[![Gwen logo](https://github.com/gwen-interpreter/gwen/blob/master/doc/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)
The Gwen REPL Console
---------------------

Gwen also provides a REPL (Read-Eval-Print-Loop) console. This is a command line shell that prompts you for steps, evaluates them, and then prints their results. You can use it to evaluate individual steps or complete feature files. This gives you the ability to experiment and observe the execution of steps and features as you  write them. The scoped data in memory can also be printed to the console at any time for debugging and analysis. The REPL also saves every step and command you type to a local history file. So you can use the up and down arrows to recall previous inputs. Help is also available by typing `help` (which lists all available commands and what they do). All of this makes the REPL a very powerful tool for authoring executable features and testing them.

Note that you cannot launch the interpreter without mixing in an engine. The following shows the REPL console for the sample [Math Interpreter](https://github.com/gwen-interpreter/gwen/blob/master/src/test/scala/gwen/sample/math/MathInterpreter.scala) that is included in the test source of this project and is the focus of our [development guide](https://github.com/gwen-interpreter/gwen/wiki/Development-Guide).

![Gwen REPL Console](https://github.com/gwen-interpreter/gwen/blob/master/doc/img/gwen-repl.png)