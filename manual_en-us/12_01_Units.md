_This document has been translated from Japanese. Please check the [original document](12_01_ユニット) if something seems incorrect or outdated, and submit an issue if needed._

----

# Units
Units are a feature equivalent to namespaces and packages in other programming languages. Aosora doesn't have a concept like package management, and because it's a dynamic language, namespaces didn't seem right. So, I defined my own keyword, "unit".

In Satori, all dictionary words and sentences are treated equally. Therefore, when borrowing someone else's dictionary to create something, you always have to check for name conflicts between that dictionary and your own.
Aosora allows you to specify a "unit" for each file, allowing you to broadly categorize files. This means code you want to share with others can be given its own original "unit" name, minimizing conflicts with function names and such in other people's code.

```
unit myunit;

function MyFunc {
  return "Hello";
}
```

Specify the unit name after the "unit" keyword, followed by a semicolon.
A unit can only be specified once per file, and it must be in the outermost part of the file.

Writing it as above, the MyFunc function will become "the MyFunc function in the myunit unit".
Now let's prepare another file.

```
talk OnMouseDoubleClick {
  \s[0]{MyFunc()}
}

function MyFunc() {
  return "Hi!";
}
```

Now there is a MyFunc function with the same name in a different file.  
However, the MyFunc function in this file is the one that will be called by OnMouseDoubleClick.  
The "MyFunct function in the myunit unit" is located within a unit (or compartment) named myunit, so it is clearly distinguisted from this MyFunc.

To call myunit's MyFunc, write it like this:

```
talk OnMouseDoubleClick {
  \s[0]{unit.myunit.MyFunc()}
}
```

`unit.myunit` refers to the unit called myunit, and calls MyFunc within it.  
This approach reduces the risk of name collisions because accessing elements in another unit requires using the "unit" keyword.

## Implicit "main" unit
The code above and code from the Aosora 0.1 generation did not specify a unit.  
In this case, it is implicitly placed in the "main" unit. In other words, the code above is equivalent to the code below.

```
unit main; // This is not necessary

talk OnMouseDoubleClick {
  \s[0]{MyFunc()}
}

function MyFunc() {
  return "Hi!";
}
```

Here, MyFunc can also be called as unit.main.MyFunc(). (This is the calling method used outside the main unit.)

The main unit has two important characteristics to keep in mind.
* Scripts that do not specify a unit name are placed in the main unit
* SHIORI Events call functions or talks in the main unit

The second feature is very important. If code you share with someone needs to receive SHIORI Events, it would cause problems if the receiving ghost also uses the same SHIORI Event.
To prevent this from happening, SHIORI Events cannot be received outside the main unit.

That said, there are cases where you need to receive SHIORI Events, such as when using the `\q[]` selection tag. In those cases, simply deploy it to the main unit.
```
unit myunit;
function OnMouseDoubleClick {
 //Do something
}

//Write to a variable in the main unit
unit.main.OnMouseDoubleClick = OnMouseDoubleClick;
```

This way, you can write any variable from another unit to the main unit's OnMouseDoubleClick event. While this might not be a problem for custom event names, arbitrarily overriding commonly used events like OnMouseDoubleClick may cause problems for users.

It might be preferable if the user could control whether or not to override the main unit, such as by only overriding when the Setup function is called, as shown below.  
Also, in this case, if the user does not want to override, calling `unit.myunit.OnMouseDoubleClick` separately at an appropriate time could also be an option.
```
unit myunit;

function OnMouseDoubleClick {
 //Do something
}

function Setup {
  //Write to a variable in the main unit
  unit.main.OnMouseDoubleClick = OnMouseDoubleClick;
}
```

Finally, avoid using `system` or `std` in your own unit names.  
These names are reserved for built-in Aosora functionality, so it's best to avoid conflicts with them.

## Omitting unit names with "use"
Writing unit.myunit.X every time you want to call the functionality of another unit can be a bit tedious, so there's a way to abbreviate it.
By specifying the unit name after the "use" directive, you can access "myunit" directly without the "unit" keyword.
```
use myunit;

myunit.Setup();
```

In addition to "units", you can also specify "something within a unit". Therefore, specifying `myunit.Setup` allows you to omit the `unit.myunit` prefix when calling the "Setup" function.  
However, the scope of "use" is limited to "something within a unit". You cannot specify things like "a certain element of an associative array within a unit".
```
use myunit.Setup;

Setup();
```

Using an asterisk will call all elements within the specified unit as-is.
```
use myunit.*;

Setup();
```

The more you omit, the less you'll have to write, but you should avoid getting to the point where you can't tell which unit's functions you're calling.
It's best to limit omissions to frequently used elements.

Other points to note
* As with the "unit" specification, "use" can only be used at the outermost part of a file.
  * "use" affects the entire file.
* Even if you write `use myunit.*;` in the main unit, SHIORI Events will not directly call the functions in the "myunit" unit.
  * It is only to simplify the descriptions in that file.
* All scripts implicitly include the equivalent of `use system.*;`.
  * The "Shiori" used in Shiori.Reference[0], etc., actually belongs to the "system" unit and can be called with unit.system.Shiori, allowing it to be used in the same way as in Aosora0.1.
* All scripts implicitly include the equivalent of `use (the unit name of the file).*;`.
  * This is why you don't need to write the lengthy unit.X for your own unit.
* If a function call name conflicts with another unit's function call name due to "use", the one that was used first takes precedence.
  * Regardless of the order, specifications without an asterisk have higher priority than specifications with an asterisk.
    * The priority rules in this area are difficult to understand and may be subject to revision, so please avoid operations that may result in name conflicts.
  * Even if they share the same call name, since one is selected to call as shown here, it does not become a "call method that combines them and then selects randomly from among them".

## Hierarchical units
Units can be nested hierarchically (units containing other units) using periods.

Specifying a unit in this way will result in a statement like "the 'internal' unit within the 'myunit' unit".
Within the script of a nested unit, the `use` setting will include not only the `myunit.internal` unit but also the parent `myunit` unit.
```
unit myunit.internal;
```
This may be useful for separating functions that are used externally and functions that are only used internally.