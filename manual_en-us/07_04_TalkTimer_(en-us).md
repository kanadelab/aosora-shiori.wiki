_This document has been translated from Japanese. Please check the [original document](07_04_TalkTimer) if something seems incorrect or outdated, and submit an issue if needed._

----

# TalkTimer

A timer for triggering talks. It is used to activate petting responses and random dialogues that are not directly defined as SHIORI Events.
```
// Event executed after loading saved data
// It is recommended to set TalkTimer at this time unless there is a specific reason not to
function OnAosoraLoad {
  TalkTimer.RandomTalk = RandomTalk;
  TalkTimer.KeyRandomTalkIntervalSeconds = 120;

  TalkTimer.NadenadeTalk = OnNadenade;
}
 
talk RandomTalk {
  Random dialogue.
}
 
talk OnNadenade {
  I was petted.
}
```

## TalkTimer.RandomTalk
Function to call random dialogue.

## TalkTimer.KeyRandomTalkIntervalSeconds

Random dialogue interval in seconds.  
If 0 is specified, there is no random dialogue.

## TalkTimer.RandomTalkElapsedSeconds

Seconds elapsed since the last random dialogue.  
If this exceeds KeyRandomTalkIntervalSeconds, a random dialogue is generated.

It can be reset to 0 at any time, such as when updating KeyRandomTalkIntervalSeconds  

## TalkTimer.NadenadeTalk
Function to call petting responses.

## TalkTimer.NadenadeMoveThreshold

When OnMouseMove events occur repeatedly for the same collision, and the number of such events exceeds this value, a petting response will occur.  

In other words, the sensitivity level of being petted. The default is 50.  

When OnMouseLeave, OnMouseHover, or OnMouseMove for another collision occurs, it starts counting again from 0.    

## TalkTimer.NadenadeActiveCollision

The collision identifier for the collision that triggers the petting response.

It is not recommended to write values to it.

## TalkTimer.NadenadeMoveCount  

Number of occurrences of OnMouseMove to be compared against NadenadeMoveThreshold.

It is not recommended to write values to it.

## TalkTimer.RandomTalkQueue
This is an array. If it contains elements when RandomTalk is called, the first element will be removed and called instead of RandomTalk.  
This is used when you want to reserve the next and subsequent talks.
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
Invokes random talk and returns the result.  
Just like when random talk occurs due to the timer, if there is a RandomTalkQueue it will be used and the random talk timer will be reset.  
This is used when you want to do random talk from a menu, etc., the same way as a random talk that occurs over time.