This is an introductory article that explains the new SHIORI "Aosora (aosora-shiori)" for Ukagaka Ghost, while actually using it.

_Translation note: "蒼空" is translated as "Aosora" or "aosora-shiori", but if you translate it semantically from Japanese, it may be translated as "blue sky" or "Aozora". Please be aware of this if you are using machine translation to view Japanese documents._

Recommended for those who are using Aosora for the first time. If you want to know the specifications and detailed functions of Aosora, please also see the "aosora-shiori Ghost Development Guide".

Aosora is a SHIORI that has not been in development for very long, and changes that will cause incompatibilities may be made in the future. Please be aware of this in advance.

## 1. Up to OnBoot

Assuming that there is a shell, we will start from a state where there is nothing in ghost/master.

### Initial settings with reference to demo ghost

Aosora is distributed on github. Currently it is distributed as part of demo ghost, so install demo ghost and run it, or extract the files necessary to create a ghost. (The shell is a free shell, so the license are different.)

First, get demo.nar from here, install it on your SSP or extract it with your favorite tool, and import the necessary files listed below into your ghost/master.

[https://github.com/kanadelab/aosora-shiori/releases/latest](https://github.com/kanadelab/aosora-shiori/releases/latest)

* descript.txt
  * Ghost configuration file
  * All you need is the shiori and aosora.dll lines, so you can prepare them yourself
* aosora.dll
  * Aosora's main program (in the case of Satori, it's satori.dll)

### Add ghost.asproj

Next, add the text file below to ghost/master with the file name ghost.asproj. ghost.asproj is a configuration file that is automatically loaded when Aosora starts, so be sure to prepare it.
```ghost.asproj
main.as
```

In ghost.asproj, write the name of the file to be loaded, one per line. Here, I wrote main.as, so ghost/master/main.as will be loaded. Any extension is fine, but we recommend using .as for Aosora files considering tool integration.

### Add main.as

Add main.as to ghost/master, which is set to be loaded by ghost.asproj. main.as is also a text file, and is where you write Aosora's code.

Here, let's have OnBoot speak the general operation test "hello, world!" so that you can see how Aosora works. We'll explain in detail later, so for now, try writing it like this. Use half-width spaces or tabs to indent the second line. Use the \s[0] tag according to the shell you're using.

```main.as
talk OnBoot {
  \s[0]hello, world!
}
```

### Start Ghost

By this point, ghost/master should contain these four files. Let's check if Ghost can be started.

* descript.txt
* aosora.dll
* ghost.asproj
* main.as

Did it start? If there is a problem with the file, an error will be written on the ghost balloon. There may be a missing ghost.asproj or an error in the main.as file, so if an error occurs, please review the steps.

## 2. Try writing talks for other events

Now that it's up and running, I'll explain a few samples.

```main.as
talk OnBoot {
\s[0]hello, world!
}
```

The first talk is the first thing you write when writing what you want to say, called a "talk block."

Next, write the talk name OnBoot. You can give it any name, but when a SHIORI Event occurs, the one with the matching name will be called.

Then write curly brackets { } and write the content of the talk inside them. If you write it within the curly brackets, you can write it over multiple lines. In that case, \n tags will be embedded according to the line breaks and the balloon will also break the line. Also, half-width spaces and tabs up to the beginning of each line will be ignored, so you don't have to include them.

### Adding other events

Let's write a new OnMouseDoubleClick. Add the following code after OnBoot in main.as and try reloading the ghost.

```main.as
talk OnMouseDoubleClick {
  \s[0]You pecked me.
  Don't poke me.
}
```

Now, when you double-click the ghost, this conversation should occur. Do you understand how to make it react to the SHIORI Event?

## 3. Information Acquisition and Talk Branching

We were able to add talk when double-clicking with OnMouseDoubleClick. Now let's take it a step further and add a branch for surface collision id.

### Embedding

First, let's look at how to determine if something has been poked. To get the Reference value of a SHIORI Event, use the information "Shiori.Reference". Let's take a look at an example.

```main.as
talk OnMouseDoubleClick {
  \s[0]You pecked me.
  Don't poke me.
}
```

{Shiori.Reference[4]} has appeared. Let's take a look at each one. First, the range enclosed in { } in the text indicates the "embedding" of content. Embedding embeds the result of the calculation of the "expression" in parentheses, and allows you to write simple processing.

