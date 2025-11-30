# TalkBuilder

talkブロックの戻り値を組み立てる仕組みを制御します。

## TalkBuilder.Current.AutoLineBreak
改行時に挿入する文字列。デフォルトは `"\n"` が設定されています。
```
TalkBuilder.Current.AutoLineBreak = "\n";
```

## TalkBuilder.Current.ScopeChangeLineBreak
スコープ切替時の改行として挿入する文字列。  
デフォルトは `"\n\n[half]"` が設定されています。
```
TalkBuilder.Current.ScopeChangeLineBreak = "\n\n[half]";
```

## TalkBuilder.Current.Head
(試験的) talk ブロックの先頭につける内容を指定します。  
この挙動は試験的のため、頂いたご意見によって変更する可能性があります。

## デフォルト値
`TalkBuilder.Current` の中身はイベント処理ごとにデフォルト値にリセットされます。  
`TalkBuilder.Default.～` で同じ値を書き換えることで、デフォルト値を変更できます。