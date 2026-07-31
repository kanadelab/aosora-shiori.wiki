# TalkTimer

トーク起動用のタイマー。SHIORI Eventとして直接定義されてない なでられ反応とランダムトークを起動するために使います。
```
// セーブデータ読み込み後に実行されるイベント
// 特段理由がなければこのタイミングでTalkTimerを設定するのがおすすめ
function OnAosoraLoad {
  TalkTimer.RandomTalk = RandomTalk;
  TalkTimer.KeyRandomTalkIntervalSeconds = 120;

  TalkTimer.NadenadeTalk = OnNadenade;
}
 
talk RandomTalk {
  ランダムトークだよ。
}
 
talk OnNadenade {
  なでられたー。
}
```

## TalkTimer.RandomTalk
ランダムトークとして呼び出す関数を設定できます。

## TalkTimer.RandomTalkHandler
ランダムトークを発生させるときに呼び出す関数を設定できます。  
設定してないか null の場合は、TalkTimer.CallRandomTalk() を使用してランダムトークを発生させます。

これは通常設定する必要はありませんが、TalkTimer がランダムトークを発生させるタイミングで任意の処理を行いたいときに使うことができます。  
戻り値がランダムトークになるので、たとえば下記のように、何か任意の処理を行った後でランダムトークを行うといった処理ができます。
```
TalkTimer.RandomTalkHandler = function {

  // 何らかの処理....

  return TalkTimer.CallRandomTalk();
};
```
TalkTimer.CallRandomTalk() を使用せずに、任意の内容を喋らせることもできます。  
ただし、TalkTimer.CallRandomTalk() には TalkTimer.RandomTalkElapsedSeconds をリセットする作用もあるので、使用しない場合は自分でリセットしてください。そうしないと連続で RandomTalkHandler が呼び出されてしまいます。

## TalkTimer.KeyRandomTalkIntervalSeconds

ランダムトーク間隔秒。  
0を指定するとランダムトークなし。

## TalkTimer.RandomTalkElapsedSeconds

前回ランダムトークしてからの経過秒。  
これがKeyRandomTalkIntervalSeconds を超えるとランダムトークを発生させます。

KeyRandomTalkIntervalSeconds を更新するときなど、任意で0を設定してリセットするなども可能です。  

## TalkTimer.NadenadeTalk

なでられトークとして呼び出す関数。

## TalkTimer.NadenadeMoveThreshold

同じ触り反応に対して OnMouseMove イベントが発生し続けたとき、その回数がこの値を超えるとなでられトークが発生します。  

要するになでられの敏感度合い。デフォルトは50。  

OnMouseLeave, OnMouseHover, 他の判定のOnMouseMoveが来ると0から数え直します。  

## TalkTimer.NadenadeActiveCollision

なでられ反応を呼び出す判定中の判定識別子。

スクリプトから書き込むのは非推奨。

## TalkTimer.NadenadeMoveCount  

NadenadeMoveThreshold に対して比較する、OnMouseMoveの発生回数。

スクリプトから書き込むのは非推奨。

## TalkTimer.RandomTalkQueue
配列になっていて、要素がある場合はランダムトーク時、RandomTalkの代わりに最初の要素を取り除いて喋る。  
次以降のトークを予約したい場合に使う。
```
talk FirstTalk{
  %{ TalkTimer.RandomTalkQueue = [SecondTalk, ThirdTalk]; }
  1st talk
}

talk SecondTalk {
  2nd talk
}

talk ThirdTalk {
  3rd talk
}
```

## TalkTimer.CallRandomTalk()
ランダムトークを呼び出して結果を返します。  
タイマーによるトーク発生時と同じようにRandomTalkQueueがあれば使用し、ランダムトークタイマーをリセットします。  
メニューなどからランダムトークをさせるときに、時間経過で発生するランダムトークと同じことをしたい場合に使えます。
