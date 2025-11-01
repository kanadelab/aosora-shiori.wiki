# unit.std.JsonSerializer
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