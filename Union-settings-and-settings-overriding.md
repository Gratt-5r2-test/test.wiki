For configuration, the package uses the configuration file `SystemPack.ini`. It will be generated after the first game launch. If you are a mod developer and use your own configuration file in your modification, then you can override the settings from `SystemPack.ini`. Use the `[OVERRIDES_SP]` section. The name of the overrided parameter must have the format `[section].[parameter]=[value]`. For example:
```ini
[OVERRIDES_SP]
GAME.SaveDATinASCII = true
SPLASH.KinescopeEffect = 0.5
```
Recommended not to change the parameters in the `[DEBUG]` section unnecessarily.

***
### See also
← [Recommendations](https://github.com/Gratt-5r2-test/test/wiki/Recommendations) | [Settings description](https://github.com/Gratt-5r2-test/test/wiki/Settings-description) →