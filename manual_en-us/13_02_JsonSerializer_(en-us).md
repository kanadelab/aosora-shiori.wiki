_This document has been translated from Japanese. Please check the [original document](13_02_JsonSerializer) if something seems incorrect or outdated, and submit an issue if needed._

----

# unit.std.JsonSerializer
Converts Aosora data to and from JSON strings.  
It uses the same mechanism as save data, so conversion and restoration are subject to the same rules as save data.

```
local str = JsonSerializer.Serialize(obj);
```
JsonSerializer.Serialize() converts Aosora data into a JSON string.  
It is similar to JavaScript's JSON.stringify().

```
local obj = JsonSerializer.Deserialize(str);
```
JsonSerializer.Deserialize() converts a JSON string to Aosora data. It returns null if it fails.  
It is similar to JavaScript's JSON.parse().