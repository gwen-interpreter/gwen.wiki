[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)

Meta Features
=============

Meta features are the automation glue in Gwen. They provide a clean separation between declarative and imperative specifications and are a powerful mechanism for eliminating redundancy. Meta features are loaded into the interpreter on startup and can be used to initialise and configure the environment context for engines at load time.

See also:
- [Associative Meta](https://github.com/gwen-interpreter/gwen/wiki/Runtime-Settings#gwenassociativemeta)
- [Gwen Meta = Gherkin Automation Bindings
](https://gweninterpreter.wordpress.com/2018/02/11/gwen-meta-gherkin-automation-bindings/)
- [Automation by Meta](https://gweninterpreter.wordpress.com/2015/01/12/automation-by-meta/)

Composable Step Definitions
---------------------------

### @StepDef Scenarios

Composable step definitions allow you to declaratively compose custom steps in terms of other steps to create what are effectively callable procedures that can optionally accept parameters. They are declared exactly like scenarios but are annotated with the `@StepDef` tag and bind a sequence of steps to an expression that serves as the callable name. StepDefs can be defined in both standard features and meta features and are cached in the interpreter's memory when loaded. They must be declared before any scenarios that use them, and are evaluated only when referenced by name in those scenarios or other StepDefs at runtime.

### StepDefs and Meta
Composable step definitions and meta features are powerful capabilities that are unique to Gwen. It is a good idea to always define step definitions in meta files so that..
 
- They do not clutter features
- They can be reused across features
- They are maintained in one place
- They separate configuration from specification

### StepDefs with Parameters
Parameters can be declared in StepDefs using the `<name>` syntax and dereferenced with `$<name>`.

Here we borrow an example from the [Gwen-Web](https://github.com/gwen-interpreter/gwen-web#why-gwen) project to to show how the query string used in a Google search can be parameterised (this example will be included in your Gwen workspace if you [install](https://github.com/gwen-interpreter/gwen-web/wiki/Getting-Started#install-instructions) Gwen-Web on your computer).

Feature File: `samples/google/Google.feature`
```gherkin
 Feature: Google search

Scenario: Perform a google search
    Given I have Google in my browser
     When I do a search for "Gwen automation"
     Then ..
```

Meta File: `samples/google/Google.meta`
```gherkin
 # Gwen meta features are defined in Gherkin too. They define locators 
 # and step definitions that are matched against steps in features to
 # find elements and perform browser operations. They are loaded into 
 # memory before feature execution commences.

 Feature: Google search meta

        # @StepDef annotated Scenarios are step definitions in Gwen. The
        # name of the Scenario becomes the name of the step def. Steps
        # in features that match this name are executed by Gwen by 
        # evaluating the sequence of steps defined in that step def.

@StepDef
Scenario: I have Google in my browser

          Gwen will match the name of this step def to the first step
          in the feature above and evaluate the steps that follow. These
          steps are matched against predefined steps in the Gwen Web DSL
          to perform browser operations for you at runtime.

    Given I start a new browser
     When I navigate to "http://www.google.com"
     Then the page title should be "Google"

@StepDef
Scenario: I do a search for "<query>"

          Gwen will match the name of this step def to the seconond
          step in the feature above and assign the <query> parameter to the
          value provided at the matching location. Gwen will then evaluate the
          steps below and resolve any $<query> references to that value.

    Given the search field can be located by name "q"
     When I enter "$<query>" in the search field
     Then the page title should be "$<query> - Google Search"
```

This meta and the step definitions in it can be reused by any other feature to perform a google search. 

Meta Strategies
---------------

See also:
- [Associative Meta](https://github.com/gwen-interpreter/gwen/wiki/Runtime-Settings#gwenassociativemeta) which can be enabled in conjunction with each strategy described here.

### Default Strategy

> The default Meta strategy is to have one meta file per directory within the structure of folders where your features reside.
- How you name your meta file does not matter, as long as it has a `.meta` file extension and there is only one per directory.

If your meta and feature files are in the same directory ..

```
samples/google/Google.feature
samples/google/Google.meta
```

.. then Gwen will auto discover and load the meta file when you launch the `Google.feature` file with the following command:

- Linux/Mac/PowerShell:
    ```
    ./gwen samples/google/Google.feature
    ```
- Windows DOS:
    ```
    gwen samples/google/Google.feature
    ```

---

If you have the meta and feature files in a directory structure such as the following ..

```
top-dir
top-dir/Google.meta
top-dir/search/Search-1.feature
top-dir/search/Search-2.feature
```

.. and you invoke Gwen on the top level directory ..

- Linux/Mac/PowerShell:
    ```
    ./gwen top-dir
    ```
- Windows DOS:
    ```
    gwen top-dir
    ```

.. Gwen will:

1. Load `top-dir/Google.meta` before executing `top-dir/search/Search-1.feature`
2. Reset and then load `top-dir/Google.meta` before executing `top-dir/search/Search-2.feature`

---

If you have the meta and feature files in a directory structure as follows however ..

```
top-dir
top-dir/Google.meta
top-dir/Google.feature
top-dir/search/Search.meta
top-dir/search/Search-1.feature
top-dir/search/sub-dir/Search-2.feature
top-dir/result/Result.meta
top-dir/result/Result.feature
```

.. then when you invoke..

- Linux/Mac/PowerShell:
    ```
    ./gwen top-dir
    ```
- Windows DOS:
    ```
    gwen top-dir
    ```

.. Gwen will:

1. Load `top-dir/Google.meta` before executing `top-dir/Google.feature`
2. Reset and then load `top-dir/Google.meta` followed by the `top-dir/search/Search.meta` before executing `top-dir/search/Search-1.feature`
3. Reset and then load `top-dir/Google.meta` followed by the `top-dir/search/Search.meta` before executing `top-dir/search/sub-dir/Search-2.feature`
4. Reset and then the `top-dir/Google.meta` followed by the `top-dir/result/Result.meta` before executing `top-dir/result/Result.feature`

But if you invoke ..

- Linux/Mac/PowerShell:
    ```
    ./gwen top-dir/search
    ```
- Windows DOS:
    ```
    gwen top-dir/search
    ```

.. then Gwen will auto-discover, load and execute only the meta and features from `top-dir/search` down since that is all it will have visibility to. In this case it will:

1. Load `top-dir/Google.meta` before executing `top-dir/Google.feature`
2. Reset and then load `top-dir/Google.meta` followed by the `top-dir/search/Search.meta` before executing `top-dir/search/Search-1.feature`
3. Reset and then load `top-dir/Google.meta` followed by the `top-dir/search/Search.meta` before executing `top-dir/search/sub-dir/Search-2.feature`

Meta loaded through the default strategy get 1st precedence and their contents therefore cannot be overridden by any of the other supported strategies described below.

### External Strategy

> For when you want to manage your meta and feature files in separate directories instead of alongside each other, or when you want all your common and reusable meta to be maintained and loaded from a single external directory.
- How you name or how many meta files you have per directory does not matter with this strategy as long as they all have a `.meta` file extension.

To load one meta file from an external directory, you can use the `-m` or `--meta` option to specify the path to meta file:

- Linux/Mac/PowerShell:
    ```
    ./gwen features/GoogleSearch.feature -m external-dir/Google.meta
    ```
- Windows DOS:
    ```
    gwen features/GoogleSearch.feature -m external-dir/Google.meta
    ```

To load all meta files from an external directory ..

- Linux/Mac/PowerShell:
    ```
    ./gwen features/GoogleSearch -meta external-dir
    ```
- Windows DOS:
    ```
    gwen features/GoogleSearch -meta external-dir
    ```

In this instance all meta files in the specified directory and its subdirectories will be recursively auto-discovered and loaded.

Meta loaded through the external strategy gets 2nd precedence and therefore their contents can be overridden by meta loaded through the default strategy.

### Import Strategy

> For when you want fine grained control over exactly what meta is loaded when.

This strategy enables you to import meta files into your feature files and have them loaded implicitly without having to specify their locations using `-m/--meta` command line option. This is useful for cases where you have many meta files and it is not practical to load all of them for every feature file. It is also useful for cases where the default and external strategies are insufficient for governing exactly what meta you want to load. 

> When using this strategy, it is important to ensure that the meta files you want to import are not located in or under any directories containing your features to prevent them from being auto-loaded by the default strategy. Similarly, they should also not reside in any directories containing meta files loaded by the external strategy if you are using that in conjunction with this strategy.

This approach can help avoid redundant meta loads and can also greatly improve performance and scalability when you have a many meta files and feature files to load and execute at any one time.

For example, say you have many meta files in a directory:

```
meta-dir/module-1.meta
meta-dir/module-2.meta
meta-dir/module-3.meta
..
meta-dir/module-N.meta
```

To load only one of them when executing a feature with the external meta strategy, you would have to explicitly specify which one to load using the `-m` command line option as follows:

- Linux/Mac/PowerShell:
    ```
    ./gwen -m meta-dir/module-1.meta test-1.feature
    ```
- Windows DOS:
    ```
    gwen -m meta-dir/module-1.meta test-1.feature
    ```

And to load all of them:

- Linux/Mac/PowerShell:
    ```
    ./gwen -m meta-dir test-1.feature
    ```
- Windows DOS:
    ```
    gwen -m meta-dir test-1.feature
    ```

Remembering exactly which meta to load for which features is impractical, and blindly loading all meta files to execute a feature that only uses one or some of them is wasteful and can degrade performance.

With meta imports, we can solve this problem do away with having to use the `-m` option altogether by adding the following annotation to the `Feature` declaration in each feature file. For example, we can declare precisely what meta the `test-1.feature` file should load by specifying an import annotation in that feature file itself as follows:

Feature file: `test-1.feature`:
```gherkin
 @Import("meta-dir/module-1.meta")
 Feature: test 1 feature

Scenario: scenario 1
    Given I want ..
    ..
```

Now we can simply just specify the feature on the command line as follows ..

- Linux/Mac/PowerShell:
    ```
    ./gwen test-1.feature
    ```
- Windows DOS:
    ```
    gwen test-1.feature
    ```

.. and Gwen will load the meta file specified in the import only before executing the feature.

You can add any number of meta imports to a feature. The following example imports two meta files.

Feature file: `test-2.feature`:
```gherkin
 @Import("meta-dir/module-1.meta")
 @Import("meta-dir/module-2.meta")
 Feature: test 2 feature

Scenario: scenario 1
    Given I want ..
    ..
```

You can also chain (or link together) meta imports across meta files. For example, if the `module-2.meta` should always require `module-1.meta`, then you can import the latter into the former:

Meta file: `meta-dir/module-2.meta`:
```gherkin
 @Import("meta-dir/module-1.meta")
 Feature: module 2 meta

@StepDef
Scenario: ..
    Given I want ..
    ..
```

Now any feature that imports `module-2.meta` will also implicitly import `module-1.meta`. In the following example ..

Feature file: `test-3.feature`:
```gherkin
 @Import("meta-dir/module-2.meta")
 Feature: test 3 feature

Scenario: scenario 1
    Given I want ..
    ..
```

.. when you invoke..

- Linux/Mac/PowerShell:
    ```
    ./gwen test-3.feature
    ```
- Windows DOS:
    ```
    gwen test-3.feature
    ```

 .. then both `meta-dir/module-1.meta` and `meta-dir/module-2.meta` only will be loaded (in that order) by Gwen before executing `test-3.feature` without you having to specify any meta locations on the command line.


The path to the meta file in all import annotations is relative to the workspace directory where Gwen workspace directory where Gwen is invoked.

If a recursive (or cyclic) import is detected in an import chain, Gwen will report it by throwing an exception with a message identifying the offending import and the file that it was declared in.

Meta loaded through the import strategy get last precedence and therefore can be overridden by meta files loaded through the external or default strategies.
