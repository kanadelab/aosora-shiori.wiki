_This document has been translated from Japanese. Please check the [original document](05_01_行頭指示) if something seems incorrect or outdated, and submit an issue if needed._

----

# Start of line directives
If you write like this, it will be indented like a function and will be easier to read. In the actual dialogue, the indented parts will be ignored and it will only say "Hello!"
```
talk Talk() {
  Hello!
}
```
In a talk block, the behavior of each line in the block is determined by special characters at the beginning of the line.  
Half-width spaces and tabs at the beginning of a line are ignored until there is another character, to allow for indentation.


## No indication at the beginning of a line

If there is no indication at the beginning of a line and text is written directly, the text up to the end of the line will be treated as dialogue. If the text is on the second or subsequent line, \n tags are automatically inserted. You can use variable expansion with { } just like you can in string literals.
```
talk Test {
  Hi!
}
```
## Jump >

Lines beginning with a greater than sign > are jump instructions. The execution of the dialogue is interrupted there and the function at the jump destination is called.
```
talk Test {
  >NightTalk: Time.GetNowHour() > 19
  >Talk(40)
}
```
Fill in the symbol to jump to after the greater than sign >. You can also add optional arguments in parenthesis ( ). You can optionally add a colon : followed by a condition expression. If a condition expression is present, it will attempt to execute the jump instruction only if it evaluates to true.

If the jump destination symbol is not a callable object such as a function, processing continues to the next line without jumping. The same is true if the destination symbol has a calling condition and there is no destination to jump to.

### Jumping precautions
The principle of "jumping to a specified function (talk)" requires caution, and becomes problematic when "jumping to a function returned by another function".

In this example, suppose you want to jump to the result returned by GetFunc().
In that case, specifying a jump to `>GetFunc` or `>GetFunc()` will be interpreted as "jump to GetFunc", failing to achieve the intended result.

You need to write it as `>GetFunc()()` to call the function that is called by GetFunc.

```
function GetFunc {
  return SomeFunction;
}

talk JumpTest {
  >GetFunc()()
}
```



## Speaker designation 1:, ::

Lines beginning with a colon or number + colon specify the speaker (scope).

* 0: \0 will speak
* 1: \1 will speak
* 2: \p[2] will speak
* : If \0 is speaking, switch to \1. Otherwise switch to \0.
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