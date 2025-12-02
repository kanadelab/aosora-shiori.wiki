_This document has been translated from Japanese. Please check the [original document](10_プロジェクトファイル設定) if something seems incorrect or outdated, and submit an issue if needed._

----

# Project file settings
The following items can be set in ghost.asproj and debug.asproj.  
* Lines with commas are applied as settings if any of the following settings apply.  
* Otherwise, it is interpreted as a file name and read.
* Line comments can be made with `//`. (Block comments with `/* */` are not supported.)

The debug.asproj file is intended to be used only during development, with debug settings written into it, and then excluded during distribution so that debugging functions can be enabled only during development.

## limit_script_steps,[number]
The amount of internal processing of a script that can be handled in a single event. If an infinite loop occurs in a script, the ghost will stop. If the processing volume exceeds a certain amount, it will be considered an infinite loop and the execution will be forcibly interrupted, to avoid SSP stopping.
The default value (1,000,000) is large enough, but it can be changed if you have a specific need for it.  
Specifying 0 allows it to be unlimited, but it is not recommended.

## debug,[number]
Debug mode. Settings named Debug.* will not function unless this is enabled.  
0 is disabled, 1 is enabled. Disabled by default.

It is enabled automatically when you start debugging from the VSCode extension.

## debug.logfile.enable,[number]
If it is enabled and in debug mode, it creates a log file as debug.logfile.name.  

The log file can be written to with Debug.WriteLine(), etc.
0 is disabled, 1 is enabled. Enabled by default, but not functional by default because debug is disabled by default.

## debug.logfile.name,[file name]
Generates a log file with the specified filename. 
The default is `aosora.log` .

## debug.debugger.runtime,[Relative or absolute path from asproj]
Specifies the ssp.exe to use when debugging the ghost from the vscode extension.

The default value is `../../../../ssp.exe` .  
This is the relative path to SSP from `<ssp folder>/ghost/<ghost folder>/ghost/master`, which is the same location where the default SSP ghost "Emily" is installed. If Aosora is placed in the ghost/master folder of a ghost at the default ghost installation directory, you can start debugging without any configuration.