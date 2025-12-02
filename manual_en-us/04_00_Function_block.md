_This document has been translated from Japanese. Please check the [original document](04_00_関数ブロック) if something seems incorrect or outdated, and submit an issue if needed._

----

# Function block

In a function block, a block is used to write program code like a typical script. In addition to the area inside of the function definition, areas outside of the definition are also treated as a function block.

```
// Out here is a function block

function OnBoot {
	// In here is also a function block
}

talk {
	In here is a talk block
}
```

## Comment
Comments are a notation that allows you to write any notes you like in a script. They can also be used to temporarily disable existing processing.

Comments can be written as line comments with // and range comments with /* */.  
You can probably think of them as similar to C# or JavaScript. They are function-block specific and cannot be used in talk blocks.

```

// Reaction when poked
function OnMouseDoubleClick {
	/* Make sure to set up the processing later */
	// return "";
}

```

