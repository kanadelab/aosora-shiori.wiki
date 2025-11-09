# Debug

デバッグ関係の機能を使用することができます。  
プロジェクトファイル(ghost.asproj, debug.asproj)でデバッグ設定を有効にしないと機能しないものもあります。


## Debug.WriteLine()
```
//要デバッグ設定。ログファイルに内容を追記します。
//vscode拡張からデバッグしている場合はvscode上にも表示します。
Debug.WriteLine("log...");
```