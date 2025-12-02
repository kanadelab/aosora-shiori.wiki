_This file has been translated from Japanese. There may be inaccuracies or outdated information. Please cross reference with the [original file](プログラミングガイド) if something seems strange, and submit an issue or correction if needed._

_Translation notes:_

_- The term "talk" is often used in Japanese ghosts for what the English-speaking community would call a "dialogue", and is treated as a noun. Because "talk" is baked into the notation of Aosora, it will be used in the Japanese way on this page to avoid confusion. Please consider "a talk" to be a dialogue or script that would be displayed in the ghost's balloon._

_- "蒼空" is translated as "Aosora" or "aosora-shiori", but if you translate it semantically from Japanese, it may be translated as "blue sky" or "Aozora". Please be aware of this if you are using machine translation to view Japanese documents._

----

Corresponding version: 0.1.12

This article is a guide to developing ghosts using Aosora (蒼空 / aosora-shiori). However, since Aosora itself is not yet complete, please keep in mind the potential for wobbly specifications, a lack of common features, and destructive changes in the future. Also, there may be lots of errors and crashes. For now, this article is written to give you enough information to try out the SHIORI.  

The github repository is here. If you would like to tinker with the contents of the demo ghost, you can get it from the Releases here. However, while you are free to copy and paste files under ghost/master, the ghost is using a freeshell, so please check the readme.txt file on the freeshell side to make sure there no problems using the files under shell/master.

## Files that need to be prepared

These are the files and settings required to start Aosora. These files are placed under ghost/master. In addition, descript.txt and other files for ghosts are prepared in the same way as for other SHIORI.

### aosora.dll

This is the main SHIORI file, which is placed in the same position as satori.dll.

### ghost.asproj

This is a configuration file for Aosora, to be placed in the same folder as aosora.dll and with this name. The content is a list of relative paths to script files to be loaded. Note that if a script file is not included here, it will not be loaded even if it exists in ghost/master. If you change the files to be loaded by updating ghost.asproj in a network update, you can prevent the ghost from loading the script file without deleting it by using delete.txt on the baseware side.

debug.asproj, which is used to write debug settings, is also loaded if available.  
See the "Project file settings" section for details.

### Script file

The name *.as is used as a standard name, but for now, as long as ghost.asproj is used to load the file, any extension can be used.

## How to write scripts

Scripts can be written in the same file for both programming language-like function notation, and Satori-like talk (dialogue) notation. For this reason, they are separated into function blocks and talk blocks, and each uses its own respective notation.

Roughly...  
talk TalkName { dialogue here }  
function FunctionName { function here }  
... It looks like this.

## Function block

In a function block, a block is used to write program code like a typical script. In addition to the area inside of the function definition, areas outside of the definition are also treated as a function block.

### Comment

Comments can be written as line comments with // and range comments with /* */. You can probably think of them as the same as in C# or Javascript. This can only be used within a function block, so right now comments can't be used in a talk block.

## Function definition

Notation for setting up a new function. (Known issue: Do not use this notation inside of functions or talks. It writes to a global variable, so if you write it in a function, the same content will be added to the function set every time it is executed.)

```
//Format
function (FuncName) [,(FuncName2) ...] [ (args...) ] [if( (condition) )] {

  // code

}
  
//Common types of functions
function HelloWorld(name) {
  return "\0Hello, " + name + "!" ;
}
 
//Call-condition function
function HelloWorld() if(Time.GetHour() > 16) {
  return "\0Good evening, World!";
}
```

First write "function" to indicate that it is a function, followed by the function name, a list of optional arguments, and the calling condition. Finally, enclose the entire function in curly braces { }.

* Multiple function names may be specified, separated by commas.
  * Example: function OnBoot, OnGhostChanged() { }
* For fully dynamic typing, only names are given in the optional list of arguments.
  * Example: function Func(arg1) { }
* If there are no arguments, then the entire optional argument list can be omitted.
  * Example: function OnBoot { }
* A calling condition can be specified with if(...), positioned after the list of optional arguments.
  * Example: function OnBoot if(Time.GetHour() > 16 ) { }
  * It is similar to the "if block" described below, but works quite differently. For example, you cannot write an else block.
