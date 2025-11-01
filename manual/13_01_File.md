# unit.std.File
ファイルシステムアクセスの機能です。  
セキュリティの観点からSecurityLevelがLocalではないSHIORIリクエストではすべて失敗します。  
パスは空文字ではない文字列を入力して下さい。そうでない場合は例外をスローします。

```
local str1 = File.ReadAllText("test.txt");
local str2 = File.ReadAllText("test.txt", "Shift_JIS");
```
File.ReadAllText() はテキストファイルを読み込んでその内容を文字列で返します。失敗するとnullが返ります。  
読み込むファイルがUTF-8ではない場合は文字コードの指定が必要です。（現状Shift_JISのみ）

```
File.WriteAllText("test.txt", "てすと");
File.WriteAllText("test.txt", "てすと", "Shift_JIS");
```
File.WriteAllText() はテキストファイルを書き込む関数です。成否がtrue/falseで返ります。  
同名のファイルは上書きするので注意してください。  
Shift_JIS で書き込みたい場合は文字コードを指定します。

```
File.Move("test.txt", "test2.txt");
File.Copy("test.txt", "test2.txt");
```
File.Move(), File.Copy() はファイルを移動/リネームまたはコピーする関数です。移動元、移動先の順で書きます。成否がtrue/falseで返ります。  
移動先ではファイルを上書きするので注意してください。

```
File.Exists("test.txt");  // 存在するか
File.IsFile("test.txt");  // ファイルか
File.IsDirectory("test.txt"); // フォルダか
```
これらの関数は指定したパスがフォルダ(ディレクトリ)もしくはファイルか、そもそも存在するかをtrue/falseで返します。

```
File.CreateDirectory("test/test");
```
File.CreateDirectory() はフォルダを作ります。成否がtrue/falseで返ります。  
指定したフォルダに親フォルダがない場合は、親フォルダも自動的につくります。
