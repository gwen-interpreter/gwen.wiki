[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
Gwen FAQ
========

- [What is Gwen?](#what-is-gwen)
- [What does Gwen do?](#what-does-gwen-do)
- [What is the Gwen interpreter?](#what-is-the-gwen-interpreter)
- [What is an evaluation engine?](#what-is-an-evaluation-engine)
- [What engines are available?](#what-engines-are-available)
- [How do I develop a new engine?](#how-do-i-develop-a-new-engine)
- [Why would I use Gwen over other tools?](#why-would-i-use-gwen-over-other-tools)
- [What version of Java do I need?](#what-version-of-java-do-i-need)
- [Does Gwen have a GUI interface?](#does-gwen-have-a-gui-interface)
- [How do I launch Gwen?](#how-do-i-launch-gwen)
- [What are the batch and REPL modes?](#what-are-the-batch-and-repl-modes)
- [What are the available REPL commands?](#what-are-the-available-repl-commands)
- [How do I run a single feature file?](#how-do-i-run-a-single-feature-file)
- [How do I run all features files in a directory?](#how-do-i-run-all-features-files-in-a-directory)
- [How do I run multiple features in sequence?](#how-do-i-run-multiple-features-in-sequence)
- [How do I run multiple features in parallel?](#how-do-i-run-multiple-features-in-parallel)
- [How do I compose step definitions?](#how-do-i-compose-step-definitions)
- [Can I validate my features?](#can-i-validate-my-features)
- [Can I ignore (skip over) features and scenarios at execution time?](#can-i-ignore-skip-over-features-and-scenarios-at-execution-time)
- [Can I execute certain tagged features and scenarios and exclude all others?](#can-i-execute-certain-tagged-features-and-scenarios-and-exclude-all-others)
- [How do I generate evaluation reports?](#how-do-i-generate-evaluation-reports)
- [Can I generate JUnit-XML reports?](#can-i-generate-junit-xml-reports)
- [How can I feed CSV data to my features?](#how-can-i-feed-csv-data-to-my-features)
- [Can I configure runtime settings?](#can-i-configure-runtime-settings)
- [Can I define user settings?](#can-i-define-user-settings)
- [Is string interpolation supported?](#is-string-interpolation-supported)
- [How do I configure logging?](#how-do-i-configure-logging)

### What is Gwen?

[Gwen](https://github.com/gwen-interpreter/gwen/wiki) is an interpreter that accepts plain text [features](https://github.com/cucumber/cucumber/wiki/Feature-Introduction) as input and produces automation instructions as output.

### What does Gwen do?

Gwen automates things like [the web](https://github.com/gwen-interpreter/gwen-web/wiki/Why-Gwen-Web) and more.

### What is the Gwen interpreter?

The Gwen interpreter reads [Gherkin features](https://github.com/cucumber/cucumber/wiki/Feature-Introduction) and delegates the processing of all steps to an evaluation engine for execution.

### What is an evaluation engine?

An [evaluation engine](Evaluation-Engines) executes [feature steps](https://github.com/cucumber/cucumber/wiki/Given-When-Then) to achieve automation.

### What engines are available?

Currently, the [Gwen-web](https://github.com/gwen-interpreter/gwen-web/wiki) engine is available. We intend to build and share more engines.

### How do I develop a new engine?

See our [development guide](Development-Guide) for a quick introduction and tutorial on building new engines.

### Why would I use Gwen over other tools?

- Automation is driven by plain text [features](https://github.com/cucumber/cucumber/wiki/Feature-Introduction)
- [Engines](Evaluation-Engines) prescribe executable DSLs so that users don't have to develop and compile code
- Gwen is simple to use and has a [REPL console](REPL-Console). You only need a Java runtime, a text editor, and the [command line](Command-Line-Interface) to use it.
- [Meta features](Meta-Features) eliminate redundancies and allow you to be as imperative or as declarative as you like in your approach to writing features
- [Step definitions](Meta-Features#composable-step-definitions) can be composed in a declarative manner
- Many [execution modes](Execution-Modes) are supported

### What version of Java do I need?

Java 7 or higher. If you have more than one version of Java installed on your system, you can nominate which one Gwen will run on by setting the `JAVA_HOME` [environment variable](Runtime-Settings#environment-variables).

### Does Gwen have a GUI interface?
No. You can do everything on the [command line](Command-Line-Interface) with Gwen.

### How do I launch Gwen?

You launch Gwen using the [command line interface](Command-Line-Interface).

### What are the batch and REPL modes?

[Batch mode](Execution-Modes#batch-execution) forces Gwen to immediately exit after a given feature or features have executed. You should always invoke Gwen in batch mode on server environments such as build servers. To execute Gwen in batch mode, simply specify the `-b` or `--batch` command line switch.

```
bin/gwen -b features
bin/gwen --batch features
```

[REPL mode](Execution-Modes#interactive-repl-execution) leaves the interpreter session open after a given feature or features have executed, allowing you to interactively enter additional steps to execute or inspect bound data in memory. You should use this mode when you want to verify the execution of individual steps that you want to add to your features or when you want to diagnose a failing feature. Gwen runs in this mode by default (in the absence of the `-b` or `--batch` switch).

### What are the available REPL commands?

See [REPL commands](REPL-Console#repl-commands).

### How do I run a single feature file?

To run the `features/floodio/FloodIO.feature` file:

`bin/gwen features/floodio/FloodIO.feature`

### How do I run all features files in a directory?

To run all feature files in the `features` directory, including all feature files in all sub-directories:

`bin/gwen features`

To run all feature files in the `features/floodio` directory, including all feature files in all sub-directories:

`bin/gwen features/floodio`

### How do I run multiple features in sequence?

To run multiple feature files or directories of features in sequence:

`bin/gwen <feature-or-dir-1> <feature-or-dir-2> .. <feature-or-dir-N>`

### How do I run multiple features in parallel?

To run multiple feature files or directories in parallel, specify the `-|` or `--parallel` option:

```
bin/gwen -| <feature-or-dir-1> <feature-or-dir-2> .. <feature-or-dir-N> 
bin/gwen --parallel <feature-or-dir-1> <feature-or-dir-2> .. <feature-or-dir-N>
```
### How do I compose step definitions?

By declaring a Scenario and annotating it with the `@StepDef` tag. See [StepDefs and Meta](Meta-Features#stepdefs-and-meta) for an example.

### Can I validate my features?

Yes, see [dry run execution and validation](Execution-Modes#dry-run-execution-and-validation)

### Can I ignore (skip over) features and scenarios at execution time?

Yes, you can either:

- Annotate them with the `@Ignore` tag
- Or annotate them with your your own tag like `@MyTag` and [launch Gwen](Command-Line-Interface#launch-options) with the `-t ~@MyTag` or `--tags ~@MyTag` option to exclude them from execution

### Can I execute certain tagged features and scenarios and exclude all others?

Yes, to execute only those tagged with `@MyTag`, [launch](Command-Line-Interface#launch-options) Gwen with the `-t @MyTag` or `--tags @MyTag` option to include only those and exclude all others.

### How do I generate evaluation reports?

Specify the `-r` or `--report` option followed by the directory where you would like the reports to be generated.

For example, to generate the reports to a relative directory named `reports`:

```
bin/gwen -r reports
bin/gwen --report reports
```
The above will generate a HTML report in the `reports/html` directory and an index page at `reports/index.html`

### Can I generate JUnit-XML reports?

Yes, specify the `-f` or `--format` option in addition to the `-r` or `--report` option.

To generate only JUnit-XML reports: 
```
bin/gwen -r reports -f junit
bin/gwen --report reports -format junit
```
To generate both JUnit and HTML reports:
```
bin/gwen -r reports -f "junit,html"
bin/gwen --report reports -format "junit,html"
```

- JUnit reports will be written to `reports/junit/TEST-*.xml`
- HTML reports will be written to the `reports/html` directory with an index page at `reports/index.html`

### How can I feed CSV data to my features?

Say you have a `users.csv` file containing following user records.

```
my first name,my last name,my job
Gwen,Stefani,Pop Singer
Gwyneth,Paltrow,Actress
Gwen,Cooper,Torchwood Agent
```

The first row in this file specifies a comma separated list of column names. The remaining rows specify the comma separated lists of values for each record. Now say you wanted to submit the details for each user to a web page through a single `submit-user.feature` file that accepts all the user data as input one at a time. You can do this in the feature by referencing CSV data values by their column names as follows:

```
 Feature: Submit user

Scenario: submit user details
    Given I navigate to the user details page
     When I type my first name in the first name field
      And I type my last name in the last name field
      And I type my job in the job field
      And I click the save button
     Then the alert msg should be "User ${my first name} saved"
```

You can now execute this feature for all users in the CSV file by issuing the following Gwen command.  Gwen will auto discover the CSV file if it is in the same directory or somewhere in the path of the feature file.

`gwen submit-user.feature`

If you want to be explicit, you can specify the location of the CSV file through the `-i` or `--input-data` option. Some examples follow:

- `gwen -i users.csv submit-user.feature`
- `gwen --input-data users.csv submit-user.feature`
- `gwen -i /some/other/path/users.csv submit-user.feature`

Gwen will read in the CSV file, and for each record will:
* Bind the data to the feature
* And execute the feature

If you specify the `-r <report-dir>` option, a feature detail report will be generated for each data record. If you specify the `--parallel` option, the feature will execute all records in parallel.

### Can I configure runtime settings?

Yes, see [runtime settings](Runtime-Settings)

### Can I define user settings?
Yes, you can define arbitrary user properties and [runtime settings](Runtime-Settings) overrides in a local [user settings](User-Settings) file.

### Is string interpolation supported?

Yes, there is support for string interpolation [by substitution](String-Interpolation#interpolation-by-substitution) 
and [by concatenation](String-Interpolation#interpolation-by-concatenation).

### How do I configure logging?

Gwen uses log4j to perform all logging using the configuration shown below. 
This default configuration is defined in a `log4j.properties` file bundled 
in the Gwen binary. To override this and specify your own configuration, 
add a `log4j.configuration=file:/path-to-log4j-config-file` entry to your [user settings](User-Settings) (`gwen.properties`) file in your user home directory. For more information 
about log4j, see [the log4j FAQ](http://logging.apache.org/log4j/1.2/faq.html).

```
# Set root logger level to INFO and append to STDOUT
log4j.rootLogger=INFO, STDOUT

# STDOUT is set to be a ConsoleAppender.
log4j.appender.STDOUT=org.apache.log4j.ConsoleAppender

# STDOUT uses PatternLayout.
log4j.appender.STDOUT.layout=org.apache.log4j.PatternLayout
log4j.appender.STDOUT.layout.ConversionPattern=%p - %m%n

# Gwen logging level
log4j.logger.gwen=INFO
```