For example, if you enter {1+3}, the result of the calculation of the expression, 4, will be embedded. Here, Shiori.Reference[4] is embedded in the same way. And Shiori.Reference is a special variable of Aosora that stores the Reference information of the SHIORI Event, and [4] acquires Reference4. Only half-width numbers can be used for numerical specification.

By the way, if you don't write { }, it will appear in the talk as Shiori.Reference[4]. The contents of { } are treated as expressions, and everything else is treated as simple characters.

### Jump

Now you can access the Reference of the SHIORI Event with Shiori.Reference. Next, let's branch for each judgment. Branching is done by "jump", one of the functions of the talk block. Take a look at the following code.

```main.as
talk OnMouseDoubleClick {
  >PokeOnChest :Shiori.Reference[4] == "bust"
  >PokeOtherwise 
}

talk PokeOnChest {
  \s[0]Don't poke.
}

talk PokeOtherwise {
  \s[0]Well, that's fine.
}
```

この表記は satori に基づいています。

先ほど「{ } で囲まれていなければ文字列」と書きましたが、これでは完全ではありません。青空には「行頭指示」というものがあり、トークブロックの行頭に何を書いたかによって、その行が特別扱いされることがあります。その 1 つがこの「ジャンプ」です。

```main.as
>PokeOnChest :Shiori.Reference[4] == "bust"
```

A jump can be written by starting the line with >. (As with the others, half-width spaces and indentations with tabs are ignored.) The notation is "> (jump destination): (condition expression)". If you want to jump without a condition, do not write the colon and condition.

In this case, the condition expression can be used to check for equality with ==, so it checks whether Reference4 is bust. By the way, when indicating a string in an expression, it is necessary to enclose it in double quotation marks. If you write just bust without double quotation marks, it means to compare with "the contents of something named bust".

The following symbols can also be used in condition expressions. In the world of programming, these are called relational operators. Only numerical values ​​can be compared for size.

* ==
  * Equal
* !=
  * Not equal
* \>
  * Left side is greater than right side
* \<
  * Right side is greater than left side
* \>=
  * Left side is greater than or equal to right side
* \<=
  * Right side is greater than or equal to left side

This explanation has gotten a bit long, but let's take another look at the code.

```main.as
talk OnMouseDoubleClick {
  >PokeOnChest :Shiori.Reference[4] == "bust"
  >PokeOtherwise 
}

talk PokeOnChest {
  \s[0]Don't poke.
}

talk PokeOtherwise {
  \s[0]Well, that's fine.
}
```

When OnMouseDoubleClick occurs, if Shiori.Reference[4] is "bust", it will jump to "PokeOnChest" (Translation note: This is the satori style commonly used in Japan.), otherwise it will jump to "PokeOtherwise". If you actually try it, I think that will be the case. (The ID of the judgment may need to be changed depending on the shell.)

If the condition is met but the jump destination does not exist, it will proceed to the next line without jumping.

### Characters that can be used in symbol names

At this point, some people may want to create a talk named "0PokeOnChest" with a number indicating the character scope at the beginning. However, please note that this is not possible in Aosora.

In Aosora, the term "symbol name" refers to names in general, such as chat names, and the characters that can be used in symbol names are as follows.

* a~z
* A~Z
* @ _
* 0~9
  * However, the first character cannot be.
* Full-width characters (Japanese, etc.)

Apart from this, you cannot use names that are the same as words that have been assigned meanings by the system, such as talk or Shiori.

This is a bit off topic, but you cannot create a talk with a name that matches the SHIORI Event's "OnUpdate.OnDownloadBegin", because names cannot contain ".". Instead, Aosora knows that this name cannot be used, so it will automatically replace any event with "." with "@" before calling it. In other words, if you want to make it respond to "OnUpdate.OnDownloadBegin", just create one with the name "OnUpdate@OnDownloadBegin".

## 4. Random Talk

Let's try writing some random talk. I'll explain how to generate it later, but you should be able to write it with just the explanation so far.

```main.as
talk RandomTalk {
  \s[0]How are you?
}
```

### Second and subsequent talks

Now, you may be wondering how to write the second one. In Aosora, if you write the same name, there is a function that randomly selects a name from that list, so you can just write it the same way. (Just like Satori)

```main.as
talk RandomTalk {
  \s[0]How are you?
}

talk RandomTalk  {
  \s[0]Is dinner ready yet?
}
```

### How to generate random talk

I will explain how to generate random talk.

