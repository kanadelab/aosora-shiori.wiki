# 基本データ型の機能
数値や文字列、連想配列・線形配列などの基礎的なデータ型のメンバとして呼び出せる機能を紹介します。

## 数値型

数値型にはメンバとして呼び出せる機能があります。
```
local val = 10.3;
 
local r = val.Round();  //小数部の四捨五入
local f = val.Floor();  //小数部の切り捨て
local c = val.Ceil();   //小数部の切り上げ

//カッコで囲めば変数化しなくても呼び出し可能(カッコをつけないと小数点と混同する為エラー)
local a = (65).ToAscii(); // "A" -> 1~127 の値をASCII文字に変換。バイト値1の取出などに。
```
### 文字列

文字列にはメンバとして呼び出せる機能があります。インデックスを指定させる箇所では、バイト数ではなく文字数で指定します。
```
local a = "12345,6,789";
 
local st = a.StartsWith("123"); // true -> "123" から始まる文字列かどうか
local en = a.EndsWith("789"); // true -> "789" で終わる文字列かどうか
local ct = a.Contains("34"); // true -> 文字列に含むかどうか
local sp1 = a.Split(","); // ["12345", "6", "789"] -> "," で分割
local sp2 = a.Split(",", 2);  // ["12345", "6,789"] -> "," で分割 最大２個
local idx = a.IndexOf("3"); // 2 -> "3" のインデックスを取得
local su1 = a.Substring(idx, 0); // "345,6,789" -> 指定バイト数から指定バイト切り出し
local su2 = a.Substring(idx); // "345,6,789" -> Substring() 文字数省略可
local re = a.Replace("12345", "あ"); // "あ,6,789" -> 文字列置換
local ta = a.AddTalk("\0ああああ"); // -> 「トーク結合ルール」による結合(トークブロックを参照)
local len = a.length; // -> 文字列の長さを取得

local text = "abcDEF";
local up = text.ToUpper(); // "ABCDEF" -> 半角英字を大文字に変換
local lw = text.ToLower(); // "abcdef" -> 半角英字を小文字に変換
```
### 連想配列

連想配列の中に、これらと一致するキーが存在している場合、下記の連想配列側の機能へのアクセスが優先されます。  

たとえば連想配列にすでに "length" というキーがある場合に items.length と呼び出すと "length" の中身ではなく要素数を取得します。  
`Get()`を使うことで、たとえば`length`というキーがある場合でも長さではなく`length`に対応する中身の情報を得ることができます。ユーザーが入力した値をキーにする場合など、どのような内容が来るかわからない場合は`Get()`で取得するようにするといいでしょう。

書き込み時はキーがなんであっても書き込めますが、`Get()` と対になる形で`Set()`を用意しています。
```
local items = {key: "value"};
local len = items.length;  //要素数
items.Clear(); //全削除
items.Remove("key"); //キー指定で削除
items.Add("key2", "value2"); //追加（重複の場合は無視）
items.Contains("key2"); // 存在判定
items.Get("key2"); // 内容の取得
items.Set("key2", 500); //内容の設定
local keys = items.Keys(); // キーだけを取り出した線形配列を取得
```
### 線形配列
```
local items = [1,2,3];
items.Add(4); // 要素の末尾追加
items.AddRange([5,6,7]); //配列要素をまとめて末尾に追加
items.Insert(1, 1.5); // items[1] の位置に要素を追加して残りを後ろにずらす
items.Remove(2); // 要素の削除（間をつめる）
items.Clear(); // 全削除
local len = items.length; //要素数
```
### すべてのデータ型

すべてのデータ型に共通して存在する機能。
`null`には内容がないため中身を参照してはいけないというルールのプログラミング言語もありますが、蒼空では`null`にもこれらの機能が存在しています。

連想配列の中に、これらと一致するキーが存在している場合、下記の機能へのアクセスが優先されます。  
```
local num = 1234;
local str = "456";
 
local a = num.ToString(); // 文字列に変換
local b = str.ToNumber(); // 数値に変換
local c = str.ToBoolean(); // 真偽値に変換
 
// 判定系は、変換が可能かどうかではなく、現在の型が何かで判断します
local d = str.IsString(); // 文字列かどうか
local e = str.IsBoolean(); // 真偽値かどうか
local f = num.IsNumber(); // 数値かどうか
local g = num.IsObject(); // オブジェクトかどうか
local h = num.IsNan();  // NaNかどうか(数値型でないなら常にfalse)
local i = num.IsNull(); // nullかどうか
local j = num.InstanceOf(Map); // 連想配列かどうか
```