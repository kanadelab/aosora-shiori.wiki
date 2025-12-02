_This document has been translated from Japanese. Please check the [original document](11_Aosora_as_SAORI) if something seems incorrect or outdated, and submit an issue if needed._

----

# Aosora as SAORI

Aosora can be loaded as SAORI.  

In this case, the first argument of the request is the ID of the SHIORI Event, and subsequent arguments are passed to Aosora as SHIORI References. Note that if the first argument contains a period, it will be converted to an at symbol @ when the request is made.

The return value of the function will be the return value of the SAORI. You can also return a value by setting the value in the linear array "Shiori.SaoriValues".

## In the case of Satori

This is the setup when aosora.dll is specified to be loaded with the name aosora in satori_conf.txt, and main.as is specified to be loaded in ghost.asproj
```dic_main.txt(Satori)
：（１）Hello, Aorora!
（aosora,AosoraTest,里々）（Ｓ０）
 ```

```main.as(Aosora)
function AosoraTest() {
  Shiori.SaoriValues = ["Greetings!"];
  return "\s[1]Hello, {Shiori.Reference[0]}!";
}
```

## Error handling

When the following two events are called, they are processed on the Aosora side and return error information.

* HasLoadError
  * Returns 1 if an error occurs when reading SAORI, returns 0 otherwise.
  * If there is a script parsing error or an error occurs during a startup event, it will be treated as a startup failure and normal event invocation will not be possible.

* GetLastError
  * Returns the error information that occurred during the last call, excluding GetError and HasLoadError.
  * Returns 0 if there are no errors, or the number of errors if there are errors. Usually, there is only one error, but if there is a script parse error, multiple errors are returned.
  * If GetLastError is not 0 and HasLoadError is 1, it is a read error, and if HasLoadError is 0, it is a runtime error.

## Other
I have never used SHIORI as SAORI, so please let me know if there are any mistakes.