Basically, Aosora aims to eliminate the "meddlesome" aspects of Satori and have ghost developers set up various parts, while still providing a high degree of freedom. However, it is troublesome to count the number of OnSecondChange by yourself in random talk, so we will use TalkTimer, which is a random talk invocation function.

Add this code to main.as and then reload the ghost. There will be many unfamiliar statements, but this should make the ghost talk randomly every 60 seconds.

```main.as
function OnAosoraLoad {
  TalkTimer.RandomTalk = RandomTalk;
  TalkTimer.RandomTalkIntervalSeconds = 60;
}
```

## 5. Function blocks

Anything that starts with function is a "function block." It's the same as a talk block in that it wraps the function name and the contents in { }, but the contents are very different. In a function block, you can write "processing," or programs, instead of talk.

To explain, let's add this code to main.as and run it.

```main.as
function OnMouseDoubleClick {
  local hour_plus_10 = Time.GetNowHour() + 10;
  return "\0\s[0]Ten hours from now, it's {hour_plus_10} o'clock.";
}
```

"function" and "talk" have a number of things in common, such as the way they are written. One of them is that when you give them the same name, they will be treated the same and chosen randomly. When you double-click, there is a 1/2 chance that your "10 hours from now..." will be spoken, and the other 50% chance that the touch-responsive talk you created earlier will be activated. (Since there is overlap avoidance, it should not be repeated excessively.)

Functions are made up of statements and expressions. With some exceptions, you must always put a semicolon (;) at the end of an expression. If you don't, Aosora will not be able to determine which part is a series of processes, and an error will occur.

### local statement

The local statement that starts with local is used to create a local variable. A local variable is a variable that is valid only within that block. For example, even if you write "local a = 10;" in two functions, OnBoot and OnMouseDoubleClick, they will be treated as different variables. Also, since a different variable is prepared each time it is called, the first OnMouseDoubleClick will not interfere with the local variable of the second OnMouseDoubleClick.

If you do not create a local variable, it will be treated as a global variable and will be available throughout the entire block.

The syntax is local variable name = expression;. If you omit "= expression", you can create a state where nothing is entered and only the variable is prepared, but it is safer to enter some initial value until you get used to it.

```main.as
local hour_plus_10 = Time.GetNowHour() + 10;
```

In this code, a local variable called hour_plus_10 is created and the result of the formula Time.GetNowHour() + 10 is stored in it.

The () in Time.GetNowHour() indicates a function call. The function Time.GetNowHour is called and 10 is added to it. This function is provided by Aosora to obtain the current time.

### return statement

The return statement is a statement that ends the function, with the expression written after it as the "return value of the function." If there is nothing to return, you can just write "return;."

```main.as
function TestFunc {
return 20;
}
```

This will return the number 20. You might think that this is not an expression, but even a single value can be considered an expression.

The two lines below will produce the same result only if the current time is 8 p.m.

```main.as
local hour_plus_10_a = Time.GetNowHour() + 10;
local hour_plus_10_b = TestFunc() + 10;
```

Let's look at the first return statement again. The content of the expression is a single string and is not calculated, but it is recognized as an expression. As with the talk block, you can embed { } in the string, so it seems that the local variable hour_plus_10 created in the line above is embedded.

```main.as
return "\0\s[0] 10 hours from now will be {hour_plus_10} o'clock.";
```

Finally, when a function is called as a SHIORI Event, the return value of the function is returned to the baseware as is, so you can make the ghost speak along with the Sakura script at the beginning. On the other hand, in the talk block, \0 is automatically completed.

### OnAosoraLoad event and TalkTimer

Let's look again at the implementation of OnAosoraLoad from the previous chapter. Because it is a function block, we can see that it consists of expressions. "=" indicates an assignment expression that sets a value to a variable, and each is set in TalkTimer.

```main.as
function OnAosoraLoad {
  TalkTimer.RandomTalk = RandomTalk;
  TalkTimer.RandomTalkIntervalSeconds = 60;
}
```

"TalkTimer.RandomTalk = RandomTalk;" sets the "RandomTalk" we created earlier, and "TalkTimer.RandomTalkIntervalSeconds" is set to 60. These are used to specify the function or talk to be executed as random talk, and the number of seconds between random talk occurrences.

The OnAosoraLoad event is not a SHIORI event, but it is called internally when Aosora finishes loading the files registered in ghost.asproj, so it is perfect for setting up the ghost's initial settings.

