aosora 0.2がベータである間別ページに独立させておきます。

これらの機能は知らなくてもaosoraを使うことができます。  
もっとaosoraで本格的なプログラミングのようなことをしたい場合にむけたもので、必要になったと思ったときに読む程度で構いません。

# クラス
一般的なオブジェクト指向言語に搭載されている、クラス機能をちょっとかじった程度の機能があります。
そういった言語を触ったことがある人には理解しやすいかもしれませんが、少しこみいった機能になっています。

クラスは簡単に言えば連想配列と関数を組み合わせたもので、処理とデータをセットにすることができます。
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

まず、クラスの記述は class キーワードとそのクラスの名前に続けて、中括弧で囲んだ中で行います。
`init { }` は関数によく似ていますがコンストラクタといって、newキーワードでクラスの実体を作ったときに呼び出されます。関数と同じで引数をつけることもできます。何もしたくない場合は書かなくても構いませんが、たいていの場合クラスの最初の状態（数字をゼロにしておくとか）のために使うことが多いです。

そのほか関数やトークを書けます。

使うときは、`new MyClass()` のようにnewキーワードを使って、クラス名を関数のように呼び出します。ここでさきほどの init が呼ばれるので、必要であれば引数を書くことができます。これでクラスの実体（インスタンス）ができるので、連想配列と同じように中身を参照して変数を取得したり関数を呼び出したりすることができます。
```
function TestFunc {
  local obj = new MyClass();
  obj.AddCount();
  return obj.count;
}

```

## thisキーワード
たびたび登場していた this は、キーワードです。クラスの実体を示すものです。

下記の例では２個のMyClass() をつくりました。それぞれ別物の中身を有しています。
objAでAddCount()を使っていますが、このとき AddCount 関数の this には objA が割り当てられます。
```
local objA = new MyClass();
local objB = new MyClass();

objA.AddCount();
```

プログラミングに詳しい方は、言語によってthisキーワードを省略できるものがあることを知っているかもしれません。
aosora はthisキーワードを省略できないタイプの言語です。
## 継承とオーバーライド
クラスは継承によって拡張できます。
クラスを用意するときに、クラス名に続けてコロンと継承元のクラスを指定することで継承ができます。継承すると機能の追加と上書きができます。

```
class MyClass2 : MyClass {
  function AddCount() : {
    this.count += 10;
  }
}
```

MyClass2 では MyClass を拡張しているため、MyClassのコンストラクタは自動的に実行されて this.count を 0 にします。
ただし AddCount() は MyClass と同じ関数で用意しているので上書き扱いなり、MyClass の AddCount() ではなくこちらが呼ばれて10増えます。

関数は上書きしますがコンストラクタは上書きせず、継承元→継承先の順でそれぞれが呼ばれます。
継承元のコンストラクタが引数を必要としている場合は、init の後に`: base(...)` という感じでbase と引数リストを書けばその内容で親クラスのコンストラクタが呼び出されます。
`: base(...)` を書かない場合や、コンストラクタ自体を省略すると、親クラスのコンストラクタには何も渡されません。
```
class MyClass3 : OtherClass{
  init(arg) : base(arg) {
    this.count = 5;
  }
}
```

## クラス使用の注意点
クラス実体はセーブデータに格納できないため注意して下さい。  


# ユニット
ユニットはほかのプログラミング言語でいう名前空間やパッケージに該当する機能です。aosoraはパッケージ管理のような概念がなく、動的な言語のため名前空間というのも違う気がしたので独自に unit というキーワードを定義しています。

里々はすべての辞書の単語群や文が同等に扱われるため、他人の辞書を借りて何か作るときには必ずそれと自分の辞書と名前が被る箇所がないか確認しないといけませんでした。
aosora はファイルごとに「ユニット」を指定しておおきく種類分けをすることができるので、誰かに貸せるようなコードは自分のオリジナルの「ユニット」名をつけることでほかの人と関数名などが被ることを最小限におさえることができます。

```
unit myunit;

function MyFunc {
  return "Hello";
}
```

`unit` キーワードに続けてユニット名、セミコロンでユニット名を指定します。
ユニットを指定できるのはファイルごとに１回だけで、ファイルのもっとも外側の部分でないといけません。

上記のように書くことで、MyFunc関数は「myunitユニットのMyFunc関数」ということになります。
ここで別ファイルを用意してみます。

```
talk OnMouseDoubleClick {
  \s[0]{MyFunc()}
}

function MyFunc() {
  return "Hi!";
}
```

今度は別ファイルにさきほどと同じ名前の MyFunc関数があります。  
ただし、OnMouseDoubleClick から呼び出されるのはこのファイルのMyFunc関数になります。  
「myunitユニットのMyFunc関数」はmyunit というユニット（区分け）の中にあるので、このMyFuncとは明確に区別されます。

myunitのMyFuncを呼び出す場合、このように書きます。

```
talk OnMouseDoubleClick {
  \s[0]{unit.myunit.MyFunc()}
}
```