* Replacing "function" with "talk" makes it a talk definition. Talk is treated as a function that returns a string, so the method of calling and defining talks is the same. Only the contents use the talk block notation.

When writing a condition part, the coloring of the VSCode extension is wrong, but this is due to a bug in the VSCode extension. I am looking for someone to help with regular expressions.

### Expressions and statements

In a function block, you can write expressions and statements. All statements must end with a semicolon ; except for statements ending in braces { } such as if statements like if(cond) { }.

### local statement / local variable declaration

Local variables can be declared.
```
local name = 10.0;
```

A statement beginning with "local" is a local variable declaration statement. There may be no assignment expression, in which case null is assumed to have been assigned.

## if and else statements

Conditional branches can be set up.
```
local a = 19;
local b = 29;

if( a == 10 )
  a += 5;
 
if(a < b){
  return a;
}
else {
  return b;
}
```
* The condition part must always be enclosed in parenthesis ().
* After the "if" and "else" statements, a code block can be written enclosed in curly braces { }, or if it is a single statement the curly braces can be omitted.
* You can use multi-step branching with if - else if - else.

### for statement

The for loop statement is useful for creating a range loop.
```
local result = "";
for(local i = 0; i < 10; i++){
  result += i;
}
```

In the parenthesis of the "for", write an initialization expression, a condition expression, and an increment expression, each separated by semicolons. As an exception, the local statement can be used in initialization expressions.

1. Execute initialization expression
2. Execute the condition expression
3. If the result of the condition expression evaluates to false, the for loop ends and the program proceeds to the next statement.
4. Execute the body block of the for statement
5. Execute the increment expression
6. Return to 2 and evaluate the condition expression again

### while statement

The "while" statement implements a general conditional loop.  
Each time it attempts to process one of these statements, it evaluates the condition part and executes it as many times as it can as long as it is true. If it is false, it proceeds onward.
```
local a = 0;
while(a < 0) {
  a += 3;
}
```
### break statement

Leaves one running loop.
```
while(true) {

 //Leaving the loop
 break;

 //This section is not executed

}
```
### continue statement

Advance one running loop to the next iteration.
```
for(local i = 0; i < 10; i++ ){

  if(i < 5){
    continue;
  }

  //If the "continue" is executed, this section is not executed
}
```
### return statement

The "return" statement is used to return a function or terminate it in the middle of a function.
```
function Func {
  return 2;
}
```

### Calculation formulas, etc.

#### Assignment =
  * Sets the contents of a variable
#### Compound assignment +=, -=, *=, /=, %=
  * Assignment with operations.
#### Postfix increment ++, decrement --
  * Add 1.0
  * Prefix increments are not available.
#### Unary plus or minus +, -
  * Positive/negative reversal, etc.
#### Addition +
  * Add the values together.
  * Numerical values are added together as numbers.
  * Strings are joined together. If one of them is a string, the other is converted to a string and then joined.
#### Subtract -, Multiply *, Divide /, Remainder %
  * Numbers are calculated together. Anything else is NaN.
#### Relational operator ==, !=, >, <, >=, <=
True if the two values on the left and right are compared and true, otherwise false.
  * == If equal
  * != If not equal
  * \> If the left side is larger than the right side
  * \< If the right side is larger than the left side
  * \>= If the left side is larger than or equal to the right side
  * \<= If the right side is larger than or equal to the left side

If both can be converted to numerical values, the comparison is performed as numerical values. If not, they are converted to strings, and the string code points (in alphabetical order) are compared. When checking for a match, if the data types on the left and right are the same, it compares them without conversion.

#### Logical operators &&, ||, !
  * "and", "or", and "not", respectively.
  * "and" and "or" have short-circuit evaluation, so if the result is determined by evaluating the left side, the right side will not be evaluated.

#### Object member operator .
  * References the contents of an object such as an associative array, in the form of Obj.key
  * If you use numeric values for keys, this is not supported so you will need to use index references.

#### Index reference [ ]
  * References the contents of an object such as an associative array, in the form Obj["Key"]

