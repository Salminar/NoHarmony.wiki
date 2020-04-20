# Config variables list

All those variables can be changed in the `NoHarmonyInit()` methode if you want to change the default values.

* `Logging` : is a `bool` that tell if NoHarmony should write a log file or not. It's `true` by default, turning it to `false` makes NoHarmony completely silent.

* `LogFile` : is a `string` that determine the name of the file NoHarmony will use for it's logs. By default it's "NoHarmony.txt", the file will be created in Bannerlord bin directory, where is located the exe file.

* `MinLogLvl` : is an `enum` that determine the level of log you wants, from everything to the less : `LogLvl.Tracking`, `LogLvl.Info`, `LogLvl.Warning`, `LogLvl.Error`.

* `ObjectsToLog` : is an `enum` variable that tells which type of handled object should be logged. It's currently not used and left for compatibility issues with older versions.

* `LogDateFormat` : is a `string` variable that define the date format used by the logging methods. `dd/MM/yy HH:mm:ss.fff` by default (european style)