You cannot speak in the OnAosoraLoad event, and there is no point in returning a return value, so no return statement was written.

### What you can do with function blocks

You can't do much with just the local and return statements, but function blocks also have while and for statements for "loop processing" that can't be expressed with talk blocks, and they are suitable for writing a series of various processes because they don't necessarily need to return content. Some of these functions will be introduced in "7. Advanced Topics".

## 6. Summary

So far, I think we have been able to create a ghost that works at a minimum level. I hope it started up properly.

To make it a proper ghost, we need to use a few more functions, but what we have learned so far has laid the groundwork for starting to work on them.

What we tried this time:

* Place aosora.dll and set it to load in descript.txt
* List the files to load in ghost.asproj
* Write talk blocks with talk
  * Embed expressions with { }, jump with >
  * Expressions, relational operators
* Write function blocks with function
  * Local statements
  * Return statements
  * Function calls
* Talk and function randomly select items with the same name
* Aosora functions
  * Shiori
  * TalkTimer
  * OnAosoraLoad

From here on, you can try combining the elements we have learned so far to write talks, etc., or read on to the "Next advanced topic".

If you want to know more about the features, please see the "aosora-shiori Ghost Development Guide" which summarizes the details of each function.

## 7. Advanced Topics

From here on, we'll take a look at some advanced topics. Building on the basics of Aosora, we'll introduce some features that will help you create ghosts and understand the contents of demo ghosts.

### Adding a second or third person

So far, the samples have mainly dealt with solo ghosts. What should you do if you want the second or subsequent person to speak?

In Aosora, there is a "speaker specification" at the beginning of a talk block to switch scope.

```main.as
talk RandomTalk  {
 0:\s[0] Good morning!
 1:\s[10] Good morning.
}
```

If you start a line with "number + colon", the scope will switch to that number before starting to speak. You can also use this notation to switch the third person from \p[2] onwards.

If you only want a combination ghost, it is convenient to write only a colon at the beginning of the line without specifying a number, as the scope will alternate between \0 and \1.

```main.as
talk RandomTalk {
  :\s[0]Good morning!
  :\s[10]Good morning.
}
```

The difference between this and Satori, which uses a similar notation, is that "at first, \0 will speak whether you add a colon or not." This is because you can write it with or without a colon so you don't have to be concerned about scope when creating a solo ghost. If you want \1 to speak first, use the "1:" line start instruction.

When you switch scopes using a line start instruction, a line break is automatically inserted when the scope switches. When switching scopes with Sakura Script, no automatic scope switch is added.

### Linear array

Aosora has two types of data consolidation mechanisms: linear arrays and associative arrays. Let's start with linear arrays.

```main.as
function OnMouseDoubleClick {
  local items = ["Udon", "Soba", "Somen"];
  return "\0\s[0] I'll have {items[0]} for lunch today.";
}
```

A linear array is multiple data items arranged in order. To create one, enter multiple pieces of data between [ ], separated by commas. Writing just [ ] will create an empty array.

To use the contents of a linear array, place [ ] to the right of the variable containing the linear array and enclose it with a number. The numbers are 0, 1, 2, starting from 0. In fact, we already used linear arrays in the introductory course. Think back to "Shiori.Reference[4]" when we created a quick reaction.

### Associative array

Unlike linear arrays, which associate numbers with contents, associative arrays associate strings with contents.

```main.as
function OnMouseDoubleClick {
local items = {
  StapleFood: "French bread",
  MainDish: "Bacon and eggs"
};
return "\0\s[0] For breakfast, I have {items.StapleFood} and {items.MainDish}.";
}
```

Associative arrays are written with a comma-separated set of names and contents between { } in the form "name: content", with the name and content separated by a colon. When using the content, write it as "variable name.name" with a period between them. The name in an associative array is technically called a key, and this key is always a string. Since it is known from the beginning that it will be a string, double quotation marks are not used when creating it with { } or when using the content separated by a period.

You can also access the content like an array using [ ]. When using [ ], the contents of [ ] are expressions, so you need to enclose them in double quotation marks when using a string. As with associative arrays, as long as it is an expression, you can also use "variables containing strings" or "function calls that return strings". Whereas period-separated expressions only use names, so only double quotation marks are needed, this seems a bit more complicated.

```main.as
function OnMouseDoubleClick {
  local items = {
    StapleFood: "French bread",
    MainDish: "Bacon and eggs"
  };
  local key = "StapleFood";
return "\0\s[0] For breakfast, I have {items[key]} and {items["MainDish"]}.";
}
```