#### Calculation order specification
The order of calculation can also be specified using parenthesis ( ).

### Object initialization expression

In addition to calculation formulas, these are formulas for creating objects.

#### Associative array initialization expression { }
The initialization expression for an associative array is written using the notation "name:value" inside curly braces { }. Multiple entries can be separated by commas. Only characters that can be used as symbol names can be used for the name, but various expressions can be used for the value.
```
local a = {
  b: 12,
  c: "12345"
};
```

Although it is similar to an if statement, it is an expression and not a code block, so a semicolon ; is required even though it ends with a brace { }.

#### Linear array initialization expression [ ]
Values can be listed inside brackets [ ], separated by commas. An array will be created with the contents in that order, starting from 0.
```
local a = [0,1,2,3,4,5];
```
Versions up to demo4 generated an associative array with index keys, but now it generates a linear array object. Elements can be retrieved using the subscript [ index ], and available methods are listed in the "Built-in objects" section.

### Function expression
Function initialization expressions beginning with "function" return a function object. Function expressions are also terminated with braces { }, but since they are part of an expression, they still require a semicolon.
```
local a = function(){ return 1; };
a();
```
Function expressions are the same in the sense that they create functions, but there are differences. A function expression creates a function itself, while a function definition adds a function to a set of function objects. Therefore, a function expression does not have a function name or a calling condition.

#### Shorthand notation of function expressions
This is an abbreviation that can be used in place of function() by enclosing the list of optional arguments in ||. If there is only one expression in the list, return can also be omitted.
```
local a = || { 1; };
a();
 
local b = |n| { "1234" + n; }
b("5678");
```
## Talk block 

A talk block is a block for writing the main text of a dialogue. Talk blocks use a different syntax from function blocks and should be considered separately.
```
talk Talk() {
  Hello!
}
```
In a talk block, the behavior of each line in the block is determined by special characters at the beginning of the line. Half-width spaces and tabs at the beginning of a line are ignored until there is another character, to allow for indentation.

### No indication at the beginning of a line

If there is no indication of the beginning of a line and text is written directly, the text up to the end of the line will be treated as dialogue. If the text is on the second or subsequent line, \n tags are automatically inserted. You can use variable expansion with { } just like you can in string literals.
```
talk Test {
  Hi!
}
```
### Jump >

Lines beginning with a greater than sign > are jump instructions. The execution of the dialogue is interrupted there and the function at the jump destination is called.
```
talk Test {
  >NightTalk: Time.GetNowHour() > 19
  >Talk(40)
}
```
Fill in the symbol to jump to after the greater than sign >. You can also add optional arguments in parenthesis ( ). You can optionally add a colon : followed by a condition expression. If a condition expression is present, it will attempt to execute the jump instruction only if it evaluates to true.

If the jump destination symbol is not a callable object such as a function, processing continues to the next line without jumping. The same is true if the jump destination has a calling condition and there is no jump destination.

### Speaker designation 1:, ::

Lines beginning with a colon or number + colon are speaker designations.

* 0: \0 will speak
* 1: \1 will speak
* 2: \p[2] will speak
* : If \0 is in a talking state, switch to \1. Otherwise switch to \0.
* If the speaker is not specified at the beginning of the talk block, it will start with \0 as the speaker.

```
talk UsageExample1 {
  : The sakura side will talk.
  : The kero side will talk.
  0: The sakura side will talk.
  1: The kero side will talk.
  : The sakura side will talk.
}
 
talk UsageExample2 {
  The sakura side will talk.
  : The kero side will talk.
}
```
Indentation on the right side of : is also ignored, but if you want to start with a space, you can use two colons :: to avoid ignoring the indentation on the right side.

### Talk join rules

If there is a specific speaker designation or a scope switching designation at the beginning of a line, "\n\n[half]" is automatically inserted after the scope-switching tag if that scope has been switched to at least once before.

Satori's behavior of automatically adding linebreaks when switching scopes is used as a reference.

This rule applies to each line of a talk block, jump > concatenation of previous and next dialogues, and AddTalk() for strings. It does not apply to simple string concatenation in function blocks.

