_This document has been translated from Japanese. Please check the [original document](07_06_Random) if something seems incorrect or outdated, and submit an issue if needed._

----

# Random

Random selection feature. There are not many functions at the moment, but more will be added as needed.

## Random.Select()
Randomly selects one element from a linear array.
```
local word = Random.Select(["Hey there", "Hey", "Yo"]);
```

## Random.CreateSelector()
Creates a selector object.  
This function returns an object that can be called as a function. When called, it randomly returns one element from the linear array passed to it.  

The object obtained by this function is the same as one created using the `function Name {...}` or `talk Name {...}` syntax. It uses duplicate avoidance to randomly select an internal object.
* Note: if a function is input as an argument to this function, it will be randomly selected and then called, returning the result, just as if created using the `function Name {...}` syntax. → [[OverloadedFunctionList|07_11_OverloadedFunctionList_(en-us)]]
* Calling it without arguments creates an empty selector object. This method is intended for special purposes.
```
local selector = Random.CreateSelector(["Hey there", "Hey", "Yo"]);
local word = selector();
```
Random.CreateSelector() creates a new object with duplicate detection each time it is used, so if you use Random.CreateSelector() every time you want to make a random selection, it will not be able to effectively avoid duplicates. It is better to create and use it as a unit variable or a local variable outside of a function.

## Random.GetIndex()
Generates a random non-negative integer between the two values.  
This can also be used when you want to randomly determine the index of a linear array.
```
local idx = Random.GetIndex(0, 10); // -> Random integer from 0-9
```
 
## Random.GetNumber()
Random real number.  
Generates a random decimal number between 0.0 and 1.0.
```
local n = Random.GetNumber(); // Random from 0.0-1.0
```