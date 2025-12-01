# VisualStudio Code extension
I have also released an extension for VisualStudio Code (vscode). Please check it out.    
Download "vscode-extension.vsix" from the release, click "..." at the top of the "Extensions" sidebar in vscode, and install it using "Install from VSIX".  
For now, it is not yet available on vscode's marketplace, but it may be soon.

What it can do.
* Syntax highlighting (color coding)
* Error detection in the editor
* Send talks to ghosts
* Debugging
  * With the ghost folder open in vscode, press F5 on the edit screen of the .as file, and select Aosora Debugger to start it.

## About versions
As a general rule, please use the same version of the vscode extension and aosora.dll.  
The vscode extension has an equivalent aosora.dll built in, which is used for some functions. This is to match the behavior.  

ある程度言語仕様がかたまってきているので多少バージョンが違っても動くと思いますが、うまくいかない場合はバージョンをあわせてみてください。
//TODO above is new

## Syntax highlighting
Aosora keywords are color-coded for easy viewing. 
No special settings are required.

## Error detection in the editor
Syntax errors in aosora can be checked in vscode without starting the ghost.  
Errors are indicated with red wavy lines.

If Aosora finds an error in a file, file analysis cannot continue past that point, so only the first error per file will be displayed.  
Therefore, it is more efficient to correct errors on the spot when they appear.

Note that only syntax errors can be handled, and runtime errors are not known until execution. Just because there are no errors shown here does not mean that running the ghost will not cause errors.

## Send talks to ghosts
If a function or talk is defined at the file scope, "Send to Ghost" will be displayed.  
You can click to send a talk.  

It will also appear in the right click menu.

It is run with no arguments and the result is sent to the ghost.  
The mechanism is the same as "Satorite" in Satori.


## Debugging
vscodeで蒼空のスクリプトをデバッグできます。  
vscodeの機能はいろいろあるので詳しくは割愛しますが…

* vscodeのエクスプローラービューでゴーストのフォルダが開かれている状態
* SSPを起動してない状態
* asファイルの編集画面

で F5 を押し、出てきたリストで「Aosora Debugger」を選択するとゴーストを起動できます。
asファイルの行番号の左をクリックすると赤い「ブレークポイント」を置けて、そこに処理が来るとその時点で処理を一旦停止して内部の状態を確認することができます。  
（一時停止中、F5で再開）

デフォルトのSSPのゴーストフォルダに入れてない場合や、ghost/master直下にaosora.dll を入れてない場合や、asproj側でSSPの場所を指定する必要があります。
//TODO this section looks like it got overhauled...