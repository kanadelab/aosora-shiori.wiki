# OverloadedFunctionList
`function Name {...}` 構文や `talk Name {...}` 構文によって生成される特殊なオブジェクトで、グループ内の要素から重複回避ありでランダムに１つを選択する機能です。

Random.CreateSelector() でも作成できます。

関数として呼び出された場合、内部の要素を１つ選択して、それを関数呼び出しします。関数でなければそれを返します。

## length
要素数を取得します。
```
function FuncA {
    return 1;
}

function FuncA {
    return 2;
}

local num = FuncA.length;   // 2
```

## UseNoOverwrappedRandom()
アイテムを選択する手法に重複回避ありのランダムを使うように指定します。  
この設定はデフォルトで有効です。
```
function FuncA {
    return 1;
}

//重複回避
FuncA.UseNoOverwrappedRandom();
```

## UseOverwrappedRandom()
アイテムを選択する手法に重複回避なしのランダムを使うように指定します。  

## IsNoOverwrappedRandom()
重複回避ありのランダムを使っている場合にtrue、そうでない場合はfalseを返します。

## IsOverwrappedRandom()
重複回避なしのランダムを使っている場合にtrue、そうでない場合はfalseを返します。

## ShuffleOverwrap()
重複回避の状態をリセットし、抽選済みの要素が再度抽選されるようにします。  
これを使用しなくても、重複回避した結果要素が１つもなくなってしまった場合は自動的に重複回避をリセットしてランダム抽選を行っているので、任意でリセットしたいときにだけ使います。

## Clear()
内部の要素を全部消してからっぽにします。

## Add()
引数に指定した要素を追加します。
２つ目の引数に発生条件として関数を渡すこともできます。

## AddRange()
引数に線形配列を指定して、まとめて要素を追加します。  
２つ目の引数に発生条件として関数を渡すことができます。（発生条件は１つで、まとめて追加する要素にすべて設定されます）
* AddRangeの引数として使えるのは線形配列だけです。OverloadedFunctionList は使えません。
