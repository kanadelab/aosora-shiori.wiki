_This document has been translated from Japanese. Please check the [original document](04_06_式と計算) if something seems incorrect or outdated, and submit an issue if needed._

----

# Formulas and calculations
"Expressions" can be used almost everywhere in Aosora.  
You can use expressions anywhere you can use literals, and literals themselves can be considered expressions.

The simplest use case for expressions is probably variables.
```
local a = expression;
```
You can perform calculations using an expression. It is an expression even if you don't perform a calculation.
```
local a = 30;               // expression
local b = 12 + 18 + a;      // expression
```

## Arithmetic operations
Add and subtract numbers. Addition is also used to concatenate strings.
### Addition `+`
  * Adds values together.
  * Numerical values are added as numbers.
  * Strings are concatenated. If one is a string, the other is converted to a string and then concatenated.

### Subtraction `-`, multiplication `*`, division `/`, modulus `%`
  * Numbers are calculated as expected. For anything else, a special value called NaN is returned, which means "Not a Number".

## Relational operators `==`, `!=`, `>`, `<`, `>=`, `<=`
It compares the values on the left and right sides and evaluates to `true` if either is true, and `false` if not.
They are commonly used as the condition for "if" statements and loops.
* `==` If equal
* `!=` If not equal
* `\>` If the left side is greater than the right side
* `\<` If the right side is greater than the left side
* `\>=` If the left side is greater than or equal to the right side
* `\<=` If the right side is greater than or equal to the left side

## Logical operators &&, ||, !
"and" condition, "or" condition, and true/false inversion.

## Object member operator .
  * References the contents of an object like an associative array in the form `Obj.Key`.
  * Does not support numeric keys; use index reference instead.
## Index reference [ ]
  * Use the form `Obj["Key"]` to access the contents of objects like associative arrays.

## Calculation order specification
You can also specify the order of operations using parenthesis `( )` .
```
local a = 2 + 3 * 2;    // 8
local b = (2 + 3) * 2;  // 10
```

## Function call expressions
* You can call a function by placing `()` immediately after it.
* Arguments can be passed inside the `()`, separated by `,`.
* An a function call doesn't necessarily have to "pass a result to something", it can be used on its own.
```
function TestFunc1 {
    return "a";
}

function TestFunc2(v) {
    return v + 9;
}

function OnBoot {
    local result1 = TestFunc1();
    local result2 = TestFunc2(15);
    TestFunc1();

    return "\0\s[0]{result1} and {result2}";
}
```

## null coalescing operator
`??` is called the null coalescing operator. For the expression `A ?? B`, if A is not null, it returns A as the result, and if A is null, it returns B as the result.  
If A is not null, the result is determined at that point, so B is not evaluated.

It can be used when you want to assign a different value only if the original value is null.
```
local A = null;
local B = "test";

local a = A ?? B; // "test"
```

`??=` is an expression that also performs assignment, similar to `+=`.  
If the current value is null, it assigns the value on the right side. Otherwise, it reassigns the current value.  

## Associative array initialization expression { }
The initialization expression for an associative array is written using the notation "name:value" inside curly braces `{ }`.
Multiple entries can be separated by commas.
Only characters that can be used in symbol names can be used for the name, but various expressions can be used for the value.
```
local a = {
  b: 12,
  c: "12345"
};
```

Although it is similar to an if statement, it is an expression and not a code block, so a semicolon ; is required even though it ends with a brace `{ }`.

## Linear array initialization expression [ ]
Values can be listed inside brackets `[ ]`, separated by commas. An array will be created with the contents in that order, starting from 0.
```
local a = [0,1,2,3,4,5];
```
Versions up to demo4 generated an associative array with index keys, but now it generates a linear array object. Elements can be retrieved using the subscript [ index ], and available methods are listed in the "Built-in objects" section.

## function expression
Function initialization expressions beginning with "function" return a function object. Function expressions are also terminated with braces `{ }`, but since they are part of an expression, they still require a semicolon.
```
local a = function(){ return 1; };
a();
```
Function expressions are the same in the sense that they create functions, but there are differences. A function expression creates a function itself, while a function definition adds a function to a set of function objects. Therefore, a function expression does not have a function name or a calling condition.

### Shorthand notation for function expressions
This is an abbreviation that can be used in place of function() by enclosing the list of optional arguments in `| |`. If there is only one expression in the list, "return" can also be omitted.
```
local a = || { 1; };
a();
 
local b = |n| { "1234" + n; }
b("5678");
```