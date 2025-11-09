# Reflection

シンプルなリフレクション機構を提供しています。蒼空では変数名などのシンボル名や関数名ははっきり別物なので、里々のようにイベントのReferenceと文字列をつなげて「Headつつかれ」にジャンプさせることができませんが、Reflectionを使うと文字列ベースでデータをもってくることができるので、同じようなことができます。
```
local a = 0;

//同じ情報をもってくる
local b = a;
local c = Reflection.Get("a");

//同じ情報にセット
a = 20;
Reflection.Set("a", 20);

//里々のように
local col = "Head";
local func = Reflection.Get( col + "つつかれ");
return func();
```

## Reflection.Get()
名前で変数を取得します。

## Reflection.Set()
名前で変数に値を設定します。