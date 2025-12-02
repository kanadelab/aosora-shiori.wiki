_This document has been translated from Japanese. Please check the [original document](04_01_関数を書く) if something seems incorrect or outdated, and submit an issue if needed._

----

## Writing a function
A function is a way to write a sequence of operations. The operations you write can be used from other functions, and can also be called by SHIORI Events.

This is the syntax for defining a new function.  
By defining a function with this notation, it will be called when a SHIORI Event with the same name occurs, and the return value (the value specified in the "return" statement) will be sent as a response.

Let's give it a try.
```
// Talk when the ghost is started
function OnBoot {
    return "\0\s[0]Hello!";
}
```
Typically, this notation is written at the outermost position of a script file (not inside another function).  
Doing so creates the function as a unit variable that can be called widely.

If written inside a function, the function is created as a local variable usable only within that function. This can be used if you want to prepare processing that will be used multiple times within a function.
```
// Function that takes no arguments
function OnBoot {
    return "\0\s[0]Hello!";
}

// Function that takes an argument
function HelloWorld(name) {
  return "\0\s[0]Hello, " + name + "!";
}
 
// Call-condition function
function HelloWorld if(Time.GetNowHour() > 16) {
  return "\0\s[0]Good evening, World!";
}
```

First write "function" to indicate that it is a function, then the function name, a list of optional arguments, and the calling condition. Finally, enclose the entire function in curly braces {}.

* Multiple function names may be specified, separated by commas.
  * Example: `function OnBoot, OnGhostChanged() { }`
* For fully dynamic typing, only names are given in the optional list of arguments.
  * Example: `function Func(arg1) { }`
* Multiple arguments can be passed, separated by commas.
  * Example: `function Func(arg1,arg2) { }`
* If there are no arguments, then the entire argument list can be omitted.
  * Example: function OnBoot { }
* A calling condition can be specified with if(...), positioned after the list of optional arguments.
  * Example: function OnBoot `if(Time.GetNowHour() > 16 ) { }`
  * While similar to the `if` block as a control statement, it works completely differently. For example, you cannot write an `else` block.
* Replacing "function" with "talk" creates a talk definition. Talks are treated as functions that return strings, so the method of calling and defining talks is the same. For more details, see the chapter on talk blocks.

## Arguments
Arguments are a way of passing data to a function.  
When written like this, the value `10` is passed when calling "Test", and becomes `arg1` within the "Test" function.

* If a function ia called with fewer arguments than it expects, null is passed for the missing arguments.
* If a function is called with more arguments than it expects, the extra arguments are ignored.
```
function Test(arg1, arg2){
  //Do something
}

Test(10, 20);
```

## Random overload
In Aosora, you can define multiple functions with the same name (talk name). This is called overloading.    
One of the functions with the identical name will be called at random. Functions with the same name have duplicate avoidance, so the same function will not be called again until every function with the name has been used once. 