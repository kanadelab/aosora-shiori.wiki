# Aosora as SAORI

蒼空をSAORIとしてロードできるようにしました。  

その場合、リクエストの最初の引数がSHIORI EventのID、それ以降の引数が SHIORI の Reference として蒼空に渡されます。尚、Aosora側の使用上、最初の引数にピリオドが含まれる場合は呼び出し時にアットマークに変換されます。

戻り値は関数の戻り値をSAORIの戻り値にします。「Shiori.SaoriValues」の線形配列に値をセットすることでValueを返すこともできます。

## 里々の場合

aosora.dll を aosora という名前で satori_conf.txt で読み込むように指定し、main.as を ghost.asproj で読み込むようにしている場合です。
```dic_main.txt(里々)
：（１）はろー、蒼空！
（aosora,AosoraTest,里々）（Ｓ０）
 ```

```main.as(蒼空)
function AosoraTest() {
  Shiori.SaoriValues = ["こんにちは！"];
  return "\s[1]はろー、{Shiori.Reference[0]}！";
}
```

## エラーハンドリング

下記２つのイベントを呼び出したときは、蒼空側で処理をして、エラーの情報を返します。

* HasLoadError
  * SAORI読み込み時にエラーが発生した場合に1, そうでなければ0が帰ります。
  * スクリプトのパースエラーや、起動イベントでエラーが発生した場合に起動失敗扱いになり、通常のイベントの呼び出しができなくなります。

* GetLastError
  * GetError, HasLoadError 以外で、最後に呼び出したときに発生したエラー情報を返します。
  * エラーがなければ0、エラーがあればエラーの数を返します。通常エラー情報は1つですが、スクリプトパースエラーの場合は複数返ります。
  * GetLastErrorが0ではない場合で、HasLoadErrorが1なら読み込みエラー、HasLoadErrorが0なら実行時のエラーといえます。

## その他
作者は SHIORI as SAORI は使ったことがないので、間違いとかあったら教えて下さい。