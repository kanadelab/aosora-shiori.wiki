# Save
セーブデータのオブジェクトです。Save.Data に任意の内容を書き込むと保存できます。セーブデータは savedata.asv に保存されます。このファイルはネットワーク更新から外したほうがいいでしょう。

セーブデータ読み込み前に OnAosoraDefaultSaveData という内部イベントが発生するので、そのときにデフォルトセーブデータを Save.Data に書き込んでおくとセーブデータを読み込んだときに、上書きしてくれます。

いまのところ、Saveが蒼空で唯一保存される情報を管理するオブジェクトなので、ベースウェア側が保存しない情報はここで保存するようにします。
```
function OnAosoraDefaultSaveData {
  Save.Data.UserName = "お兄ちゃん";
}
 
talk OnBoot {
  おはよう！ {Save.Data.UserName}！
}
```
数値、true, false、null、文字列、連想配列、線形配列がセーブできますが、その他のオブジェクト類（関数や組み込みのオブジェクト）は保存できず、保存時にSave.Dataに格納されていても無視されます。
