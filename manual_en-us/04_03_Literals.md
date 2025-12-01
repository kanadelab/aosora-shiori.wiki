# Literals
`3`, `"item"`, `1.9`, `true` are "literals" which indicate a fixed value.

Literals that can be used in Aosora are as follows.
## Numbers
You can write numbers directly in the script, such as `8`, `1.6`, etc., and use them for calculations.  
In Aosora there is no distinction between integers and decimal numbers. If you divide `1`by `2`, the result is 0.5. `1` and `1.0`mean the same thing.
```
function Test {
    // You can calculate freely
    local v = 1.2 + 1.8;
    return v + 15;
}
```
A string is any content enclosed in `" "`.

### Embedding in strings
If you write an expression enclosed in `{ }` within a string, the result of the calculation will be embedded in the string.  
You can also use embedding within talk blocks.
```
local a = 123;
local str = "The number is {a + 27}";   // The number is 50
```

### Embedding in blocks
Code blocks can be placed within strings by enclosing them in curly braces with a percent symbol %{ }. However, the result will not be converted to a string. This is mainly used when you want to perform processing within a talk block.
```
talk Talk {
  %{
    local a = 1234;
  }
  This month's allowance is {a} yen!
}
```

### Raw strings
Strings enclosed within `' '` do not perform embedding.

### Escaping
In some programming languages, `\` is a special character that is used for escaping. In Aosora, it is used for SakuraScript, so there is no escape effect.
There is no escape character.

### Backquotes
`` ` ` `` is an alternative with the same function as `" "`.  
Since there is no escape character, if you want to write one of the two, enclose it in the other.

## Booleans
It can be one of two things, `true` or `false`, which mean something like "yes" or "no".  //TODO i'm really iffy on this one... google and firefox are both giving me weird output
It is often used for branches, such as "if" statements.

## null
It indicates that there is no value. For example, if you create a local variable with a `local` statement, but put nothing inside it, then the value will be `null`. //TODO i would like to check this one also, I added a few words here to help it make sense...