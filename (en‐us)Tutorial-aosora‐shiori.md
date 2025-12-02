_This file has been translated from Japanese. There may be inaccuracies or outdated information. Please cross reference with the [original file](蒼空ゴースト開発入門) if something seems strange, and submit an issue or correction if needed._

_Translation notes:_

_- The term "talk" is often used in Japanese ghosts for what the English-speaking community would call a "dialogue", and is treated as a noun. Because "talk" is baked into the notation of Aosora, it will be used in the Japanese way on this page to avoid confusion. Please consider "a talk" to be a dialogue or script that would be displayed in the ghost's balloon._

_- "蒼空" is translated as "Aosora" or "aosora-shiori", but if you translate it semantically from Japanese, it may be translated as "blue sky" or "Aozora". Please be aware of this if you are using machine translation to view Japanese documents._

----

Corresponding version: v0.4.0

This is an introductory article for beginners, explaining the new SHIORI "Aosora" (蒼空, aosora-shiori) for ghosts while showing how to use it.

If you are using Aosora for the first time, please take a look at this page. If you want to know more about Aosora's specifications and details of its functions, please also see the "[[reference document|00_Aosora_reference_document]]".

Aosora is a new SHIORI that has not been in development for very long, and changes may be made to it in the future that will cause incompatibilities. Please be aware of this in advance.

## 1. Up to OnBoot

Assuming that there is a shell, we will start with nothing in ghost/master.

### Initial setup based on the demo ghost

Aosora is distributed through github. Currently, it is distributed by including it in the demo ghost, so you can install and run the demo ghost, or extract the files necessary to create a ghost. (The shell is a freeshell, so its license is different.)

First, get the demo ghost's demo.nar from here, install it in SSP or extract it with your preferred tool, and import the necessary files listed below into your ghost/master.

