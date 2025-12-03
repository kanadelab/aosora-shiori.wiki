_This document has been translated from Japanese. Please check the [original document](04_05_変数) if something seems incorrect or outdated, and submit an issue if needed._

----

# Variables
You can declare (create) variables in function blocks.  
Variables can be used to store numbers or strings during calculations.

# Local variables
A statement starting with "local" is a local variable declaration.  
Local variables are used for things needed only within that function. They can have the same name as variables in other functions without causing problems, which makes them convenient.

You don't have to have an assignment expression, but in that case it is assumed to be null.
```
local name = 10.0;
```

# Scope of local variables
Local variables have block scope and can only be used within the block where they are declared.
This prevents local variables in unrelated locations from having overlapping contents, making it easier to avoid name collisions.

Variables are containers for data, not the numbers themselves, so passing values outside their scope using `return` does not cause the values to become unusable.

```
if(a) {
    local b = 10;
}

// There is no b here

if(c) {
    local b = 20;   // This is different from the above b
    return b;
}

```

Since the scope is valid across a whole function, you can create local variables in the outermost scope that exist only in that file.

```
local test = "test";

function Test {
    return test;
}
```

# Unit variables
When you assign a value to a variable without the `local` specification, it is treated as a unit variable.  
Units will be described in a later chapter, but these variables are similar to what are called global variables and can be accessed from anywhere.

```
A = 123;

function Test {
    return A;   // Use unit variable A
}
```