## Data type

The following data types are available in Aosora

### Number

Numeric data. There is no distinction between integer and decimal numbers, so dividing integers by each other results in a decimal number. Internally, it is a 64-bit floating-point number, so calculation errors may occur when expressing large or small values. In addition, a special value called NaN (not a number) may be obtained as a result of a calculation when the calculation could not be performed. This is also one of the numeric types.

### Character string

String data.

### null

Indicates that there is no data. In Aosora, null is used for both the absence of a variable and the presence of a variable with no value.

### Boolean value

It is a binary value of true and false. In Aosora, if a condition expression directly contains true or false, it is evaluated as is. But for other data types, null and 0 are evaluated as false and all others are evaluated as true.

### Object

The only data type that doesn't fit into any of the other categories is an object. Objects include arrays, collections of functions, etc. Unlike other values, objects are passed by reference.

### String literal

String literals are enclosed in double quotation marks " " in function blocks. The following embedding functions are available within string literals and within the body of talk blocks.
Enclosing a string with back quotes ` ` is treated the same way. You cannot use double quotes within a string enclosed in double quotes because they are interpreted as the end of the string, and likewise you cannot use back quotes within a string enclosed in back quotes for the same reason, so choose according to the situation.

## Embedding values

If you enclose an expression in curly braces { }, it is converted to a string and embedded. If you try to embed a non-string, it will be converted to a string and then embedded. If you try to embed a function, it will be called without any arguments and then the result will be embedded.
```
local a = 1234;
local b = "This month's allowance is {a} yen!";
```
### Block embedding

Code blocks can be placed within strings by enclosing them in curly braces with a percent symbol %{ }. However, the result will not be converted to a string. This is mainly used when you want to perform processing within a talk block.
```
talk Talk {
  %{
    local a = 1234;
  }
  This month's allowance is {a} yen!
}
```
### Escape

At the moment, there is no escape sequence functionality. The '\' used in SakuraScript is not an escape. If you want to avoid embedding, etc., use "raw strings".

### Raw strings

If a string is enclosed in single quotes ' ' instead of double quotes " ", then "embedded values" and "embedded blocks" will be ignored and the entire range will be treated as a string.

## Built-in objects

Functions that are often used in ghosts or are required for script operation are provided in the form of built-in objects.

### Reflection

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
return func()
```

### Shiori
An object for accessing SHIORI Event Reference information. You can get the reference with Shiori.Reference[].
```
local r = Shiori.Reference[0];
```
### Save

An object for saved data. You can save any content you want by writing it to Save.Data. Saved data is stored in savedata.asv. It is recommended to exclude this file from network updates.

An internal event called OnAosoraDefaultSaveData occurs before the save data is loaded, so if the default save data is written to Save.Data at that time, it will be overwritten when the save data is loaded.

For now, Save is the only object that manages information to be saved in Aosora, so information that is not saved on the baseware side should be saved here.
```
function OnAosoraDefaultSaveData {
  Save.Data.UserName = "big brother";
}
 
talk OnBoot {
  Hi! {Save.Data.Username}!
}
```
Numeric values, bools, nulls, strings, associative arrays, and linear arrays can be saved, but other types of objects (functions and built-in objects) cannot be saved and are ignored even if stored in Save.

### Time

Date and time acquisition.
```
local hour = Time.GetNowHour(); // Current hour
local minute = Time.GetNowMinute(); // Current minute
local year = Time.GetNowYear(); // Current year
local month = Time.GetNowMonth(); // Current month
local date = Time.GetNowDate(); // Current day
```
### TalkTimer

Timer for talk activation, used to activate petting responses and random dialogues that are not directly defined as SHIORI Events.
```
// Event executed after loading saved data
// It is recommended to set TalkTimer at this time unless there is a specific reason not to
function OnAosoraLoad {
  TalkTimer.RandomTalk = RandomTalk;
  TalkTimer.KeyRandomTalkIntervalSeconds = 120;

  TalkTimer.NadenadeTalk = OnNadenade;
}
 
talk RandomTalk {
  Random dialogue.
}
 