By the way, this time, the contents of the associative array are separated by commas and then a newline is inserted. This is also valid as a description. When separating characters within an expression or sentence, you can use spaces, tabs, and newlines. This is optional, so you don't have to use newlines.

One thing to note is that Time.GetNowHour() also separates with periods in a similar way, so you might think that Time is an associative array, but this is not the case. Unlike associative arrays, you cannot freely write to it, even if you write something like "Time.Test = 0;" with Aosora's special format data, and whether you can write to it or not depends on the item.

### Embedding a function block

In a function block, you can prepare various variables using local statements. You can actually do the same thing in a talk block. Within a talk block, there is a notation that says "treat from here to here as the contents of the function block."

```main.as
talk OnMouseDoubleClick {
%{
  local staple = "bread";
  local side_dish = "soup";
}
\0\s[0]Is the {staple} cooked? \w9 What about the {side_dish}?
}
```

The part enclosed in %{ } (with no spaces between the % and {) is the area within the talk block where you "embed a function block". You can use the same notation as with function blocks. Variables are prepared by placing function blocks, and you can actually see them placed in the talk.

When embedding a function block, you do not use a return statement, as you write intermediate processing. Also, there is no string embedded in it. It is simply a way to insert processing into a sentence.

### Save Data

Save data is essential for remembering the names of users. In Aosora, you can save data by writing it to a dedicated associative array (Save.Data).

```main.as
function OnAosoraDefaultSaveData {
Save.Data.UserName = "User";
}

talk OnMouseDoubleClick {
Hello! \w9{Save.Data.UserName}!
}
```

OnAosoraDefaultSaveData is an internal Aosora event, just like OnAosoraLoad. It is called after all files have been read, before OnAosoraLoad. After this, the save data is read, and duplicate keys in the associative array are overwritten before calling OnAosoraLoad, making it the perfect event to set the initial save data.

The save data itself is created in the same folder as aosora.dll, with the name savedata.asv. To prevent ghost save data from being overwritten by network updates, etc., make sure to exclude it from nar and network updates using developer_option.txt, etc.

### if, while - Branching and looping in function blocks

So far we have only seen one way to branch using the ">" in talk blocks, but you can also branch in function blocks. You can also loop in function blocks.

Let's look at branching first.

```main.as
function OnMouseDoubleClick {
  local hit = Shiori.Reference[4];
  if(hit == "bust"){
    local hour = Time.GetNowHour();
    return "\0\s[0]Don't poke my chest.\w9It's already {hour}.\w9Go home.";
  }
  else if(hit == "head"){
    return "\0\s[0]Don't poke my head either.";
  }
  else {
    return "\0\s[0]I guess that can't be helped.";
  }
}
```
* Write if( condition expression ) { process if the condition is correct }
* If you write else if( condition expression ) { process if the condition is correct } after the } of if, the condition expression will be checked if the previous if was incorrect, and if it is correct it will be executed.
  * You don't have to write else if you don't need it.
  * You can also write else if after the curly braces at the end of else if.
