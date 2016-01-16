[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
Execution Modes
=================

Gwen can interpret single feature files and suites of feature files in a directory. Any number of files or directories can be passed to Gwen in a single call. Tags can also be passed to include and exclude features and scenarios annotated with those tags.

- Executing a [single feature file](FAQ#how-do-i-run-a-single-feature-file)
  - When a single feature file is passed to Gwen, only that file is interpreted.
- Executing [suites of features files](FAQ#how-do-i-run-all-features-files-in-a-directory)
  - When a directory is passed to Gwen, all feature files in the directory and its subdirectories are interpreted. 

#### Implicit meta discovery

For any given feature file, any existing [meta](wiki/Meta-Features) files in the feature file's path are discovered and loaded first before it is executed. This makes all the bindings and `@StepDef`s defined in the meta available to that feature.

### Interactive execution (REPL mode)

By default, Gwen will run in interactive mode which means it will start the [REPL console](REPL-Console) as soon as it finishes executing features. This allows you to interactively enter commands to analyse the state of the  environment or to continue to enter additional steps in real time. This is useful for writing features and testing their execution or experimenting with different steps.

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