talk OnNadenade {
  I was petted.
}
```
#### TalkTimer.RandomTalk

Function to call random dialogue.

#### TalkTimer.KeyRandomTalkIntervalSeconds

Random dialogue interval in seconds.  
If 0 is specified, there is no random dialogue.

#### TalkTimer.RandomTalkElapsedSeconds

Seconds elapsed since the last random dialogue.  
If this exceeds KeyRandomTalkIntervalSeconds, a random dialogue is generated.

It can be reset to 0 at any time, such as when updating KeyRandomTalkIntervalSeconds  

#### TalkTimer.NadenadeTalk

Function to call petting responses.

#### TalkTimer.NadenadeMoveThreshold

When OnMouseMove events occur repeatedly for the same collision, and the number of such events exceeds this value, a petting response will occur.  

In other words, the sensitivity level of being petted. The default is 50.  

When OnMouseLeave, OnMouseHover, or OnMouseMove for another collision occurs, it starts counting again from 0.  

#### TalkTimer.NadenadeActiveCollision

The collision identifier for the collision that triggers the petting response.

It is not recommended to write values to it.

#### TalkTimer.NadenadeMoveCount  

Number of occurrences of OnMouseMove to be compared against NadenadeMoveThreshold.

It is not recommended to write values to it.

#### TalkTimer.RandomTalkQueue
If it is an array and has elements, the first element will be removed and spoken instead of RandomTalk when RandomTalk is called.  
This is used when you want to reserve the next and subsequent talks.
```
talk FirstTalk{
  %{ TalkTimer.RandomTalkQueue = [SecondTalk, ThirdTalk]; }
  1st talk
}

talk SecondTalk {
  2nd talk
}

talk ThirdTalk {
  3rd talk
}
```

### TalkTimer.CallRandomTalk()
Invokes random talk and returns the result.  
Just like when random talk occurs due to the timer, if there is a RandomTalkQueue it will be used and the random talk timer will be reset.  
This is used when you want to do random talk from a menu, etc., the same way as a random talk that occurs over time.

### Random

Random selection feature. There are not many functions at the moment, but more will be added as needed.
```
//Randomly pick one from a linear array.
local word = Random.Select(["Yes", "Yeah", "Yep"]);

//Random natural number between two values
local idx = Random.GetIndex(0, 10); // -> Random integer from 0-9
 
//Random real number
local n = Random.GetNumber(); // Random number from 0.0-1.0
```
### TalkBuilder

Controls the mechanism for assembling the return value of talk blocks.
```
//String to be inserted at line breaks. Default is \n
TalkBuilder.Current.AutoLineBreak = "\n";
 
//String to be inserted as a newline when switching scopes. Default is \n\n[half]
TalkBuilder.Current.ScopeChangeLineBreak = "\n\n[half]";
 
//The contents of TalkBuilder.Current are reset to their default values every time an event is processed.
//The default value itself can be changed by writing TalkBuilder.Default.*
```
### Saori

SAORI-universal (SAORI in dll format) can be loaded. SAORI-basic (exe format) is not supported. You may be able to use the proxy DLL instead.

You can load SAORI with Saori.Load() and call Request() on the returned object. If an error is returned, Error will contain the error details. If an error is returned when loading, it will result in a runtime error.
```
//Example of calling Satori as SAORI
local saori = Saori.Load("satori.dll");
function OnSaoriTest {
  return saori.Request("OnSaoriTest").Result;
}
```

### Debug

Debugging-related functions are available.  
Some of them will not work unless you enable debug settings in the project files (ghost.asproj, debug.asproj).

```
//Debug setting required. Append contents to log file.
//If debugging from vscode extension, display on vscode as well.
Debug.WriteLine("log...");
```

### Numeric types

Numeric types have functions that can be called as members.
```
local val = 10.3;
 
local r = val.Round();  //Round to the nearest whole number
local f = val.Floor();  //Round down to the nearest whole number
local c = val.Ceil();   //Round up to the nearest whole number

