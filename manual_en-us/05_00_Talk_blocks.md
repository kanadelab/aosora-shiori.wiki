_This document has been translated from Japanese. Please check the [original document](05_00_トークブロック) if something seems incorrect or outdated, and submit an issue if needed._

----

# Talk blocks
Talk blocks are a syntax structure suitable for writing dialogue content.  
Since talk blocks use different syntax from function blocks, they must be considered separately.

When writing a startup talk, if using a function, it would be written like this:
```
function OnBoot {
    return "\0\s[0]Hello!";
}
```

When trying to return a string in most programming languages, it usually looks like this. But it's a little difficult to use in ghost development, so we've created a dedicated syntax better suited for writing talks.

It's inspired by the SHIORI called Satori, so those who are familiar with Satori may find it easy to use. 

```
talk OnBoot {
    \s[0]Hello!
}
```

* Start with `talk` and write names and such the same way as functions.
  * Like functions, you can use arguments and call conditions.
* There are also syntax elements specific to talk blocks, which will be introduced in the following pages.