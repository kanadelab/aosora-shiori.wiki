# Random

ランダム選択の機能。いまのところ機能は少ないですが、必要に応じて足すことになるかと思います。
```
//線形配列からランダムで１つ取り出す
local word = Random.Select(["ういーっす", "うーっす", "おーす"]);

//２値間の自然数ランダム
local idx = Random.GetIndex(0, 10); // -> 0 ~ 9 の整数でランダム
 
//実数ランダム
local n = Random.GetNumber(); // 0.0 ~ 1.0 のランダム