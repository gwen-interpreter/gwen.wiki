[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
Execution Modes
=================

Execution modes include:

- [Interactive REPL execution](#interactive-repl-execution)
- [Batch execution](#batch-execution)
- [Serial execution](#serial-execution)
- [Parallel execution](#parallel-execution)
- [Dry run execution and validation](#dry-run-execution-and-validation)
- [Data driven execution](#data-driven-execution)

#### Features and feature suites

Gwen can execute single feature files and suites of feature files in a directory. Any number of files or directories can be passed to Gwen in a single call. Tags can also be passed to include and exclude features and scenarios annotated with those tags.

- Executing a [single feature file](FAQ#how-do-i-run-a-single-feature-file)
  - When a single feature file is passed to Gwen, only that file is executed.
- Executing [suites of features files](FAQ#how-do-i-run-all-features-files-in-a-directory)
  - When a directory is passed to Gwen, all feature files in the directory and its subdirectories are executed. 

#### Implicit meta discovery

For any given feature file, any existing [meta](wiki/Meta-Features) files in the feature file's path are discovered and loaded first before it is executed. This makes all the bindings and `@StepDef`s defined in the meta available to that feature.

#### Explicit meta loading

If your meta is located in a directory that is external to your features, you can load it explicitly using the `-m` or `--meta` [launch](Command-Line-Interface#launch-options) option.

### Interactive REPL execution

By default, Gwen will run in interactive mode which means it will start the [REPL console](REPL-Console) as soon as it finishes executing features. This allows you to interactively enter commands to analyse the state of the  environment or to continue entering additional steps. This is useful for testing the execution of features and verifying additional steps you want to add.

### Batch execution

If you specify the `--batch` option when launching Gwen, it will immediately exit after it finishes executing features. This is useful for when you want to run Gwen in a server environment and/or when you do not want to have an interactive REPL session open after the execution completes.

See also: [What are the batch and REPL modes?](FAQ#what-are-the-batch-and-repl-modes)

### Serial execution

If you launch Gwen with a list of features or a directory (suite of features), the it will by default execute each feature file one at a time in sequential or discovered order respectively.

- [How do I run multiple features in sequence?](FAQ#how-do-i-run-multiple-features-in-sequence)

### Parallel execution

Lists of suites or features can also be executed in parallel. To execute features in parallel, simply specify the `--parallel` option when launching Gwen. The space separated list of features or directories will then execute in parallel, one on each core.

For example, if you launch Gwen on a quad core machine with the `--parallel` option passing in four or less feature files or directories, then each file or suite will run in parallel on the four available cores. If you instead provide five entires, then four of them will execute in parallel and the remaining one will wait until one of them completes and then run on that available core.

- [How do I run multiple features in parallel?](FAQ#how-do-i-run-multiple-features-in-parallel)

#### Dry run execution and validation

Dry runs can be performed on features to verify that they are syntactically correct and that their contained references are resolvable. This allows you to quickly validate features and catch potential errors before executing them. The `-n` or `--dry-run` option is used to launch Gwen in this mode.

For example, to validate all features in the `features` directory:

```
gwen features -n
gwen features --dry-run
- [How can I validate my features?](FAQ#can-i-validate-my-features)
```

#### Data driven execution

CSV data files can be passed into the interpreter to perform feature execution over multiple data sets. If a data file exists in a feature file's directory (or somewhere in it's path) it will be automatically discovered and used to execute the feature over each of its data records. Only one such CSV file is allowed in any feature path (a runtime error will be thrown if more than one anywhere in the path is found). The first row in a CSV data file must be a list of column names for the contained data that follows. The values in each record will be bound to attributes in the feature scope having these same names. Feature steps can reference the bound data using these names.

- [How can I drive execution through a CSV data file](FAQ/#how-can-i-feed-csv-data-to-my-features)