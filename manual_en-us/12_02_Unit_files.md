_This document has been translated from Japanese. Please check the [original document](12_02_ユニットファイル) if something seems incorrect or outdated, and submit an issue if needed._

----

# Unit files
Even if you use units to group scripts into separate functions, having multiple units means you have to write each one individually in ghost.asproj when using them, which is cumbersome.  
In such cases, use unit files.

Unit files are created with the `.asunit` extension, and allow you to separate the contents of ghost.asproj into different files.  
For example, create a file called file.asunit and list the scripts like this:
```
file1.as
file2.as
file3.as
```

In ghost.asproj, specify the unit file with `unit`.
```
unit,file.asunit
```

By doing this, the contents of file.asunit will be imported into ghost.asproj, so when applying the file to other ghosts, less content needs to be written in asproj.

* Within a unit file specified by `unit,(file name)`, you can specify the filename of scripts to load, or further specify another unit with `unit,(file name)`, but you cannot configure anything else.
  * This is to prevent the unit file from overriding special settings on the asproj side.
* File paths specified within a unit file are relative paths from the folder containing the unit file.
  * This may be useful when organizing units into folders.
* The function itself is a file loading specification, so it is not directly related to units.
  * There is no harm in combining different units into one unit file, or writing the main unit into a unit file.
* Even if the same script/unit file is specified multiple times throughout the project, it will not be loaded multiple times.