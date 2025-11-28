While aosora 0.2 is in beta, this will be kept on a separate page.  
Corresponding version: 0.2.5

You can use Aosora without knowing these functions.  
This is intended for when you want to do more advanced programming with Aosora, so you only need to read them when you feel the need.

# class
It offers a limited version of the class functionality found in typical object-oriented languages.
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


# unit
Units are a feature equivalent to namespaces and packages in other programming languages. Aosora doesn't have a concept like package management, and because it's a dynamic language, namespaces didn't seem right. So, I defined my own keyword, "unit".

In Satori, all dictionary words and sentences are treated equally. Therefore, when borrowing someone else's dictionary to create something, you always have to check for name conflicts between that dictionary and your own.
Aosora allows you to specify a "unit" for each file, allowing you to broadly categorize files. This means code you want to share with others can be given its own original "unit" name, minimizing conflicts with function names and such in other people's code.

```
unit myunit;

function MyFunc {
  return "Hello";
}
```

Specify the unit name after the "unit" keyword, followed by a semicolon.
A unit can only be specified once per file, and it must be in the outermost part of the file.

Writing it as above, the MyFunc function will become "the MyFunc function in the myunit unit".
Now let's prepare another file.

```
talk OnMouseDoubleClick {
  \s[0]{MyFunc()}
}

function MyFunc() {
  return "Hi!";
}
```

This time, there is a MyFunc function with the same name in a different file.  
However, the MyFunc function in this file is the one that will be called by OnMouseDoubleClick.  
The "MyFunct function in the myunit unit" is located within a unit (or compartment) named myunit, so it is clearly distinguisted from this MyFunc.

To call myunit's MyFunc, write it like this:

```
talk OnMouseDoubleClick {
  \s[0]{unit.myunit.MyFunc()}
}
```

`unit.myunit` refers to the unit called myunit, and calls MyFunc within it.  
This approach reduces the risk of name collisions because accessing elements in another unit requires using the "unit" keyword.

## Implicit "main" unit
The code above and code from the Aosora 0.1 generation did not specify a unit.  
In this case, it is implicitly placed in the "main" unit. In other words, the code above is equivalent to the code below.

```
unit main; // This is not necessary

talk OnMouseDoubleClick {
  \s[0]{MyFunc()}
}

function MyFunc() {
  return "Hi!";
}
```

Here, MyFunc can also be called as unit.main.MyFunc(). (This is the calling method used outside the main unit.)

The main unit has two important characteristics to keep in mind.
* Scripts that do not specify a unit name are placed in the main unit
* SHIORI Events call functions or talks in the main unit

The second feature is very important. If code you share with someone needs to receive SHIORI Events, it would cause problems if the receiving ghost also uses the same SHIORI Event.
To prevent this from happening, SHIORI Events cannot be received outside the main unit.

That said, there are cases where you need to receive SHIORI Events, such as when using the `\q[]` selection tag. In those cases, simply deploy it to the main unit.
```
unit myunit;
function OnMouseDoubleClick {
 //Do something
}

//Write to a variable in the main unit
unit.main.OnMouseDoubleClick = OnMouseDoubleClick;
```

This way, you can write any variable from another unit to the main unit's OnMouseDoubleClick event. While this might not be a problem for custom event names, arbitrarily overriding commonly used events like OnMouseDoubleClick may cause problems for users.

It might be preferable if the user could control whether or not to override the main unit, such as by only overriding when the Setup function is called, as shown below.  
Also, in this case, if the user does not want to override, calling `unit.myunit.OnMouseDoubleClick` separately at an appropriate time could also be an option.
```
unit myunit;

function OnMouseDoubleClick {
 //Do something
}

function Setup {
  //Write to a variable in the main unit
  unit.main.OnMouseDoubleClick = OnMouseDoubleClick;
}
```

Finally, avoid using `system` or `std` in your own unit names.  
These names are reserved for built-in Aosora functionality, so it's best to avoid conflicts with them.

