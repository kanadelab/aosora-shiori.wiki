_This document has been translated from Japanese. Please check the [original document](12_03_クラス) if something seems incorrect or outdated, and submit an issue if needed._

----

# Classes
There is a limited version of the class functionality found in typical object-oriented languages.
It may be easy to understand for those who have used such languages, but it is a somewhat complex feature.

Simply put, a class is a combination of an associative array and a function, and allows you to set processes and data together.
```
class MyClass {
  init {
    this.count = 0;
  }

  function AddCount {
    this.count += 1;
  }
}
```

First, a class is written using the "class" keyword followed by the name of the class, enclosed in curly braces.
`init { }` is similar to a function, but it is called a constructor, and is called when an instance of the class is created using the "new" keyword. Like functions, it can accept arguments. If you don't want to do anything you may omit it, but in most cases it is used to set the initial state of the class (such as setting a number to zero).

You can also write functions and talks.

When using it, use the "new" keyword, such as `new MyClass()`. This invokes the earlier "init" method, and arguments can be written if necessary. This creates an instance of the class, and you can access its contents, obtain variables, and call functions in the same way as an associative array.
```
function TestFunc {
  local obj = new MyClass();
  obj.AddCount();
  return obj.count;
}

```

## "this" keyword
The keyword "this", which has appeared many times in this text, is a keyword that indicates an instance of a class.

In the example below, two MyClass() instances are created, each with different content.
When AddCount() is called on objA, the "this" keyword within the AddCount function is assigned to objA.
```
local objA = new MyClass();
local objB = new MyClass();

objA.AddCount();
```

Those familiar with programming may know that in some languages the "this" keyword can be omitted.
Aosora is a type of language in which the "this" keyword cannot be omitted.
## Inheritance and Overriding
Classes can be extended through inheritance.
When creating a class, you can inherit by specifying the class name followed by a colon and then the class to inherit from. Inheritance allows you to add functionality and override existing methods.

```
class MyClass2 : MyClass {
  function AddCount() {
    this.count += 10;
  }
}
```

Because MyClass2 extends MyClass, the MyClass constructor is executed automatically and sets this.count to 0.
However, because AddCount() is the same function that is found in MyClass, it is treated as an override and is called instead of MyClass's Addcount(), incrementing the count by 10.

Functions can be overridden, but constructors cannot. Constructors are called in the order of the parent class, then the inherited class.
If the parent constructor requires arguments, you can write "base" and an argument list after "init", like `: base(...)`, and the parent class constructor will be called with those arguments.
If you omit `: base(...)` or omit the constructor itself, nothing will be passed to the parent class's constructor.
```
class MyClass3 : OtherClass{
  init(arg) : base(arg) {
    this.count = 5;
  }
}
```

## Important note on class usage
Please note that class entities cannot be stored in save data.