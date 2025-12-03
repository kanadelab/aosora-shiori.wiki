_This document has been translated from Japanese. Please check the [original document](04_07_制御文) if something seems incorrect or outdated, and submit an issue if needed._

----

# Control statements
Control statements are structures such as loops and branches used in function blocks.

## if, else

Conditional branches can be set up.  
If the expression is true, it goes to the "if" block. If it is false, it goes to the "else" block.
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
* The condition part must always be enclosed in parenthesis ( ).
* After the "if" and "else" statements, a code block can be written enclosed in curly braces { }, or if it is a single statement the curly braces can be omitted.
* You can use multi-step branching with if - else if - else.

### true or false
When using comparison or relational operators like `==`, or when a function call returns `true` or `false` in the expression, the result will branch accordingly. However, you can input any value into `if`. Keep in mind that the value determines whether it evaluates to true or false.

* Treated as false:
  * `null`
  * The number `0`
    * Note that the numeric values `0.0` and `0.00` are equivalent, but the strings `"0"` and `"0.0"` evaluate to true.
  * An empty string `""`
    * Not spaces, only strings with no characters at all.
* Treated as true:
  * Everything except items treated as false

## for

The "for" loop statement is useful for creating a range loop.
```
// 数値の合計を示す例
local result = 0;
for(local i = 0; i < 10; i++){
  result += i;
}
```

In the parenthesis of the "for", write an initialization expression, a condition expression, and an increment expression, each separated by semicolons ;. As an exception, the "local" statement can be used in initialization expressions.

1. Execute initialization expression
2. Execute the condition expression
3. If the result of the condition expression evaluates to false, the for loop ends and the program proceeds to the next statement.
4. Execute the body block of the for statement
5. Execute the increment expression
6. Return to 2 and evaluate the condition expression again

### while

The "while" statement implements a general conditional loop.  
The condition is evaluated each time the body is processed, and the body is processed repeatedly as long as the condition is true. When the condition becomes false, the loop ends.
```
local a = 0;
// Basic example of a while loop: The loop runs while the condition is true.
// Here, it's set to a < 3 to demonstrate how it runs.
while(a < 3) {
  a += 3;
}
```

### foreach
This is a new feature for looping through arrays and associative arrays.  
When written in the format `foreach(local [variable name] in [target]){}`, the contents of the elements in the target array are assigned to the variable, and the loop iterates through all elements of the array.  

```
local items = [1,2,3];
local result = 0;
foreach(local a in items) {
   result += a;
}
```

If you specify a second variable name with a comma, the second variable will store the array index or associative array key.  
Even if you only want the key, you cannot omit the first variable, so please specify something appropriate.
```
local items = [1,2,3];
local result = 0;
foreach(local value, key in items) {
  result += value;
}
```

* If you omit the "local" keyword, the variable is written to the outer scope.
* You cannot perform operations that change the number of elements of the object being looped through with "foreach".
  * An error occurs when attempting to perform such an operation.

 

### break

Exits 1 running loop.
```
while(true) {

 //Leaving the loop
 break;

 //This section is not executed

}
```
### continue

Advances the currently running loop to the next iteration.
```
for(local i = 0; i < 10; i++ ){

  if(i < 5){
    continue;
  }

  //If the "continue" is executed, this section is not executed
}
```
### return

The "return" statement is used to assign a return value to a function, or terminate it prematurely.
```
function Func {
  return 2;
}
```

 