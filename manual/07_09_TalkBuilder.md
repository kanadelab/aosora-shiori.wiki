# TalkBuilder

talkブロックの戻り値を組み立てる仕組みを制御します。
```
//改行時に挿入する文字列。デフォルトは \n
TalkBuilder.Current.AutoLineBreak = "\n";
 
//スコープ切替時の改行として挿入する文字列。デフォルトは \n\n[half]
TalkBuilder.Current.ScopeChangeLineBreak = "\n\n[half]";
 
//TalkBuilder.Current の中身はイベント処理ごとにデフォルト値にリセットされます。
//デフォルト値自体は、 TalkBuilder.Default.～　を書き換えることで変更できます。