`unit.myunit` で myunit というユニットを示し、その中のMyFuncを呼び出しています。  
このように「別のユニットの何かを触る」ために unitキーワード経由で触らないといけないために名前かぶりのリスクを減らすことができます。

## 暗黙のmainユニット
上記のコードや、aosora 0.1世代のコードも unit は指定していませんでした。  
この場合、暗黙のうちに main ユニットに配置されることになります。つまり、先ほどのコードは下記のコードと同じです。

```
unit main; // かかなくてもいい

talk OnMouseDoubleClick {
  \s[0]{MyFunc()}
}

function MyFunc() {
  return "Hi!";
}
```

ここでは MyFunc を unit.main.MyFunc() と呼び出すこともできます。（mainユニット外からはこの呼び出し方を使います）

main ユニットには重要な特徴が２つあるので、ユニットを使う場合は覚えておいてください。
* ユニット名を指定しないスクリプトは main ユニットに配置される
* SHIORI Event は main ユニットの関数またはトークを呼び出す

２番目の特徴も重要です。誰かに貸すコードが SHIORI Event を受信しないといけないとして、借りるゴーストが同じSHIORI Event を使っていると困ったことになります。
そうならないように、main ユニット以外ではSHIORI Event を受けられないようにしています。

そうはいっても、選択肢 `\q[]` タグを使うような場合など、SHIORI Eventを受信しないと困る場合がありますが… その場合はmainユニットに展開すれば良いです。
```
unit myunit;
function OnMouseDoubleClick {
 //何かする
}

//mainユニットの変数に書き込む
unit.main.OnMouseDoubleClick = OnMouseDoubleClick;
```

このようにすれば、main ユニットのOnMouseDoubleClickに別ユニットの任意の変数を書き込むことができます。こうすると独自のイベント名なら問題ないかもしれませんが、OnMouseDoubleClick のようなよく使うイベントを勝手に書き換えられては使う側は困るかもしれません。

下記のように、Setup 関数を呼び出した場合だけmainユニットを上書きするなど、上書きするしないを使う側が制御できると良いかもしれません。  
また、この場合、使う側が上書きしたくないと考えるなら `unit.myunit.OnMouseDoubleClick` を別途適切なタイミングで呼び出してもらうことも選択肢になりそうです。
```
unit myunit;

function OnMouseDoubleClick {
 //何かする
}

function Setup {
  //mainユニットの変数に書き込む
  unit.main.OnMouseDoubleClick = OnMouseDoubleClick;
}
```

最後に、自作のユニット名には `system`, `std` は避けてください。  
これらは aosora 側の機能が配置されているので、それらとは競合しないようにしたほうがいいためです。

## use 指定によるユニット名省略
ほかのユニットの機能を呼び出すために毎回 unit.myunit.～ と書くのはちょっと面倒なので、省略できる手段があります。
use に続けてユニット名を書けば、unitキーワードを省略して直接 myunit からアクセスできます。
```
use myunit;

myunit.Setup();
```

useでは「ユニット」のほかに「ユニット内の何か」までを指定できるので、`myunit.Setup` と指定すれば Setup 関数をそれまでの `unit.myunit` を省略することができます。  
ただしuseが使える範囲は「ユニット内の何か」までで、「ユニット内の連想配列のある要素」といった指定はできません。
```
use myunit.Setup;

Setup();
```

アスタリスクを使えば指定ユニット内のすべての要素をそのまま呼び出せるようになります。
```
use myunit.*;

Setup();
```

省略すればするほど、記述の量を減らすことができますが、どのユニットの機能を呼び出しているか自分でよくわからなくなることは避けたほうがいいです。
よく使うものに絞って省略するようにするといいでしょう。

その他注意点
* use が使えるのはunit指定と同様にファイルの一番外側だけです。
  * use はそのファイルで全体に影響します。
* main ユニットで `use myunit.*;` などと記載した場合でも、SHIORI Eventによって myunit ユニットの関数が直接呼び出されるわけではありません。
  * そのファイル内の記述を簡略化するだけのためです。
* すべてのスクリプトで暗黙のうちに `use system.*;` 相当の指定が入っています。
  * Shiori.Reference[0] などで使う Shiori は、正確には system ユニットに属し unit.system.Shiori で呼び出せますが、これによってaosora0.1と同様に使用できます。
* すべてのスクリプトで暗黙のうちに `use (そのファイルのユニット名).*` 相当の指定が入っています。
  * 自分自身のユニットに対して unit.～ と長々と書く必要はないのはこのためです。
* use によって、ほかのユニットと関数の呼び出し名が被ってしまった場合、先に use されているほうが優先されます。
  * 順番によらずアスタリスクを使わない指定はアスタリスクを使った指定よりも優先度が高いです。
    * このあたりの優先ルールはわかりにくく、見直す可能性もあるので、名前が被る可能性のある運用は避けるようにしてください。
  * 同じ呼び出し名になるといっても、このようにどれかを選んで呼び出すので、「統合された上でその中からランダム」という呼び出し方にはなりません。

# 例外
じゅんびちゅう

# 追加の関数群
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