## Omitting the unit name with "use"
Writing unit.myunit.X every time you want to call the functionality of another unit can be a bit tedious, so there's a way to abbreviate it.
By specifying the unit name after the "use" directive, you can access "myunit" directly without the "unit" keyword.
```
use myunit;

myunit.Setup();
```

In addition to "units", you can also specify "something within a unit". Therefore, specifying `myunit.Setup` allows you to omit the `unit.myunit` prefix when calling the "Setup" function.  
However, the scope of "use" is limited to "something within a unit". You cannot specify things like "a certain element of an associative array within a unit".
```
use myunit.Setup;

Setup();
```

Using an asterisk will call all elements within the specified unit as-is.
```
use myunit.*;

Setup();
```

The more you omit, the less you'll have to write, but you should avoid getting to the point where you can't tell which unit's functions you're calling.
It's best to limit omissions to frequently used elements.

Other points to note
* As with the "unit" specification, "use" can only be used at the outermost part of a file.
  * "use" affects the entire file.
* Even if you write `use myunit.*;` in the main unit, SHIORI Events will not directly call the functions in the "myunit" unit.
  * It is only to simplify the descriptions in that file.
* All scripts implicitly include the equivalent of `use system.*;`.
  * The "Shiori" used in Shiori.Reference[0], etc., actually belongs to the "system" unit and can be called with unit.system.Shiori, allowing it to be used in the same way as in Aosora0.1.
* All scripts implicitly include the equivalent of `use (the unit name of the file).*;`.
  * This is why you don't need to write the lengthy unit.X for your own unit.
* If a function call name conflicts with another unit's function call name due to "use", the one that was used first takes precedence.
  * Regardless of the order, specifications without an asterisk have higher priority than specifications with an asterisk.
    * The priority rules in this area are difficult to understand and may be subject to revision, so please avoid operations that may result in name conflicts.
  * Even if they share the same call name, since one is selected to call as shown here, it does not become a "call method that combines them and then selects randomly from among them".

## Hierarchical unit
Units can be nested hierarchically (units containing other units) using periods.

Specifying a unit in this way will result in a statement like "the 'internal' unit within the 'myunit' unit".
Within the script of a nested unit, the `use` setting will include not only the `myunit.internal` unit but also the parent `myunit` unit.
```
unit myunit.internal;
```
This may be useful for separating functions that are used externally and functions that are only used internally.

# Unit files
Even if you use units to group scripts into separate functions, having multiple units means you have to write each one individually in ghost.asproj when using them, which is cumbersome.  
In such cases, use unit files.

Unit files are created with the `.asunit` extension, and allow you to separate the contents of ghost.asproj into different files.  
For example, create a file called file.asunit and list the scripts like this:
```
file1.as
file2.as
file3.as
```

In ghost.asproj, specify the unit file with `unit`.
```
unit,file.asunit
```

By doing this, the contents of file.asunit will be imported into ghost.asproj, so when applying the file to other ghosts, less content needs to be written in asproj.

* Within a unit file specified by `unit,(file name)`, you can specify the filename of scripts to load, or further specify another unit with `unit,(file name)`, but you cannot configure anything else.
  * This is to prevent the unit file from overriding special settings on the asproj side.
* File paths specified within a unit file are relative paths from the folder containing the unit file.
  * This may be useful when organizing units into folders.
* The function itself is a file loading specification, so it is not directly related to units.
  * There is no harm in combining different units into one unit file, or writing the main unit into a unit file.
* Even if the same script/unit file is specified multiple times throughout the project, it will not be loaded multiple times.

# Exception
Exceptions are a mechanism modeled after the error handling systems found in common programming languages.  
When a problem occurs after launching a ghost on Aosora (other than a load failure due to syntax errors, etc.), an "exception" is raised and a "runtime error" is displayed in the ghost's balloon.

