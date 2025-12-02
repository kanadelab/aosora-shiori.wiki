_This document has been translated from Japanese. Please check the [original document](07_10_Debug) if something seems incorrect or outdated, and submit an issue if needed._

----

# Debug

Debugging related functions are available.  
Some functions will not work unless debug settings are enabled in the project file (ghost.asproj, debug.asproj).

In some programming languages, arguments entered into these functions may not be evaluated when not in debug mode. However, in Aosora, arguments are evaluated even when debugging functions are disabled.

## Debug.isEnabled
Returns true if debug mode is enabled, and false if it is not.  
This debug mode indicates when the asproj setting is enabled or when debugging is launced from VSCode, and is not related to the SHIORI debug mode on the baseware side.

## Debug.WriteLine()
Outputs debug logs.  
If the VSCode debugger is connected, the log will be output to VSCode.  
If log files are enabled in the asproj, logs are also output to those log files.
```
Debug.WriteLine("log...");
```

## Debug.Assert()
Assertions are only processed when in debug more or connected to VSCode.  

If there are no arguments or the first argument evaluates to false, it will raise an error that ignores "try" blocks and forces an error to be displayed.

This is a programming technique that helps investigate issues by establishing conditions that should occur under normal circumstances and immediately triggering an error if those conditions are not met.

The second argument can be used to add an error description. It is optional.

```
local test = Test();    //Processing that should return true
Debug.Assert(test, "Something's wrong!");
```