//If you enclose it in parenthesis, you can call it without making it a variable (without parenthesis, it is an error because it is confused with a decimal point).
local a = (65).ToAscii(); // "A" -> Converts values from 1-127 to ASCII characters. For example, to retrieve the byte-1 value (0x01).
```
### Character string

Strings have functions that can be called as members. Where an index is specified, it should be specified in characters, not bytes.
```
local a = "12345,6,789";
 
local st = a.StartsWith("123"); // true -> Whether the string begins with "123"
local en = a.EndsWith("789"); // true -> Whether the string ends with "789"
local ct = a.Contains("34"); // true -> Whether it is included in the string
local sp1 = a.Split(","); // ["12345", "6", "789"] -> Split by ","
local sp2 = a.Split(",", 2);  // ["12345", "6,789"] -> Split by ",", maximum of 2 pieces
local idx = a.IndexOf("3"); // 2 -> Get the index of "3"
local su1 = a.Substring(idx, 0); // "345,6,789" -> Extract specified bytes from a given number of bytes
local su2 = a.Substring(idx); // "345,6,789" -> Number of characters in SubString() is optional
local re = a.Replace("12345", "A"); // "A,6,789" -> String substitution
local ta = a.AddTalk("\0AAAA"); // -> Combine with "Talk join rules" (see talk block)
local len = a.length; // -> Get the string length

local text = "abcDEF";
local up = text.ToUpper(); // "ABCDEF" -> Convert one-byte alphabet characters to uppercase
local lw = text.ToLower(); // "abcdef" -> Convert one-byte alphabet characters to lowercase
```
### Associative arrays

If there are contents in an associative array that match each name, the contents of the associative array take precedence.
```
local items = {key: "value"};
local len = items.length;  //Number of elements
items.Clear(); //Remove all
items.Remove("key"); //Delete by key
items.Add("key2", "value2"); //Add (ignored if duplicate)
items.Contains("key2"); // Check for existence
local keys = items.Keys(); // Get a linear array of the keys
```
### Linear array
```
local items = [1,2,3];
items.Add(4); // Add an element at the end
items.AddRange([5,6,7]); //Array elements are grouped together and added to the end
items.Insert(1, 1.5); // Add an element at position items[1] and shift the rest back
items.Remove(2); // Delete an element (close the gap)
items.Clear(); // Remove all
local len = items.length; //Number of elements
```
### All data types

These functions are common to all data types. However, if there are duplicate names in associative arrays, etc., the associative arrays take precedence.

```
local num = 1234;
local str = "456";
 
local a = num.ToString(); // Convert to string
local b = str.ToNumber(); // Convert to number
local c = str.ToBoolean(); // Convert to boolean
 
