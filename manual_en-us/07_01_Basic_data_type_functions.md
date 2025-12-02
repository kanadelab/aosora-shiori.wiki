_This document has been translated from Japanese. Please check the [original document](07_01_基本的なデータ型の機能) if something seems incorrect or outdated, and submit an issue if needed._

----

# Basic data type functions
This section introduces functions that can be called as members of basic data types such as numbers, strings, associative arrays, and linear arrays.

## Number type

Number types have functions that can be called as members.
```
local val = 10.3;
 
local r = val.Round();  //Round to the nearest whole number
local f = val.Floor();  //Round down to the nearest whole number
local c = val.Ceil();   //Round up to the nearest whole number

//If you enclose it in parenthesis, you can call it without making it a variable (without parenthesis, it is an error because it is confused with a decimal point).
local a = (65).ToAscii(); // "A" -> Converts values from 1-127 to ASCII characters. For example, to retrieve the byte-1 value (0x01).
```
### String type

Strings have functions that can be called as members. Where an index is specified, it should be specified in characters, not bytes.
```
local a = "12345,6,789";
 
local st = a.StartsWith("123"); // true -> Whether the string begins with "123"
local en = a.EndsWith("789"); // true -> Whether the string ends with "789"
local ct = a.Contains("34"); // true -> Whether it is included in the string
local sp1 = a.Split(","); // ["12345", "6", "789"] -> Split by ","
local sp2 = a.Split(",", 2);  // ["12345", "6,789"] -> Split by ",", maximum of 2 pieces
local idx = a.IndexOf("3"); // 2 -> Get the index of "3"
local su1 = a.Substring(idx, 0); // "345,6,789" -> Extract specified bytes from a given number of bytes
local su2 = a.Substring(idx); // "345,6,789" -> Number of characters in SubString() is optional
local re = a.Replace("12345", "A"); // "A,6,789" -> String substitution
local ta = a.AddTalk("\0AAAA"); // -> Combine with "Talk join rules" (see talk block)
local len = a.length; // -> Get the string length

local text = "abcDEF";
local up = text.ToUpper(); // "ABCDEF" -> Convert one-byte alphabet characters to uppercase
local lw = text.ToLower(); // "abcdef" -> Convert one-byte alphabet characters to lowercase
```
### Associative arrays

If a key matching these exists within the associative array, access to the corresponding associative array functions below takes priority.  

For example, if the associative array contains a key named "length", calling items.length will retrieve the number of elements rather than getting the contents of "length".  
Using `Get()` allows you to retrieve the actual content associated with a key, even if the name overlaps. For instance, if a key named `length` exists, `Get()` will return the content within `length` rather than the length itself. It is advised to use `Get()` when the key's content is unknown, such as when storing values input by the user.

When writing, you can write to any key, but `Set()` is provided as a counterpart to `Get()`.
```
local items = {key: "value"};
local len = items.length;  //Number of elements
items.Clear(); //Remove all
items.Remove("key"); //Delete by key
items.Add("key2", "value2"); //Add (ignored if duplicate)
items.Contains("key2"); // Check for existence
items.Get("key2"); // Get contents
items.Set("key2", 500); //Set contents
local keys = items.Keys(); // Get a linear array of the keys
```
### Linear arrays
```
local items = [1,2,3];
items.Add(4); // Add an element at the end
items.AddRange([5,6,7]); //Add multiple array elements to the end
items.Insert(1, 1.5); // Add an element at position items[1] and shift the rest back
items.Remove(2); // Delete an element (close the gap)
items.Clear(); // Remove all
local len = items.length; //Number of elements
```
### All data types

These functions are common to all data types.
While some programming languages prohibit referencing `null` because it contains no value, in Aosora, `null` also has these functions.

If an associative array contains a key matching these, access to the following functions takes priority.
```
local num = 1234;
local str = "456";
 
local a = num.ToString(); // Convert to string
local b = str.ToNumber(); // Convert to number
local c = str.ToBoolean(); // Convert to boolean
 
// The following are determined based on what the current type is, not on whether conversion is possible
local d = str.IsString(); // Is it a string?
local e = str.IsBoolean(); // Is it a boolean?
local f = num.IsNumber(); // Is it a number?
local g = num.IsObject(); // Is it an object?
local h = num.IsNan();  // Is it NaN? (always false if not a number type)
local i = num.IsNull(); // Is it null?
local j = num.InstanceOf(Map); // Is it an associative array?
```