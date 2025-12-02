_This document has been translated from Japanese. Please check the [original document](03_スクリプトの書き方) if something seems incorrect or outdated, and submit an issue if needed._

----

# How to write a script
The script allows you to write both programming language-style function notation and traditional talk notation in the same file.  
For this reason, there are separate function blocks starting with "function", and talk blocks starting with "talk", with each notation used within its respective block.

Roughly speaking... 
```
talk TalkName {
    Dialogue here
}

function FunctionName {
    Processing here
}  
```
... it looks like this.

To be more specific, it looks like this.
* In talk blocks you can write the exact words you want the character to say.
* In function blocks, you can write processing.
  * In function blocks, a semicolon must be placed at the end of statements, with a few exceptions.
* In either case, when a SHIORI Event occurs, any block with a matching name will be called and the result will be returned to the baseware. 
```
talk OnMouseDoubleClick {
    \s[0]I got poked.
    Don't poke me.
}

function OnBoot {
    local colors = ["red", "blue", "green"];
    local lucky = Random.Select(colors);
    return "\0\s[0]Hello!\nToday's lucky color is {lucky}!";
}
```

For a detailed explanation of each, please see their respective chapters.