* If you write else { process if it's not correct }, the "process if it's not correct" will be executed if neither if nor else if have been executed correctly.
  * You don't have to write else if you don't need it, but you can't write multiple of them together.

Unlike jumps, if statements allow you to do whatever you want inside { }, so there is a lot of freedom. For example, you can create local variables, and then use if inside them.

Do not use semicolons when attaching a processing block of { } to the end of an if statement, such as an if statement. (It's easy to make a mistake, but when creating an associative array, { } is an expression, so you need a semicolon at the end.)

Also, if you create a local variable using local inside a processing block, you cannot take it outside the processing block. If you want to use the local variable even after the if statement has finished processing, prepare the local variable outside the if statement and then write the contents into the if processing block.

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

The while statement is similar to an if statement, in that it first checks the condition expression. If the condition is correct, the process inside { } is executed and the condition expression is checked again. If it is correct again, the process inside { } is executed again, and the process is repeated until the condition expression is no longer correct.

In this process, n is incremented by 1. The length of a linear array is a special read-only variable that obtains the number of contents of the linear array. This is used to execute the process as many times as possible while n is smaller than the size of the linear array, and a single string is constructed from the contents of the linear array.

One thing to note is that you must make sure that the condition expression does not remain correct indefinitely. For example, what about a loop like this?

```main.as
function OnMouseDoubleClick {
  local a = 1;
  while(a != 0){
    a = 1;
  }
}
```

a が 0 になると条件式が正しくなくなるためループは終了しますが、0 になることはないため永遠にループし続け、ゴーストはフリーズします。Aosora には、1 つのイベントでかなり大量の処理が実行されていると判断して処理を中断する安全機構があるため、SSP が強制終了することはあまりありませんが、このような処理を避けるように注意する必要があります。

ループ機構には for ループもありますが、ここでは省略し、「aosora-shiori Ghost 開発ガイド」の説明を参照してください。

### Function arguments

Let's take a closer look at what functions can do. First, you can add "arguments" to functions.

```main.as
function TestFunc(a, b) {
  return a + b;
}
 
talk OnMouseDoubleClick() {
  \0\s[0]One year from now will be {TestFunc(Time.GetYear(), 1)}.
}
```

You can write an argument list after the function name and the caller name, respectively. The passed arguments will be treated as local variables within the function, so in this code the two received arguments are added and returned.

Similarly, you can also add an argument list to talk. If there are no arguments, you can add () after the function name to indicate an empty argument list, or you can omit the argument list altogether.

The caller must add () to indicate that it is a function call. If you do not add (), it will be treated as the function itself in the expression without being called. As a technique, this can be used when storing a function in a variable.

Arguments can also be used with jump notation.

```main.as
talk OnMouseDoubleClick {
  >PokeReaction(Shiori.Reference[4])
}
```

### Automatic function calling

When calling a function, you need to add (), but there are some features that "call the function for you." A typical example is embedding. When the function itself is passed to embedding, it embeds the result of the call without arguments, so you can create an abbreviation with the function to simplify the call, for example when storing the user name in the save data.

```main.as
function UserName {
  return Save.Data.UserName;
}

talk OnMouseDoubleClick {
  \0\s[0]Don't poke me, {UserName}.
}
```

### Comments

Sozora has two comment notations. Both can only be used in function blocks. For now, they cannot be used in talk blocks.

* /* The space between these lines is the comment */
* // The comment continues to the end of the line

```main.as
/* The outermost part of the file belongs to a function block, so you can write comments here */

//Reaction to being pecked
talk OnMouseDoubleClick {
  %{
    //You can write comments in talk blocks by embedding a function block
  }
  :Meow.
}

//At startup
function OnBoot {
  //You can write comments in function blocks
  return "\0\s[0]Good morning.";
}
```

### Petting reaction

Petting reaction is also a stack of OnMouseMove events, so it cannot be implemented with SHIORI Event alone. Therefore, we use TalkTimer in the same way as random talk.

```main.as
function OnAosoraLoad {
  // Petting talk settings
  TalkTimer.NadenadeTalk = PettingReaction;
}

talk PettingReaction {
  \0\s[0]{Shiori.Reference[4]} was petted.
}
```

### Calling a function of a combined string

You might want to combine Shiori.Reference[4] and "Poke" to call a talk called "headPoke". However, while "Shiori.Reference[4] + "Poke"" will give you the string "headPoke", you would actually want a function with that name.

So we use the Aosora function Reflection.Get(). This can be used to get the value of a variable that matches a string with its name.

```main.as
function OnMouseDoubleClick {
  local talk_name = Shiori.Reference[4] + "Poke";
  local t = Reflection.Get(talk_name);
  if(t != null){
    return t();
  }
}
```

The desired name is created by adding the name of the judge and the string "Poke" to talk_name. Then, Reflection.Get(talk_name) is used to retrieve the talk that matches that name.

If there is no corresponding talk, a special value "null" indicating "there is nothing" is returned. As this is not a function, it cannot be called and an error will occur, so an if statement is used to check that this is not the case before calling it.

You may be wondering here whether it is a talk and not a function that is being called. That is correct, talks can also be called like functions. When a talk is called as a function, the result is returned as the "Sakura script to be spoken." By using this as the return value of the function as is, you will get the same result as if you had called the function directly. Of course, it can also be called with arguments, and the arguments can be received on the talk side.

### VisualStudio Code Extension

You can download vscode-extension.vsix from the same page where you download nar. This is an extension for VisualStudio Code. By installing it in VSCode, it will help you edit .as files by coloring them.

## 8. Conclusion

This concludes the introductory guide to ghost development using Aosora. For more detailed information beyond the "Advanced Topics," please see the "aosora-shiori Ghost Development Guide," so please take a look at that sometime.