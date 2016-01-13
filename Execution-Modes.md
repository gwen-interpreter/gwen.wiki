[![Gwen logo](https://github.com/gwen-interpreter/gwen/blob/master/doc/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)
Execution Modes
===============

The following execution modes are supported:

- Interactive [REPL](https://github.com/gwen-interpreter/gwen/wiki/REPL-Console)
- Batch
  - Serial 
  - Parallel (`--parallel`)
- Dry Run (`--dry-run` validation mode)
- Data driven (csv data feeds)

Feature Execution
-----------------
Gwen can interpret single feature files and suites of feature files in a directory.  When a single feature file is passed to gwen, only that file is interpreted.  When a directory is passed to gwen, all feature files in the 
directory and its subdirectories are interpreted. For any given feature file, all existing meta files in the feature file's path are discovered and loaded first. Any number of files or directories can be passed to gwen in a single call for sequential or parallel execution. Tags can also be passed to include and exclude features and scenarios annotated with those tags.

Data Driven Execution
---------------------

CSV data files can also be passed into the interpreter to perform feature execution over multiple data sets. If a data file exists in a feature file's directory (or somewhere in it's path) it will be automatically discovered and used to execute the feature over each of its data records. Only one such CSV file is allowed in any feature path (a runtime error will be thrown if more than one anywhere in the path is found). The first row in a CSV data file must be a list of column names for the contained data that follows. The values in each record will be bound to attributes in the feature scope having these same names. Feature steps can reference the bound data using these names.