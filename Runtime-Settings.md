[![Gwen logo](img/gwen-attractor.png)](The-Gwen-Logo)
Configurable Runtime Settings
=============================

Gwen provides several settings that you can configure to control certain runtime aspects. All settings are name value pairs. These settings can be configured in the following ways (in the order of precedence shown):

- System properties
  - Java `-D` options passed directly to the Gwen launch script in addition to standard [launch options](#Command-Line-Interface#launch-options)
- User properties
  - Properties stored in a file called `gwen.properties` in your local user home directory
- Other properties files
  - Properties files passed into Gwen through the `-p` or `--properties` [launch option](#Command-Line-Interface#launch-options). If a list of properties files is passed in, they are loaded in the order specified with the the files closer to the start of the list having precedence over those closer to the end.

Once a setting has been set by one of the above, it cannot be overridden.

### Supported Settings

The following settings are common to all [engines](Evaluation-Engines#available-engines):

- `gwen.feature.failfast`
  - Enables or disables fail fast mode at the feature level. If enabled, will fail a feature as soon as the first scenario in that feature fails before resuming with the next feature (if provided).
  - `true` to enable, `false` to disable 
  - Default value is `true`
- `gwen.feature.failfast.exit`
  - If enabled, will exit execution as soon as any step in a feature fails.
  - `true` to enable, `false` to disable 
  - Default value is `false`
- `gwen.report.overwrite`
  - Overwrites any previously generated [report](Evaluation-Reports) if enabled or creates a timestamped backup otherwise.
  - `true` to overwrite
  - `false` to create backup
  - Default value is `false`
- `gwen.report.slideshow.framespersecond`
  - The default number of frames per second (speed) to select in the generated report slideshow. This setting is only applicable to engines that can take screenshots (like the [Gwen-web](https://github.com/gwen-interpreter/gwen-web/wiki) engine for example). This is because slideshows cannot be generated without screenshots.
  - Default value is `1`
- `log4j.configuration`
  - See: [How do I configure logging](FAQ#how-do-i-configure-logging)

Each [engine](Evaluation-Engines#available-engines) can also provide its own additional settings.