// The following are determined based on what the current type is, not on whether conversion is possible
local d = str.IsString(); // If it's a string
local e = str.IsBoolean(); // If it's a boolean
local f = num.IsNumber(); // If it's a number
local g = num.IsObject(); // If it's an object
local h = num.IsNan();  // If it's NaN (always false if not a numeric type)
local i = num.IsNull(); // If it's null
local j = num.InstanceOf(Map); // If it's an associative array
```
### Keywords and reserved objects

Keywords are programmatically recognized words, so symbols with the same name cannot be used. Reserved objects are global variables that already exist. These also must not be overwritten. (However, their members can be manipulated.)

#### Keywords

Some of these keywords are reserved for now, although some do not actually work and some could be used. Many things may change.
```
talk function word for while if else break continue
return local const true false try catch finally throw class member
init new print
```
#### Reserved object
Some of these, such as Array and Map, indicate object data types and are used as arguments in InstanceOf, such as InstanceOf(Array) to determine if an object is a linear array.

* Shiori: Reference value can be checked with Shiori.Reference[ ], etc.
* Array: Linear array. The type produced by a linear array initializer expression such as [1,2,3,4].
* Map: Associative array. The type generated by an associative array initializer expression such as {key: "value"}
* ClassData: Internal types indicating metadata such as Array and Map
* Delegate: Delegate. Type generated by a function initialization expression such as function(){}
* Error: Error object. Currently for internal use.
* Time: Date and time utilities.
* Save: Saved data object.
* OverloadedFunctionList: Function set. Type generated by a function declaration such as function Name(){}
* InstancedOverloadFunctionList: For internal use.
* TalkTimer: Randomtalk and petting timer.
* Random: Random utilities.
* Saori: SAORI loader.
* SaoriModule: SAORI module.
* TalkBuilder, TalkBuilderSettings: talk block settings.
* Debug: Debug-related functions

## Strings available for symbols

* One-byte alphanumeric characters (but cannot start with a number)
* _ @
* Other multi-byte characters such as Japanese

Most ASCII symbols other than _ and  @ are explicitly disallowed.

## Operation as SHIORI

### How to receive SHIORI Events

When a SHIORI Event occurs, a talk or function with the same name that exists as a global variable is called with no arguments. If the called function returns a string, it is used as the result. If it returns a function, it is called with no arguments and the result is used. If it returns anything else, it is converted to a string and the result is used. Finally, if the string is empty, 204 No Content is returned to the baseware. If the string contains content, 200 OK is returned to the baseware.

However, events containing a period . will be called with the period converted to an at symbol @. This is because Aosora uses periods as operators, so they cannot be used in function names, etc. @ can be used in names instead.

Example: OnUpdate.OnDownloadBegin -> OnUpdate@OnDownloadBegin
```
// This is called
function OnUpdate@OnDownloadBegin {
    return "\0talk";
}
```

### Startup process

Aosora first loads ghost.asproj to list script files and collect configuration information.  
Next, if debug.asproj is available, it is regarded as a continuation of ghost.asproj and loaded in the same way.

If the script loads without error, the OnAosoraDefaultSaveData event is fired internally. At this time the default save data can be written to Save.Data.

Next, the saved data is read from savedata.asv and overwrites Save.Data.  
The OnAosoraLoad event is fired internally after loading saved data. It is recommended that the initial configuration of Aosora be done at this time.

If an error occurs during loading, no save data is loaded, etc. The error will be reported to the baseware and an error message will be displayed by the ghost.

### Project file settings
The following items can be set in ghost.asproj and debug.asproj.  
* Lines with commas are applied as settings if any of the following settings apply.  
* Otherwise, it is interpreted as a file name and read.
* Line comments can be made with `//`. (Block comments with `/* */` are not supported.)

The debug.asproj file is intended to be used only during development, with debug settings written into it, and then excluded during distribution so that debugging functions can be enabled only during development.

#### limit_script_steps,[number]
The amount of internal processing of a script that can be handled in a single event. If an infinite loop occurs in a script, the ghost will stop. If the processing volume exceeds a certain amount, it will be considered an infinite loop and the execution will be forcibly interrupted, to avoid SSP stopping.
The default value is large enough (1,000,000), but it can be changed if you have a specific need for it.  
Specifying 0 allows it to be unlimited, but it is not recommended.

#### debug,[number]
Debug mode. Settings named Debug.* will not function unless this is enabled.  
0 is disabled, 1 is enabled. Disabled by default.

#### debug.logfile.enable,[number]
If it is enabled and in debug mode, it creates a log file as debug.logfile.name.  
The log file can be written to with Debug.WriteLine(), etc.
0 is disabled, 1 is enabled. Enabled by default, but not functional by default because debug is disabled by default.

#### debug.logfile.name,[filename]
Generates a log file with the specified filename.

#### debug.debugger.runtime,[Relative or absolute path from asproj]
Specifies the ssp.exe to use when launching the Ghost from the vscode extension.

### Aosora as SAORI

Aosora can be loaded as SAORI.

In this case, the first argument of the request is the ID of the SHIORI Event, and subsequent arguments are passed to Aosora as SHIORI References. Note that if the first argument contains a period, it will be converted to an at symbol @ when the request is made.

The return value of the function will be the return value of the SAORI. You can also return a value by setting the value in the linear array "Shiori.SaoriValues".

#### In the case of Satori

This is the setup when aosora.dll is specified to be loaded with the name aosora in satori_conf.txt, and main.as is specified to be loaded in ghost.asproj
```dic_main.txt(Satori)
：（１）Hello, Aosora!
（aosora,AosoraTest,Satori）（Ｓ０）
 ```

