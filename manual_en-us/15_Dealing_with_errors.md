_This document has been translated from Japanese. Please check the [original document](15_エラーへの対処) if something seems incorrect or outdated, and submit an issue if needed._

----

# Dealing with errors

First, if an error description appears on the ghost, try to correct it there; only one error can occur per file at a time, and analysis stops when an error occurs, so you will have to fix them one by one and check if it can be started.

Aosora checks whether all scripts can be interpreted before starting, so errors may occur in talks that haven't been called. The idea is to identify as many problems as possible in advance.0

However, it hasn't been tested thoroughly, so...

* It's correct, but gives an error
* There's an error, but it loaded anyway, and as a result something else goes wrong
* The error is incorrect
* A different error from the one that is expected appears

I think these things will happen too. In that case, please contact me.

When troubleshooting on your own, debugging using the vscode extension may be helpful.

## If SSP crashes

If SSP crashes, it is safe to assume that the cause is on Aosora's side. Even if there is a problem in the script, I intend to avoid crashes, so please think of it as something I want to prevent from Aosora's side.

## Strange behavior, difficult to use

If you notice any issues, such as having to use strange syntax when writing normal ghost dialogue, or feel that the specifications are flawed, please let me know.

Also, as you know, this SHIORI is still in development, so there are many areas where it doesn't handle things properly yet. Please contact me if you have any problems.

