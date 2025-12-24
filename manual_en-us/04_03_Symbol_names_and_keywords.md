_This document has been translated from Japanese. Please check the [original document](04_03_シンボル名とキーワード) if something seems incorrect or outdated, and submit an issue if needed._

----

# Symbol names and keywords
A symbol name is a name that can be used when writing a script, such as for variables and functions.
Keywords are special words used by Aosora, such as `local` and `if`, and symbols cannot use these names.

# Characters that can be used in symbol names
* Half-width alphanumeric characters (except that the first character cannot be a number)
* _ and @
* Other multi-byte characters such as Japanese characters

Most ASCII symbols other than _ and @ are explicitly prohibited.

Keywords are programmatically recognized words, so symbols with the same name cannot be used. Reserved objects are pre-existing global variables. These also must not be overwritten. (Their members can be operated instead.)

# Keywords

The following are currently reserved as keywords. Some don't actually work, and some may be made available for use. It may change a lot in the future.
```
talk function word for while if else break continue
return local const true false try catch finally throw class member
init new print
```