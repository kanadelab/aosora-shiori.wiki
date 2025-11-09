# Random

ランダム選択の機能。いまのところ機能は少ないですが、必要に応じて足すことになるかと思います。

## Random.Select()
線形配列からランダムで１つ取り出します。
```
local word = Random.Select(["ういーっす", "うーっす", "おーす"]);
```

## Random.CreateSelector()
セレクタオブジェクトの作成。  
関数として呼び出せるオブジェクトが返り、呼び出すと渡した線形配列から１つランダムに返します。  

この関数で取得できるオブジェクトは `function Name {...}` や `talk Name {...}` 構文で関数を作成したときに作成されるものと同じで、重複回避を使って内部のオブジェクトを抽選するものです。
* 注意: この機能に要素として関数を入力した場合は、`function Name {...}` 構文で作成した場合と同じように、ランダムで選択されたあと関数呼び出しを行い、その結果を返します。 →[[OverloadedFunctionList|07_11_OverloadedFunctionList]]
* 引数なしで呼び出すと、空のセレクタオブジェクトを作成します。この方法は特殊な用途にむけたものです。
```
local selector = Random.CreateSelector(["ういーっす", "うーっす", "おーす"]);
local word = selector();
```
Random.CreateSelector() は使うたびにあたらしい重複判定をもったオブジェクトをつくるので、ランダム選択しようとするたびに Random.CreateSelector() を使うとうまく重複回避できません。ユニット変数や関数の外側のローカル変数として作って使うといいです。

## Random.GetIndex()
2値間の0以上の整数でランダムをとります。  
線形配列のインデックスをランダムに決めたい場合などにも使えます。
```
local idx = Random.GetIndex(0, 10); // -> 0 ~ 9 の整数でランダム
```
 
## Random.GetNumber()
実数によるランダム。  
0.0 ~ 1.0 のうちのランダムな小数点数をとります。
```
local n = Random.GetNumber(); // 0.0 ~ 1.0 のランダム
```