# Shiori
SHIORI EventのReference情報にアクセスするためのオブジェクトです。  
代表的な使い方として、`Shiori.Reference[0]` で イベントのReference0 をもってこれます。

## Shiori.Reference
SHIORI Event の Reference 値が線形配列として格納されています。
```
local r = Shiori.Reference[0];
```

## Shiori.Headers
SHIORI Event の汎用的なヘッダ情報が連想配列で格納されています。

## Shiori.SaoriValues
線形配列が格納されています。  
SAORI として蒼空が使用されている場合に、呼び出し側のSHIORIにValuesとして内容を返します。

## Shiori.ResponseReference
線形配列が格納されています。  
ここに任意の要素を設定することで、SHIORI Event の Responnse に Reference 値を返すことができます。

ゴースト間コミュニケートの仕様で、Reference0 に宛先のゴースト名を設定することで同時に起動しているほかのゴーストに話しかけられます。

線形配列で最初は空なので、最初に書き込むときは 
```
Shiori.ResponseReference[0] = "ghost";
```
ではなく
```
Shiori.ResponseReference.Add("ghost");
```
などとする必要があります。

## ステータス情報
SHIORI Event の Status ヘッダに存在するステータスをキーとして、trueが入っています。  
たとえばトーク中かどうかの分岐には次のように使えます:
```
if(Shiori.talking){
    //処理
}
```