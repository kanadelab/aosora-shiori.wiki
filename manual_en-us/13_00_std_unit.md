_This document has been translated from Japanese. Please check the [original document](13_00_stdユニット) if something seems incorrect or outdated, and submit an issue if needed._

----

# std unit
A new "std" unit has been added to accomodate functionality that is less critical for ghost development than the "system" unit (where components like TalkTimer reside).  
Unlike the "system" unit, it does not have an implicit "use" specification, so it is best to use it via the "unit" keyword or write "use" in the file where you are using it.