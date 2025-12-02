_This document has been translated from Japanese. Please check the [original document](07_07_Reflection) if something seems incorrect or outdated, and submit an issue if needed._

----

# Reflection

It provides a simple reflection mechanism. In Aosora, symbol names such as variable names and function names are distinct, so it is not possible to connect event references and strings to jump to "HeadPoke" as you can in Satori. But with Reflection, data can be brought in as a string, so you can do something similar.
```
local a = 0;

//These get the same information
local b = a;
local c = Reflection.Get("a");

//These set the same information
a = 20;
Reflection.Set("a", 20);

//Like in Satori
local col = "Head";
local func = Reflection.Get( col + "Poke");
return func();
```

## Reflection.Get()
Gets a variable by name.

## Reflection.Set()
Sets a variable by name.