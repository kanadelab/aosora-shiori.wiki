_This document has been translated from Japanese. Please check the [original document](07_09_TalkBuilder) if something seems incorrect or outdated, and submit an issue if needed._

----

# TalkBuilder

Controls the mechanism for assembling the return value of talk blocks.

## TalkBuilder.Current.AutoLineBreak
The string to insert at newlines. The default is `"\n"`.
```
TalkBuilder.Current.AutoLineBreak = "\n";
```

## TalkBuilder.Current.ScopeChangeLineBreak
The string to insert as line breaks when switching scopes.  
The default is `"\n\n[half]"`.
```
TalkBuilder.Current.ScopeChangeLineBreak = "\n\n[half]";
```

## TalkBuilder.Current.Head
(Experimental) Specifies the content to be added to the beginning of the talk block.  
This behavior is experimental and may change based on feedback.

## Default value
The contents of `TalkBuilder.Current` are reset to the default value each time an event is processed.  
The default value can be changed by overwriting it with `TalkBuilder.Default.*`