_This document has been translated from Japanese. Please check the [original document](08_SHIORI_Eventの受け方) if something seems incorrect or outdated, and submit an issue if needed._

----

# How to receive SHIORI Events
I have mentioned it many times so far, but I will explain the reaction to SHIORI Events again.

When a SHIORI Event occurs, a talk or function with the same name that exists as a global variable is called with no arguments.

If the called function returns a string, it is used as the result. If it returns a function, it is called with no arguments and the result is used. If it returns anything else, it is converted to a string and the result is used.

Finally, if the string is empty, 204 No Content is returned to the baseware. If the string contains content, 200 OK is returned to the baseware.

However, events containing a period . will be called with the period converted to an at symbol @. This is because Aosora uses periods as operators, so they cannot be used in function names, etc. @ can be used in names instead.

Example: OnUpdate.OnDownloadBegin -> OnUpdate@OnDownloadBegin
```
// This is called
function OnUpdate@OnDownloadBegin {
    return "\0talk";
}
```