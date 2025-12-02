_This document has been translated from Japanese. Please check the [original document](07_05_Shiori) if something seems incorrect or outdated, and submit an issue if needed._

----

# Shiori
This is an object for accessing the reference information of SHIORI Events  
A typical usage is to use `Shiori.Reference[0]` to get the Reference0 of the event.

## Shiori.Reference
The Reference values of a SHIORI Event are stored as a linear array.
```
local r = Shiori.Reference[0];
```

## Shiori.Headers
General header information of a SHIORI Event is stored in an associative array.

## Shiori.SaoriValues
A linear array is stored.  
When Aosora is used as SAORI, the contents are returned as "Values" to the SHIORI that called it.

## Shiori.ResponseReference
A linear array is stored.  
By setting an element here, you can return a Reference value to the SHIORI Event's response.

For ghost-to-ghost communication, setting the target ghost name in Reference0 allows you to communicate with other ghosts that are running simultaneously.

Since the linear array is initially empty, when writing to it for the first time do not write to it like this:
```
Shiori.ResponseReference[0] = "ghost";
```
Instead, you must use something like this:
```
Shiori.ResponseReference.Add("ghost");
```

## Status information
Status values present in the SHIORI Event's "Status" header are stored as keys with a value of true.   
For example, it can be used for branching logic to check if the user is currently in a conversation:
```
if(Shiori.talking){
    //Processing
}
```