[https://github.com/kanadelab/aosora-shiori/releases/latest](https://github.com/kanadelab/aosora-shiori/releases/latest)

* descript.txt
  * Ghost configuration file
  * All you actually need from it is the line "shiori,aosora.dll", so you can create it yourself
* aosora.dll
  * Aosora's main program (In the case of Satori, satori.dll)

### Add ghost.asproj

Next, add a text file with the following contents to ghost/master, with the file name ghost.asproj. ghost.asproj is a configuration file that is automatically loaded when Aosora starts up, and must be present.
```ghost.asproj
main.as
```

In ghost.asproj, write the name of the files to be loaded, one per line. Here I wrote main.as, so ghost/master/main.as will be loaded. You can use any file extension you like, but I recommend .as for Aosora files in consideration of tool integration.

### Add main.as

Add main.as, which is set to be loaded by ghost.asproj, to ghost/master. main.as is a text file too, and is where you write Aosora code.

Let's have OnBoot output the general operation test "hello, world!" so that you can see how Aosora works. I'll explain in detail later, but for now, try writing it like this. Use half-width spaces or tabs to indent the second line. The \s[0] tag can be changed to suit the shell you're using.

```main.as
talk OnBoot {
  \s[0]hello, world!
}
```

### Start the ghost

At this point, ghost/master should contain these four files. Let's check if the ghost can be started.

* descript.txt
* aosora.dll
* ghost.asproj
* main.as

Did it start? If there is a problem with the file, an error will be displayed in the ghost's balloon. There may be issues such as ghost.asproj not existing, or an error in the main.as file, so if an error occurs, please review the steps.

## 2. Try writing dialogues for other events

Now that it's up and running, I'll explain a few samples.

```main.as
talk OnBoot {
  \s[0]hello, world!
}
```

The word "talk" at the start is the first thing you write when creating a "talk block" for dialogue content.

Next, write the talk name "OnBoot". You can give it any name you like, but when a SHIORI Event occurs, ones with matching names will be called.

Then write curly braces {} and write the dialogue content inside them. You can write across multiple lines in the curly brackets, and in that case, \n tags will be inserted and the line breaks will be reflected in the balloon as well. Also, half-width spaces and tabs at the beginning of each line are ignored, so they don't have to be included.

### Adding other events

Let's write a response for OnMouseDoubleClick (occurs when double clicking). Add the following code after OnBoot in main.as and try reloading the ghost.

```main.as
talk OnMouseDoubleClick {
  \s[0]You poked me.
  Don't poke me.
}
```

This talk should now occur when the ghost is double clicked. Do you understand how to make it respond to SHIORI Events?

Now that we are writing responses to events, you may want to use double-byte characters depending on the language you are writing in. If you get garbled characters or an error, the character encoding may be wrong. Aosora uses "UTF-8", so please check if the character encoding of your text file is correct.

## 3. Information acquisition and talk branching

With OnMouseDoubleClick, we were able to add a talk upon double clicking. Now let's take it a step further and add a branch for the collision ID.

## Embedding

First, let's look at how to determine if something has been poked. To get the reference value of a SHIORI Event, use the data in "Shiori.Reference". Let's take a look at an example.

```main.as
talk OnMouseDoubleClick {
  \s[0]{Shiori.Reference[4]}You poked me.
  Don't poke me.
}
```

{Shiori.Reference[4]} is now visible. Let's take a look at each one. First, the area enclosed by { } in the text indicates the "embedding" of content. This process embeds the result of the calculation of the "expression" in curly braces, and allows you to write simple processing.

For example, {1+3} would embed the result of calculating the expression: 4. {Shiori.Reference[4]} is embedded in the same way. Shiori.Reference is a special Aosora variable that stores the SHIORI Event Reference information, and [4] retrieves Reference4. Only half-width numbers can be used for numerical specification.

Note that if you don't write the { }, you will get the literal text Shiori.Reference[4] in the dialogue. The contents of { } are treated as expressions, and everything else is treated as simple characters.

### Jump

Now you can access the References of SHIORI Events with Shiori.Reference. Next, let's branch for each collision. Branching is done by "jumping", one of the functions of a talk block. Take a look at the following code.

```main.as
talk OnMouseDoubleClick {
  >PokeOnChest:Shiori.Reference[4] == "bust"
  >PokeOtherwise
}
 
talk PokeOnChest {
  \s[0]Don't poke me.
}
 
talk PokeOtherwise {
  \s[0]Well, that's fine.
}
```

Some Satori users may sense a familiar atmosphere. I have drawn inspiration greatly from the functionality of Satori.

Earlier I said "The contents of { } are treated as expressions, and everything else is treated as simple characters", but this is not completely true. In Aosora, there are some "beginning-of-line instructions" in talk blocks that cause the line to be treated specially depending on what is written at the beginning. One of these is this "jump".

```main.as
>PokeOnChest:Shiori.Reference[4] == "bust"
```

A jump can be written by starting the line with >. (As with the others, indentation with half-width spaces and tabs is ignored.) The notation is ">(jump destination):(condition expression)". If you want to jump without a condition, do not write a colon or condition.

In this case, the condition expression is == to check for equality, so it checks whether Reference4 is "bust". Note that if a string is used in an expression, it must be enclosed in double quotation marks. If you write just bust without double quotation marks, it means to compare "the contents of something named bust". 

The following symbols can also be used in condition expressions. In the world of programming, these are called relational operators. Size comparisons can only be made with numerical values.

* ==
  * Equal
* !=
  * Not equal
* \>
  * Left side is greater than right side
* \<
  * Right side is greater than left side
* \>=
  * Left side is greater than or equal to the right side
* \<=
  * Right side is greater than or equal to the left side

This explanation has gotten a bit long, but let's take another look at the code.

```main.as
talk OnMouseDoubleClick {
  >PokeOnChest:Shiori.Reference[4] == "bust"
  >PokeOtherwise
}
 
talk PokeOnChest {
  \s[0]Don't poke me.
}
 
talk PokeOtherwise {
  \s[0]Well, that's fine.
}
```

When OnMouseDoubleClick occurs, if Shiori.Reference[4] is "bust", it will jump to "PokeOnChest". Otherwise, it will jump to "PokeOtherwise". If you actually try it, you will see that it does. (The ID of the collision may need to be changed depending on the shell.)

_Translation note: This style of processing is based on Satori, and is commonly used in japanese ghosts._

If the condition is met but the jump destination does not exist, it will proceed to the next line without jumping.

### Characters that can be used for symbol names

At this point, some people may be tempted to create a talk named "0PokeOnChest" with a number indicating the scope at the beginning. However, please note that this is not possible in Aosora.

In Aosora, the term "symbol name" refers to names in general, such as talk names. The characters that can be used in symbol names are as follows.

* a-z
* A-Z
* @ _
* 0-9
  * These are not allowed to be the first character
* Full-width characters (Japanese, etc.)

In addition to this, you cannot use names that are the same as words that have been assigned meanings by the system, such as "talk" or "Shiori".

This is a little off-topic, but you cannot create a talk with a name that matches the SHIORI Event "OnUpdate.OnDownloadBegin" because names cannot contain ".". Instead, Aosora knows that this name cannot be used, so it will automatically replace "." in event names with "@" before calling them. In other words, if you want to make it respond to "OnUpdate.OnDownloadBegin", you can create a talk with the name "OnUpdate@OnDownloadBegin".

## 4. Random dialogue

Let's try writing some random dialogue. I'll explain how to generate it later, but you should be able to write it with just the explanations so far.

```main.as
talk RandomTalk {
  \s[0]How are you?
}
```

### Second and subsequent dialogues

Now, you may be wondering how to write a second one. In Aosora, if you write the same name multiple times, there is a function that randomly selects one of them. (Again, this is the same as Satori.)

```main.as
talk RandomTalk {
  \s[0]How are you?
}
 
talk RandomTalk {
  \s[0]Is dinner ready yet?
}
```

### How to generate random dialogue

This section describes how to generate random dialogues.

Basically, Aosora aims to eliminate the "meddlesome" aspects of Satori and have ghost developers set up various parts, while still providing a high degree of freedom. However, it is troublesome to count the number of OnSecondChange events yourself for random dialogue, so instead a random dialogue invocation function called TalkTimer is used.

Add this code to main.as and then reload the ghost. You may not be familiar with these statements, but this should make the ghost talk randomly every 60 seconds.

```main.as
function OnAosoraLoad {
  TalkTimer.RandomTalk = RandomTalk;
  TalkTimer.RandomTalkIntervalSeconds = 60;
}
```

## 5. Function blocks

Anything beginning with "function" is a "function block". It's the same as a talk block in that it has a name and has contents enclosed in { }, but the contents are very different. In a function block, you can write a "process" or programs instead of dialogue.

To explain, let's add this code to main.as and run it.

```main.as
function OnMouseDoubleClick {
  local hour_plus_10 = Time.GetNowHour() + 10;
  return "\0\s[0]Ten hours from now, it will be {hour_plus_10} o'clock.";
}
```

"function" and "talk" have a number of things in common, including the way they are written. Another similarity is that when there is more than one with the same name, they have the same behavior of being chosen from randomly. When you double-click, there is a 1/2 chance that the "Ten hours from now..." dialogue will be spoken, and the other half of the time it will be the poke response talk you created earlier. (There is duplicate avoidance, so it should not be repeated excessively.)

Functions are made up of statements and expressions. Except for a few cases, you must always put a semicolon (;) at the end of an expression. Otherwise, Aosora will not be able to determine where the sequence of operations begins and ends, and an error will occur.

### local statement

The "local" statement is used to create a local variable. A local variable is a variable that is calid only within that block. For example, even if you write "local a = 10;" in two functions, OnBoot and OnMouseDoubleClick, they will be treated as different variables. Also, since a different variable is created each time it is called, the first OnMouseDoubleClick will not interfere with the local variable of the second OnMouseDoubleClick.

If you do not create it as a local variable, it will be treated as a global variable and will be available throughout the entire system.

The syntax is `local variablename = expression;`. If you omit "= expression" you can create a state where a variable is created with no contents, but it is safer to enter some initial value until you get used to it.

```main.as
local hour_plus_10 = Time.GetNowHour() + 10;
```

In this code, a local variable named hour_plus_10 is created to store the result of the expression Time.GetNowHour() + 10.

The () in Time.GetNowHour() indicates a function call. The function Time.GetNowHour is called and 10 is added to it. This function is provided by Aosora to obtain the current time.

### return statement

The "return" statement is a statement that ends the function, with the expression written after it as the "return value of the function". If there is nothing to return, you can just write "return;". 

```main.as
function TestFunc {
  return 20;
}
```

This will return the number 20. You may think that this is not an expression, but even a single value can be considered an expression.

The following two lines will only produce the same result if the current time is 8 p.m. (20:00).

```main.as
local hour_plus_10_a = Time.GetNowHour() + 10;
local hour_plus_10_b = TestFunc() + 10;
```

Let's look at the first return statement again. The content of the expression is a single string and no calculation is performed, but it is recognized as an expression. As with talk blocks, you can embed { } in the string, so you can see that the local variable hour_plus_10 created in the line above is embedded.

```main.as
return "\0\s[0]Ten hours from now, it will be {hour_plus_10} o'clock.";
```

Finally, when a function is called as a SHIORI Event, the return value of the function is returned to the baseware as-is, so you can make the ghost speak by combining it with SakuraScript at the beginning. On the other hand, in talk blocks the tag \0 is automatically added.

### OnAosoraLoad event and TalkTimer

Let's look again at the implementation of OnAosoraLoad from the previous chapter. Because it is a function block, we can see that it consists of expressions. "=" indicates an assignment expression that sets a value in a variable, and here they are each set in TalkTimer.

```main.as
function OnAosoraLoad {
  TalkTimer.RandomTalk = RandomTalk;
  TalkTimer.RandomTalkIntervalSeconds = 60;
}
```

"TalkTimer.RandomTalk = RandomTalk;" sets the "RandomTalk" we created earlier, and TalkTimer.RandomTalkIntervalSeconds" is set to 60. These are used to specify the function or talk to be executed as random dialogue, and the number of seconds between random dialogues.

The OnAosoraLoad event is not a SHIORI Event, but it is called internally when Aosora finishes loading the files registered in ghost.asproj, so it is perfect for setting up the ghost's initial settings.

Dialogue cannot be spoke from the OnAosoraLoad event, and there is no point in returning a return value, so no return statement was written.

### What you can do with function blocks

You can't do much with just the local and return statements, but function blocks also have "while" and "for" statements for "loop processing" that can't be expressed in talk blocks. They are also suitable for writing a variety of processes because they don't necessarily need to return content. Some of these functions will be introduced in "7. Advanced topics".

## 6. Summary

At this point, we should have been able to create a ghost that works at a minimum level. I hope it started up properly.

To make it a proper ghost, we need to use a few more functions, but what we have learned so far has laid the groundwork for starting to work on them.

What we tried this time:

* Place aosora.dll and set it to load in descript.txt
* List the files to load in ghost.asproj
* Write talk blocks with "talk"
  * Embed expressions with { }, jump with >
  * Expressions, relational operators
* Write function blocks with "function"
  * local statements
  * return statements
  * Function calls
* talks and functions with the same name are selected at random
* Aosora features
  * Shiori
  * TalkTimer
  * OnAosoraLoad

From here on, you can try combining the elements we have learned so far to write dialogues, etc., or read on to the "Advanced topics" section.

If you want to know more features, please see the [[reference document|00_Aosora_reference_document]] which summarizes the details of each function.

## 7. Advanced topics

From here on, we'll take a look at some advanced topics. Building on the basics of Aosora, we'll introduce some features that will help you create ghosts and understand the contents of the demo ghost.

### Adding a second or third person

So far, the samples have mainly dealt with solo ghosts. What should you do if you want the second or subsequent character to speak?

In Aosora, there is a "speaker designation" beginning-of-line instruction in talk blocks that is used to switch scopes.

```main.as
talk RandomTalk {
  0: \s[0]Good morning!
  1: \s[10]Good morning.
}
```

If you start a line with a "number + colon", the scope is switched to that number before the dialogue is read out. You can also use this notation to switch to a third character (\p[2]) and onwards.

If you only want a ghost of two characters, you can write just a colon at the beginning of the line without specifying a number for convenience. The scope will alternate between \0 and \1.

```main.as
talk RandomTalk {
  : \s[0]Good morning!
  : \s[10]Good morning.
}
```

The difference between this and Satori, which uses a similar notation, is that "\0 speaks first whether you add a colon or not". This is because you can write it with or without a colon, so you don't have to be concerned about the scope when creating a solo ghost. If you want \1 to speak first, use the "1:" beginning-of-line instruction.

When you switch scopes using a beginning-of-line instruction, a line break is automatically inserted when the scope switches. When switching scopes with SakuraScript, a line break will not be automatically added to the scope switch.

### Linear array

Aosora has two types of data consolidation mechanisms: linear arrays and associative arrays. Let's start with linear arrays.

```main.as
function OnMouseDoubleClick {
  local items = ["udon", "soba", "somen"];
  return "\0\s[0]I'll have {items[0]} for lunch today.";
}
```

A linear array is multiple data items arranged in order. To create one, enter multiple pieces of data between [ ], separated by commas. Writing just [ ] will create an empty array.

To use the contents of a linear array, place [ ] to the right of the variable containing the linear array and write a number inside. The numbers in this case are 0, 1, and 2, starting with 0. In fact, we already used linear arrays in the introductory section. Recall "Shiori.Reference[4]" when we created a quick reaction.

### Associative array

Unlike linear arrays which assign numbers to their contents, associative arrays assign strings to their contents.

```main.as
function OnMouseDoubleClick {
  local items = {
    StapleFood: "french bread",
    MainDish: "bacon and eggs"
  };
  return "\0\s[0]For breakfast, I have {items.StapleFood} and {items.MainDish}";
}
```

Associative arrays are written as a comma-separated set of names and contents between { } in the form "name: content", with the name and content separated by a colon. When using the content, it is written as "variablename.name" with a period between them. The name in an associative array is technically called a "key", and this key will always be a string. Since it is known from the beginning that it will be a string, double quotation marks are not used when creating it with { } or when using the content after a period.

You can also use [ ] to access the contents like an array. When using [ ], the content of [ ] is an expression, so if a string is used it must be enclosed in double quotation marks. You can also use "variables containing strings" and "function calls that return strings" as long as it is an expression. While the period-delimited type uses only names and requires only double quotation marks, this type can do more complicated things.

```main.as
function OnMouseDoubleClick {
  local items = {
    StapleFood: "french bread",
    MainDish: "bacon and eggs"
  };
  local key = "StapleFood";
return "\0\s[0] For breakfast, I have {items[key]} and {items["MainDish"]}.";
}
```

Note that the contents of the associative array are separated by commas at the end of each statement, followed by a newline. This is also valid as a description. When separating characters within an expression or statement, you can use spaces, tabs, and newlines. This is optional, it is not necessary to use newlines.

One thing to note is that Time.GetNowHour() is similarly separated by periods, so you might think that Time is an associative array, but it is not. It is a special form of data in Aosora, and unlike associative arrays you cannot freely write to it with something like "Time.Test = 0;". Whether you can write to it nor not depends on the item.

### Embedded function blocks

In a function block, you can create a variety of variables with local statements, and so on. You can actually do the same thing in a talk block as well. Within a talk block, there is a notation that says "treat from this symbol to that symbol as the contents of a function block."

```main.as
talk OnMouseDoubleClick {
  %{
    local staple = "bread";
    local side_dish = "soup";
  }
  \0\s[0]Is the {staple} prepared? \w9 What about the {side_dish}?
}
```

The area enclosed in %{ } (with no spaces between the % and { characters) is the area within the talk block where you "embed a function block". You can use the same notation that you use with function blocks. Variables are created by embedding function blocks, and then can be embedded in the dialogue.

When embedding a function block, you do not use a return statement, since it is only intermediate processing. Also, no strings are embedded. It is simply used to insert processing into a talk.

### Save data

Save data is essential for remembering the name of the user. In Aosora, you can save data by writing it to a dedicated associative array (Save.Data).

```main.as
function OnAosoraDefaultSaveData {
  Save.Data.UserName = "User";
}
 
talk OnMouseDoubleClick {
  Hello! \w9{Save.Data.UserName}!
}
```

OnAosoraDefaultSaveData is an internal Aosora event, just like OnAosoraLoad. It is called after all files have been read, before OnAosoraLoad. After this, the save data is read, and duplicate keys in the associative array are overwritten before calling OnAosoraLoad. This makes it the ideal event for setting initial save data.

The save data itself will be created in the same folder as aosora.dll, with the name savedata.asv. To prevent ghost save data from being overwritten by network updates, etc., make sure to exclude it from nar files and network updates using developer_options.txt, etc.

### if, while - Function block branching and looping

So far we have only seen one way to branch using the ">" in talk blocks, but you can also branch in function blocks. In addition, function blocks can also have loops.

Let's look at branching first.

```main.as
function OnMouseDoubleClick {
  local hit = Shiori.Reference[4];
  if(hit == "bust"){
    local hour = Time.GetNowHour();
    return "\0\s[0]Don't poke my chest. \w9It's already {hour}. \w9Go home.";
  }
  else if(hit == "head"){
   return "\0\s[0]Don't poke my head either.";
  }
  else {
    return "\0\s[0]I guess that can't be helped.";
  }
}
```

* Write "if( condition expression ) { process if the condition is met }"
* If you write "else if ( condition expression ) { process if the condition is met }" after the } of the if, the condition expression will be checked if the previous if statement was not met, and if this statement is met it will be executed.
  * You don't need to write an "else if" if you don't need it
  * You can also write an else if after the closing brace at the end of another else if
* If you write "else { process if no other condition was met }", it will execute if neither the "if" statement nor the "else if" statement were executed
  * You don't have to write an "else" if you don't need it. Also, you can't write multiple of them together

Unlike jumps, if statements allow you to do whatever you want inside { }, so there is a lot of freedom. For example, you can create local variables, and then use them inside of if statements.

Do not use semicolons after the { } of a processing block, such as an if statement. (It's easy to mistake { } for an associative array, which is an expression and requires a semicolon at the end.)

Also, if you create a local variable using "local" inside a processing block, you cannot take it outside the processing block. If you want to use a local variable even after the if statement has finished processing, create the local variable outside the if statement and then write the contents in the if processing block.

Next is the while statement. This is very similar to the if statement, but it is used for loop processing.

```main.as
function OnMouseDoubleClick {
  local result = "";
  local words = ["a", "p", "p", "l", "e"];
  local n = 0;
  while(n < words.length){
    result = result + words[n];
    n = n + 1;
  }
  return "\0\s[0]" + result;
}
```

The while statement is similar to an if statement, in that it first checks the condition expression. If the condition is met, the process inside the { } is executed and the condition expression is checked again. This process is repeated until the condition is no longer met.

In this process, n is incremented by 1. "length" with a linear array is a special read-only variable that obtains the number of elements in the linear array. This is used to execute the process as many times as possible while n is less than the size of the linear array, and a single string is constructed from the contents of the linear array.

One important thing to note is that you must make sure that the condition expression is not met indefinitely. For example, what about a loop like this?

```main.as
function OnMouseDoubleClick {
  local a = 1;
  while(a != 0){
    a = 1;
  }
}
```

The condition expression would no longer be met when a is 0, and it would then break out of the loop. But no matter how many times it loops, a never becomes 0, so it loops forever and the ghost gets stuck. Aosora has a safety mechanism that aborts the process if it determines that it is an infinite loop due to a huge amount of processing being executed in a single event. Because of this it is difficult to cause SSP to be forced to terminate, but care should be taken to avoid this kind of processing.

There is another loop mechanism, the "for" loop, but I will skip it here and leave the explanation to the [[reference document|00_Aosora_reference_document]].

### Function arguments

Let's take a closer look at what functions can do. First, you can add "arguments" to functions.

```main.as
function TestFunc(a, b) {
  return a + b;
}
 
talk OnMouseDoubleClick() {
  \0\s[0]One year from now it will be {TestFunc(Time.GetYear(), 1)}.
}
```

You can write an argument list after a function name and a caller name, respectively. The passed arguments will be treated as local variables within the function, so in this code the two received arguments are added together and returned.

Similarly, you can also add an argument list to a talk. If there are no arguments, you can add () after the function name to indicate an empty argument list, or you can omit the argument list altogether.

The caller must add () to indicate that it is a function call. Without the (), it will be treated as the function itself in the expression without being called. As a technique, it can be used to store a function in a variable.

Arguments can also be used in jump notation.

```main.as
talk OnMouseDoubleClick {
  >PokeReaction(Shiori.Reference[4])
}
```

### Automatic function calling

When calling a function, you need to add (), but there are some features that "call the function for you". A common example is embedding. When the function is passed to embedding, it embeds the result of the call without arguments. Because of this, you can use functions to create abbreviations and simplify calls, for example when storing the user's name in the save data.

```main.as
function username {
  return Save.Data.UserName;
}
 
talk OnMouseDoubleClick {
  \0\s[0]Don't poke me, {username}.
}
```

### Comments

Aosora has two comment notations. Both can only be used in function blocks. They cannot be used in talk blocks at this time.

* /* The space between these symbols is a comment */
* // This comment continues to the end of the line

```main.as
/* The outermost part of the file belongs to a function block, so you can write comments here */
 
//Reaction to being poked
talk OnMouseDoubleClick {
  %{
    //You can write comments in talk blocks by embedding a function block
  }
  : Meow.
}
 
//Startup
function OnBoot {
  //You can write comments in function blocks
  return "\0\s[0]Good morning.";
}
```

### Petting reaction

Petting reactions are the result of an accumulation of OnMouseMove events, so it cannot be implemented as a SHIORI Event by itself. Therefore, TalkTimer is used in the same way as for random dialogue.

```main.as
function OnAosoraLoad {
  //Petting response settings
  TalkTimer.NadenadeTalk = PettingReaction;
}

talk PettingReaction {
  \0\s[0]{Shiori.Reference[4]} was petted.
}
```

### Calling a function of a concatenated string

You might want to combine Shiori.Reference[4] and "Poke" to call a talk named "headPoke". However, while "Shiori.Reference[4] + "Poke"" will give you the string "headPoke", you would actually want a function with that name.

So, we use the Aosora function Reflection.Get(). This can be used to get the value of a variable that corresponds to a string with that name.

```main.as
function OnMouseDoubleClick {
  local talk_name = Shiori.Reference[4] + "Poke";
  local t = Reflection.Get(talk_name);
  if(t != null){
    return t();
  }
}
```

The desired name is created by adding the name of the collision and the string "Poke" to talk_name. Then, Reflection.Get(talk_name) is used to retrieve the talk that matches that name.

If there is no corresponding talk, a special value "null" is returned, indicating "there is nothing". Since this is not a function, it cannot be called and an error will occur, so an if statement is used to check that this is not the case before calling it.

You may be wondering, isn't it a talk being called and not a function? That is correct. Talks can also be called like functions. When a talk is called as a function, the result is returned as the "SakuraScript to be played". By using this as the return value of the function, you get the same result as if you had called the function directly. Of course, it can also be called with arguments, and the arguments can be received on the talk side.

### VisualStudio Code extension

You can download vscode-extension.vsix from the same page where you downloaded the nar. This is an extension for VisualStudio Code. By installing it in VSCode, it will help you edit .as files by adding syntax highlighting.

## 8. Conclusion

This concludes the introductory guide to ghost development using Aosora. More detailed information beyond the "Advanced topics" can be found in the [[reference document|00_Aosora_reference_document]], so please take a look at that sometime.