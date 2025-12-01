# Dealing with errors

First, if an error description appears on the ghost, try to correct it there; only one error can occur per file at a time, and analysis stops when an error occurs, so you will have to fix them one by one and check if it can be started.

蒼空は、スクリプトがすべて解釈できるかチェックしてから起動するので、呼び出されていないトークなどでエラーが起きることもあります。事前にできるだけ問題点を洗い出しておくことをよしとする考え方です。

ただ、あんまり細かくテストしているわけではないので

* It's correct, but gives an error
* There's an error, but it loaded anyway, and as a result something else goes wrong
* The error is incorrect
* A different error from the one that is expected appears

I think these things will happen too. In that case, please contact me.

自分で調べてみるときには、vscodeの拡張機能によるデバッグが有効かもしれません。

## If SSP crashes

SSPがクラッシュした場合、原因は蒼空側にあると思って大丈夫です。スクリプトの記述に問題がある場合も一応クラッシュだけはしないようにするつもりなので、蒼空側で落ちないようにしたいところだと思ってください。

## Strange behavior, difficult to use

普通にゴーストのトークを書いてるはずなのに、おかしな記法でなんとかしないといけないとか、仕様的におかしいのではといった点にお気付きの場合は、ぜひお知らせください。

また、御存知の通り発展途上のSHIORIなので、ちゃんと対応できていない箇所も多々あります。お困りなものなどあればご相談ください。

//TODO I want to check about half of this...