```main.as(Aosora)
function AosoraTest() {
  Shiori.SaoriValues = ["Greetings!"];
  return "\s[1]Hello, {Shiori.Reference[0]}!";
}
```

#### Error handling

When the following two events are called, they are processed on the Aosora side and return error information.

* HasLoadError
  * Returns 1 if an error occurs when reading SAORI, returns 0 otherwise.
  * If there is a script parsing error or an error occurs during a startup event, it will be treated as a startup failure and normal event invocation will not be possible.

* GetLastError
  * Returns the error information that occurred during the last call, excluding GetError and HasLoadError.
  * Returns 0 if there are no errors, or the number of errors if there are errors. Usually, there is only one error, but if there is a script parse error, multiple errors are returned.
  * If GetLastError is non-zero and HasLoadError is 1, it is a read error, and if HasLoadError is 0, it is a runtime error.

#### Other

I have never used SHIORI as SAORI, so please let me know if there are any mistakes.

## VisualStudio Code Extensions
I have also released an extension for VisualStudio Code (vscode). Please check it out.    
Download "vscode-extension.vsix" from the release, click "..." at the top of the "Extensions" sidebar in vscode, and install it using "Install from VSIX".  
For now, it is not yet available on vscode's marketplace, but it may be soon.

What it can do.
* Syntax highlighting (color coding)
* Error detection in the editor
* Send talks to ghosts
* Debugging (experimental)

### About versions
As a general rule, please use the same version of the vscode extension and aosora.dll.  
The vscode extension has an equivalent aosora.dll built in, which is used for some functions. This is to match the behavior.  
As the language specifications become more stable in the future, it will be stable even if different versions are used.

### Syntax highlighting
Aosora keywords are color-coded for easy viewing. 
No special settings are required.

### Error detection in the editor
Syntax errors in aosora can be checked in vscode without starting the ghost.  
Errors are indicated with red wavy lines.

If Aosora finds an error in a file, file analysis cannot continue past that point, so only the first error per file will be displayed.  
Therefore, it is more efficient to correct errors on the spot when they appear.

Note that only syntax errors can be handled, and runtime errors are not known until execution. Just because there are no errors shown here does not mean that running the ghost will not cause errors.

### Send talks to ghosts
If a function or talk is defined at the file scope, "Send to Ghost" will be displayed.  
Click to send the talk.  

It is executed with no arguments and the result is sent to the ghost.  
The mechanism is the same as "Satorite" in Satori.


### Debugging (experimental)
You can debug aosora scripts with vscode.  
The debugging function of vscode is difficult to explain, so I will skip it here...

You can start debugging a ghost by entering the following settings in asproj and pressing F5.
Breakpoints and step execution are available.

This is a trial feature, so I am sure there will be glitches, etc. Please report them.

```
// debug.debugger.runtime,Specify the path to SSP as a relative or absolute path from asproj.
debug,1
debug.debugger.runtime,../../../../ssp.exe
```

## When an error occurs

First, if an error description appears on the ghost, try to correct it there; only one error can occur per file at a time, and analysis stops when an error occurs, so you will have to fix them one by one and check if it can be started.

Since Aosora checks all scripts that can be interpreted before starting, it is possible that an error may occur due to a talk that has not been invoked. The idea is that it is good to identify problems as much as possible in advance.

However, I haven't tested it thoroughly.

* It's correct, but gives an error
* There's an error, but it loaded anyway, and as a result something else goes wrong
* The error is incorrect
* A different error from the one that is expected appears

I think these things will happen. In that case, please contact me. In many ways, it's poorly constructed...

## If SSP crashes

If SSP crashes, it is safe to assume that the cause is on the Aosora side. Even if there is a problem in the script, I intend to avoid crashes, so please think of it as something I want to prevent from the Aosora side.

## Strange behavior, difficult to use

If you notice something unusual, such as a strange notation or something wrong with the specifications even though you are writing normal ghost dialogue, please let me know.

Also, as you know, the SHIORI is still in development, so there are many areas that I am not able to support properly. Please contact me if you have any problems.

