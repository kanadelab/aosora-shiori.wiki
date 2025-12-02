_This document has been translated from Japanese. Please check the [original document](07_08_Saori) if something seems incorrect or outdated, and submit an issue if needed._

----

# Saori

SAORI-universal (SAORI in dll format) can be loaded. SAORI-basic (exe format) is not supported. You may be able to use the proxy DLL instead.

## Saori.Load() 
Loads SAORI.  
You can call the SAORI using Request() on the returned object.

The return value of "Request" is an associative array. The processing result is contained in "Result". If an error is returned, the error details are contained in "Error" If an error is returned during loading, it will result in a runtime error.
```
//Example of calling Satori as SAORI
local saori = Saori.Load("satori.dll");
function OnSaoriTest {
  return saori.Request("OnSaoriTest").Result;
}
```