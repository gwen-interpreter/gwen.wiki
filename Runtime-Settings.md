[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)

Configurable Runtime Settings
=============================

Gwen provides several settings that you can configure to control certain runtime aspects. All settings are name value pairs. These settings can be configured in the following ways (in the order of precedence shown):
  *   2. System properties passed through -D Java command line option
  *   3. ~/gwen.properties (user overrides)
  *   4. Properties files passed into Gwen through the -p/--properties command line option
  *      - These are loaded in the order provided so that later ones override earlier ones
  *   5. ./gwen.properties (working directory)
  *   
- System properties
  - Java `-D` options passed directly to the Gwen launch script in addition to standard [launch options](Command-Line-Interface#launch-options)
- User properties
  - Properties stored in a file called `gwen.properties` in your local user home directory
- Properties files passed to CLI
  - Properties files passed into Gwen through the `-p` or `--properties` [launch option](Command-Line-Interface#launch-options). If a list of properties files is passed in, they are loaded in the order specified with the files at the start of the list having precedence over those at the end.
- Workspace properties
  - `gwen.properties` file in the root Gwen working directory
- Global properties
  - ~/.gwen/gwen.properties (global properties)

### Masked Settings

> *Since gwen v2.31.0 and gwen-web v2.48.0*

Private or sensitive settings can be masked so that they appear as `●●●●●` in all Gwen logs, reports, errors and console outputs.  

> **TIP:** Avoid using sensitive settings with any web elements or operations that could potentially expose their values. Use them only in cases where there is minimal or no risk of exposure, for example, when entering passwords into protected fields that also mask or hide the entered value without exposing it on screen.

To mask the value of a setting named `my.private.value` for example:
- Define it as `my.private.value\:masked=secret` in your gwen settings/properties file
- Or as `my.private.value:masked=secret` through the JVM `-D` option

The default masking character `●` can be changed by assigning the [`gwen.mask.char`](#gwenmaskchar) setting to a different character if desired.

### Gwen Settings

> For web engine settings see: [gwen-web settings](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings#gwen-web-settings)

The following settings are common to all [gwen engines](Evaluation-Engines#available-engines):

---
##### `gwen.feature.failfast`
- Enables or disables fail fast mode at the feature level. If enabled, will fail a feature as soon as the first scenario in that feature fails before resuming with the next feature (if provided).
  - `true` to enable (default)
  - `false` to disable
---
##### `gwen.feature.failfast.exit`
- If enabled, will exit execution as soon as any feature step fails.
  - `true` to enable
  - `false` to disable (default)
---
##### `gwen.report.slideshow.framespersecond`
- The default number of frames per second (speed) in generated slideshow
  - default is `1`
---
##### `gwen.report.overwrite`
- Overwrites any previously generated report if enabled or creates a timestamped backup otherwise
  - `true` to overwrite (default)
  - `false` to create backup
---
##### `log4j.configuration`
- File path or local file URL to log4j configuration file. Be sure to use forward slashes instead of backslashes.
  - Example: `file:/path-to-log4j-config-file`
  - If not specified, then the log4j.properties bundled in the binary is used (default)
---
##### `gwen.rampup.interval.seconds`
- Sets the ramp up interval (in seconds) for staggered parallel execution (supported for parallel execution mode only).
  - If it is not set or is set to zero, then no staggering will occur (default). 
  - See also: Add ramp up interval for [staggered parallel execution](https://github.com/gwen-interpreter/gwen/wiki/FAQ#can-i-set-a-ramp-up-interval-for-staggered-parallel-execution)
---
##### `gwen.report.suppress.meta`
- Controls whether or not meta reports should be suppressed when generating HTML reports.
  - `true` to suppress meta reporting
  - `false` enable it (default)
---
##### `gwen.auto.discover.meta`
- Controls whether or not to enable or disable automatic discovery of meta files. Disabling this will prevent Gwen from automatically discovering and loading meta files in the path of an executing feature, forcing the user to control explicitly through the `-m/--meta` command line option which meta files to load.
  - `true` to enable (default)
  - `false` to disable 
---
##### `gwen.auto.discover.data.csv`
- Controls whether or not to enable or disable automatic discovery of CSV data files. Disabling this will prevent Gwen from automatically discovering and loading CSV files in the path of an executing feature, forcing the user to control explicitly through the `-i/--import` command line option which CSV files to load.
  - `true` to enable (default)
  - `false` to disable 
---
#### *Since v2.18.0*
---
##### `gwen.assertion.mode`
- Controls whether or not hard, soft or sustained assertions are enabled.
  - `hard` to halt execution on first assertion error and report failure (default)
  - `soft` to collect all assertion errors and continue execution whilst reporting them as failures
  - `sustained` to collect all assertion errors and continue execution without reporting them as failures
---
#### *Since v2.22.1*
---
##### `gwen.state.level`
- Controls if state is maintained at the feature or scenario [level](https://github.com/gwen-interpreter/gwen/wiki/State-Levels) during execution.
  - `feature` to give each feature a state that is shared across scenarios (default)
  - `scenario` to give each scenario a new state that is not shared across scenarios

---
#### *Since v2.23.0*
---
##### `gwen.feature.mode`
- Controls whether or not to enforce declarative or imperative features.
  - `imperative` to permit imperative steps in features (default)
  - `declarative` to prohibit imperative steps in features and force them to meta. Consider also enabling [`gwen.associative.meta`](#gwenassociativemeta) with this option.

---
#### *Since v2.24.0*
---
##### `gwen.associative.meta`
-   If enabled, then if a meta file has the same name (excluding file extension) and is 
    in the same location as a feature, then Gwen will load that meta last for that feature only 
    and skip over all other meta in the path to the feature that is associated in same way to any 
    other features. This enables users to define meta that is bound to one feature only by defining 
    it in a meta file in the same location as the feature and naming it with the same name as the 
    feature but with the .meta extension instead (handy for cases where a meta per feature is desirable).
  - `false` to disable (default)
  - `true` to enable ([`gwen.auto.discover.meta`](#gwenautodiscovermeta) must also be enabled (which it is by default))

---
#### *Since v2.25.0*
---
##### `gwen.behavior.rules`
- Determines whether strict or lenient rules around *Given-When-Then* usage should be enforced in features. Note 
  that `gwen.behaviour.rules` is an alias for this setting.
  - `strict` : enforces the following rules and reports errors if they are violated by features:
     - Steps in scenarios and backgrounds must satisfy *Given-When-Then* order
     - *Given* steps must set context
     - *When* steps must perform actions
     - *Then* steps must perform assertions
     - *But* steps must perform assertions (and are permitted after *Then* steps)
     - `StepDefs` tagged with:
       - `@Context` : can only be called by *Givens*
       - `@Action` : can only be called by *Whens*
       - `@Assertion` : can only be called by *Thens* or *Buts*
  - `lenient` : no such rules are enforced (default)

---
#### *Since v2.26.0*
---
##### `gwen.feature.dialect`
- Sets the default [dialect](https://cucumber.io/docs/gherkin/reference/#gherkin-dialects) for Gherkin keywords in feature files and the REPL console (so you don't have to set the `# language` header in every feature file). Default is `en`. Note that dialects do not apply to meta files which must use English keywords.
---
#### *Since v2.28.0*
---
##### `gwen.parallel.maxThreads`
- Determines the maximum number of concurrent threads used for parallel execution. 
  - Number denoting the max number of threads to use (must be greater than one)
  - Defaults to the number of available processors on the host platform if not specified or if over specified
---
#### *Since v2.31.0*
---
##### `gwen.mask.char`
- Sets the masking character to use for hiding [Masked Settings](#masked-settings) from view.
  - Default value is the `●` character.

### Environment Variables

In addition to the above settings, Gwen also supports the following environment variables:

---
##### `JAVA_HOME`
- By default, Gwen will run on the [Java](FAQ#what-version-of-java-do-i-need) version that is set on the system `PATH` of your environment. If you want to leave that as the default on your system and run Gwen on a different version of Java, then you can set the `JAVA_HOME` environment variable to point to that version. Note that if you set this variable, it must point to the root Java installation directory and not the `bin` directory that resides in it.
---
##### `JAVA_OPTS`
- Use this to set the default Java options for every Gwen invocation.
---
##### `GWEN_CLASSPATH`
- Use this to add external Java libraries (JARs) to the Gwen classpath.  For example, if you are using [SQL data bindings](SQL-Data-Bindings), then you will need to include the JDBC driver JAR for your database in this variable. Multiple entires can be separated using the standard classpath delimiter for your platform (`;` for Windows, `:` for Unix).
---

The settings and system variables described in this page are common to all Gwen [engine](Evaluation-Engines#available-engines) implementations.  Each engine can also provide its own additional settings and variables.