[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
Configurable Runtime Settings
=============================

Gwen provides several settings that you can configure to control certain runtime aspects. All settings are name value pairs. These settings can be configured in the following ways (in the order of precedence shown):

- System properties
  - Java `-D` options passed directly to the Gwen launch script in addition to standard [launch options](Command-Line-Interface#launch-options)
- User properties
  - Properties stored in a file called `gwen.properties` in your local user home directory
- Other properties files
  - Properties files passed into Gwen through the `-p` or `--properties` [launch option](Command-Line-Interface#launch-options). If a list of properties files is passed in, they are loaded in the order specified with the files at the start of the list having precedence over those at the end.

Once a setting has been set by one of the above, it cannot be overridden.

### Supported Settings

The following settings are common to all [gwen engines](Evaluation-Engines#available-engines) (See also: [gwen-web settings](https://github.com/gwen-interpreter/gwen-web/wiki/Runtime-Settings)):

| `gwen.feature.failfast` |
| :--- |
| Enables or disables fail fast mode at the feature level. If enabled, will fail a feature as soon as the first scenario in that feature fails before resuming with the next feature (if provided). <br/> - `true` to enable <br/> - `false` to disable <br/> - Default value is `true` |

| `gwen.feature.failfast` |
| :--- |
| Enables or disables fail fast mode at the feature level. If enabled, will fail a feature as soon as the first scenario in that feature fails before resuming with the next feature (if provided). <br/> - `true` to enable <br/> - `false` to disable <br/> - Default value is `true` |

| `gwen.feature.failfast.exit` |
| :--- |
| If enabled, will exit execution as soon as any step in a feature fails. <br/> - `true` to enable <br/> - `false` to disable <br/> - Default value is `false` |

| `gwen.report.overwrite` |
| :--- |
| Overwrites any previously generated [report](Evaluation-Reports) if enabled or creates a timestamped backup otherwise. <br/> - `true` to overwrite <br/> - `false` to create backup <br/> - Default value is `false` |

| `gwen.report.slideshow.framespersecond` |
| :--- |
| The default number of frames per second (speed) to select in the generated report slideshow. This setting is only applicable to engines that can take screenshots (like the [Gwen-web](https://github.com/gwen-interpreter/gwen-web/wiki) engine for example) because slideshows cannot be generated without them. <br/> - Default value is `1` |

| `log4j.configuration` |
| :--- |
| See: [How do I configure logging](FAQ#how-do-i-configure-logging) |

| `gwen.rampup.interval.seconds` |
| :--- |
| Sets the ramp up interval (in seconds) for staggered parallel execution. This setting is only applicable for parallel execution mode. If it is not set or is set to zero, then no staggering will occur (as per default behavior). |

| `gwen.report.suppress.meta` |
| :--- |
| Controls whether or not meta reports should be generated with HTML reports. If you have a lot of meta, suppressing the meta reports can save a lot of disk space. Enabling this setting does not suppress the hyperlinked stepdefs in feature reports (they will always be rendered). <br/> - `true` to suppress meta reports <br/> - `false` to enable meta reports <br/> - Default value is `false` |

### Environment Variables

In addition to the above settings, Gwen also supports the following environment variables:

| `JAVA_HOME` |
| :--- |
| By default, Gwen will run on the [Java](FAQ#what-version-of-java-do-i-need) version that is set on the system `PATH` of your environment. If you want to leave that as the default on your system and run Gwen on a different version of Java, then you can set the `JAVA_HOME` environment variable to point to that version. Note that if you set this variable, it must point to the root Java installation directory and not the `bin` directory that resides in it. |

| `JAVA_OPTS` |
| :--- |
| Use this to set the default Java options for every Gwen invocation. |

| `GWEN_CLASSPATH` |
| :--- |
| Use this to add external Java libraries (JARs) to the Gwen classpath.  For example, if you are using [SQL data bindings](SQL-Data-Bindings), then you will need to include the JDBC driver JAR for your database in this variable. Multiple entires can be separated using the standard classpath delimiter for your platform (`;` for Windows, `:` for Unix). |

---

The settings and system variables described in this page are common to all Gwen [engine](Evaluation-Engines#available-engines) implementations.  Each engine can also provide its own additional settings and variables.