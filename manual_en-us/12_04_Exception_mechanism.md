_This document has been translated from Japanese. Please check the [original document](12_04_例外機構) if something seems incorrect or outdated, and submit an issue if needed._

----


# Exceptions
Exceptions are a mechanism modeled after the error handling systems found in common programming languages.  
When a problem occurs after launching a ghost on Aosora (other than a load failure due to syntax errors, etc.), an "exception" is raised and a "runtime error" is displayed in the ghost's balloon.

By handling exceptions correctly, you can continue processing as needed, avoid showing the "runtime error" to the user, or deliberately trigger an "exception" within your script.

## Principles of exceptions and errors
Aosora is designed to be easy to use even for those without extensive programming knowledge.  
As a general rule, "processing failure" is not an exception, and functions that return information via a return value will return "null" or indicate success/failure through the return value.  
Exceptions are only thrown when the argument content is clearly incorrect or when the number of arguments is insufficient.

The approach is to minimize exceptions as long as the functions are used correctly, allowing users to write basic processing without requiring the knowledge covered in this section.

## Raising an exception

To raise an exception from a program, write an exception object after the "throw" statement.  
Passing a value is similar to the `return` statement.  
However, only instances of the Error class and its subclasses can be passed here. In the example below, the Error class is created using "new". (For "class" and "new", please refer to the class documentation.)
```
function Test {
  throw new Error();
}
```
Doing this will interrupt processing and cause a runtime error when the `throw` statement is executed.

You can also add an error message.  
By the way, the following is a bad example. It's usually a good idea to indicate what the problem is.
```
throw new Error("Error!");
```

また、例外はクラスなので継承によってオリジナルの例外をつくることもできます。  
Error クラスの詳しい中身は末尾の追加機能群にまとめています。
```
class MyError : Error {
  init : base("エラーです") {
  }
}
```

## Handling exceptions
By handling thrown exceptions appropriately, you can handle them quietly without displaying a runtime error.  
Use the `try - catch' syntax as shown below.

The "try" and "catch" statements are used as a pair.  
If an exception occurs within the "try" block, execution stops immediately, similar to a runtime error. However, instead of triggering a runtime error, the "catch" block's code is executed.  
The same is true if an exception occurs in a function called in a "try" block; only the "catch" block corresponding to the innermost "try" block is processed.
If no exception occurs, the "catch" block's code will not be executed.
```
try {
  local isError = true;
  if(isError){
    throw new Error();
  }
  return "No errors occured";
}
catch (err) {
  return "{err.ToString()} An error occurred.";
}
```

In this example, changing the "isError" variable allows you to use the "return" statement in the "try" block when there is no error, or terminate processing with an error and use the "return" statement in the "catch" block. 
`catch (err) { }` creates a local variable named "err" and assigns error content to it. If you don't need it, you can just write `catch {}` instead.
Either way, there will be no "runtime error".

You may have processing that you want to perform whether an exception occurs or not. In that case, use a "finally" block.  
It is executed when the "try" block finishes without an exception, or when an exception occurs and the "catch" block finishes executing.  
A special feature is that even if you use a return statement in either block, the "finally" block is executed before leaving the function.
```
try {
}
catch(err) {
}
finally {
  // Do something here
}
```

* You can also re-throw exceptions within a "catch" block. Simple use `throw err;`.
  * In this case, it will be handled by a higher-level "try - catch", or if it is not handled, it will result in a runtime error.