By handling exceptions correctly, you can continue processing as needed, avoid showing the "runtime error" to the user, or deliberately trigger an "exception" within your script.

## Principles of exceptions and errors
Aosora is designed to be easy to use even for those without extensive programming knowledge.  
As a general rule, "processing failure" is not an exception, and functions that return information via a return value will return "null" or indicate success/failure through the return value.  
Exceptions are only thrown when the argument content is clearly incorrect or when the number of arguments is insufficient.

This approach minimizes exceptions as long as the functions are used correctly, allowing users to write basic processing without requiring the knowledge covered in this section.

## Raising an exception

To throw an exception from a program, write an exception object after the "throw" statement.  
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

Also, since exceptions are classes, you can create original exceptions through inheritance.  
Details of the Error class are summarized in the additional features section at the end. //TODO find the proper name of this after translation?
```
class MyError : Error {
  init : base("Error") {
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

この例では isError 変数をかえるとエラーではない場合の try ブロックの return を使ったり、エラーで処理を中断して catchブロックの return を使ったりします。 
`catch (err) { }` は err の箇所は指定した名前でローカル変数を作って、そこにエラーの内容を書き込んでくれます。いらなければ　`catch { }`とすることもできます。
いずれにしても、「実行時エラー」にはなりません。

もし例外があってもなくてもやりたい処理があるかもしれません。その場合は finally ブロックを使います。  
try ブロックを例外なく終えた場合、もしくは例外があって catch ブロックを実行終えたときに実行します。  
特殊な点として、いずれかのブロックで return 文を使ったときでも、finally ブロックを実行してから関数を離脱します。
```
try {
}
catch(err) {
}
finally {
  // ここでなにかする
}
```

その他のポイント
* catch ブロックで例外を再スローすることもできます。`throw err;` とすればいいです。
  * この場合、更に上位の try - catch によって処理されるか、処理されなければ実行時エラーになります。

# 追加の機能群
std ユニットを新規追加して、system ユニット（従来からある TalkTimer などが所属する）よりもゴースト開発的に優先度が下がる機能群を配置するようにしてあります。  
system ユニットと違って暗黙のuse指定が入らないのでunitキーワード経由で使うか、使うファイルでuseを書くと良いです。

## unit.std.File
ファイルシステムアクセスの機能です。  
セキュリティの観点からSecurityLevelがLocalではないSHIORIリクエストではすべて失敗します。  
パスは空文字ではない文字列を入力して下さい。そうでない場合は例外をスローします。

```
local str1 = File.ReadAllText("test.txt");
local str2 = File.ReadAllText("test.txt", "Shift_JIS");
```
File.ReadAllText() はテキストファイルを読み込んでその内容を文字列で返します。失敗するとnullが返ります。  
読み込むファイルがUTF-8ではない場合は文字コードの指定が必要です。（現状Shift_JISのみ）

```
File.WriteAllText("test.txt", "てすと");
File.WriteAllText("test.txt", "てすと", "Shift_JIS");
```
File.WriteAllText() はテキストファイルを書き込む関数です。成否がtrue/falseで返ります。  
同名のファイルは上書きするので注意してください。  
Shift_JIS で書き込みたい場合は文字コードを指定します。

```
File.Move("test.txt", "test2.txt");
File.Copy("test.txt", "test2.txt");
```
File.Move(), File.Copy() はファイルを移動/リネームまたはコピーする関数です。移動元、移動先の順で書きます。成否がtrue/falseで返ります。  
移動先ではファイルを上書きするので注意してください。

```
File.Exists("test.txt");  // 存在するか
File.IsFile("test.txt");  // ファイルか
File.IsDirectory("test.txt"); // フォルダか
```
これらの関数は指定したパスがフォルダ(ディレクトリ)もしくはファイルか、そもそも存在するかをtrue/falseで返します。

```
File.CreateDirectory("test/test");
```
File.CreateDirectory() はフォルダを作ります。成否がtrue/falseで返ります。  
指定したフォルダに親フォルダがない場合は、親フォルダも自動的につくります。


## unit.std.JsonSerializer
aosora のデータをjson文字列と相互に変換します。  
セーブデータと同じ仕組みを使っているので、変換・復元できるかどうかはセーブデータと同じルールになります。

```
local str = JsonSerializer.Serialize(obj);
```
JsonSerializer.Serialize() は json文字列にaosoraのデータを変換します。  
javascriptの JSON.stringify() に似ています。

```
local obj = JsonSerializer.Deserialize(str);
```
JsonSerializer.Deserialize() は json文字列をaosoraのデータに変換します。失敗するとnullを返します。  
javascriptの JSON.parse() に似ています。

## unit.system.Error
例外の基底クラスです。これか、これを継承したクラスのみthrow文が使えます。そうでなければthrowが使えないという実行エラーになります。  
ちょっと機能がしょぼいので、もう少しデータをいれられたりするようになるかもしれません。

```
new Error("メッセージ");
new Error();
```
コンストラクタ引数はエラーメッセージを指定できます。  
省略しても動きます。

```
local e = new Error();
e.ToString();
```
ToString() は、コンストラクタで渡したエラーメッセージを取得します。

## unit.system.RuntimeError
aosora 側が発生させる例外です。Errorを継承しています。  
インスタンス型判定でaosoraが発生させたものか、ゴースト側のスクリプトが発生させたものかの区別をすることもできます。

```
try {
  // ...
}
catch(err) {
 if(err.InstanceOf(RuntimeError)){
   // aosora のエラー
 }
 else {
   throw err;
 }
}
```

# foreach 文
配列・連想配列ループのための新機能です。  
`foreach(local 変数名 in 対象) { }` の形式で書くと、対象の配列の要素の中身を変数に代入して配列の要素ぶんループします。  

foreach は、いまのところ配列と連想配列にだけ使うことができます。  
連想配列に使った場合、内容の追加順とループ順が一致するとは限りません。

```
local items = [1,2,3];
local result = 0;
foreach(local a in items) {
   result += a;
}
```

カンマで２つ目の変数名を指定すると、２つ目の変数には配列のインデックス・連想配列のキーが格納されます。  
キーだけがほしい場合でも１つ目は省略できないので、適当に何かを指定して下さい。
```
local items = [1,2,3];
local result = 0;
foreach(local value, key in items) {
   result += a;
}
```

* local キーワードを省略した場合、外側スコープの変数に書き込まれます。
* foreachでループさせている対象は、その間要素数が変動する操作をすることができません。
  * 操作を行おうとするとエラーが発生します。

# null合体演算子
`??` は null合体演算子といいます。`a ?? b` の式の場合、aがnullでなければaを、aがnullならbを結果として返します。  
a が null でなかった場合はその時点で結果が決まるため、bは評価しません。

値がnullだった場合に限り、別の値を割り当てたいときに使えます。
```
local A = null;
local B = "test";

local a = A ?? B; // "test"
```

`??=` は `+=` のように代入をかねた式です。  
現在値がnullであれば右の値を、現在値がnullでなければ現在値を再代入します。  

# アンロードイベント
aosora のアンロード時、セーブデータ保存の直前に `OnAosoraUnload` イベントを発生させるようになりました。  
終了時に何らかの処理を行うときにいいでしょう。  

ただし、変数を別な場所に持っておいて OnAosoraUnload 内で `Save.Data` にそれらを反映する…というつくりは慎重になるべきです。  
ここでエラーが発生してもそのままゴーストを終了するほかないのですが、そうなると OnAosoraUnload の処理が途中で終了してセーブデータを書き込むことになり、データが意図せず中途半端な状態になってしまうことがあるかもしれません。
ゴースト起動中の必要な場面で `Save.Data` をこまめに更新するほうが確実です。