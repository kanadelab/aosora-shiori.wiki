_This document has been translated from Japanese. Please check the [original document](13_01_File) if something seems incorrect or outdated, and submit an issue if needed._

----

# unit.std.File
This is a file system access function.  
For security reasons, all SHIORI requests where the SecurityLevel is not "Local" will fail.  
Please enter a non-empty string for the path. Otherwise, an exception will be thrown.

```
local str1 = File.ReadAllText("test.txt");
local str2 = File.ReadAllText("test.txt", "Shift_JIS");
File.ReadAllText() reads a text file and returns its contents as a string. If it fails, it returns null.  
If the file being read is not UTF-8, you must specify the character encoding. (Currently, only Shift_JIS is supported.)

```
File.WriteAllText("test.txt", "Test");
File.WriteAllText("test.txt", "Test", "Shift_JIS");
```
File.WriteAllText() is a function that writes a text file. It returns true/false to indicate success or failure.  
Please note that files with the same name will be overwritten.  
To write in Shift_JIS, specify the character encoding.
```
File.Move("test.txt", "test2.txt");
File.Copy("test.txt", "test2.txt");
```
File.Move() and File.Copy() are functions that move, rename, or copy files. Write the source and destination in that order. A true/false will be returned to indicate success or failure.  
Please note that the file at the destination will be overwritten.

```
File.Exists("test.txt");  // Does it exist?
File.IsFile("test.txt");  // Is it a file?
File.IsDirectory("test.txt"); // Is it a folder?
```
These functions return true/false to indicate whether the specified path is a folder (directory) or file, and whether it exists at all.

```
File.CreateDirectory("test/test");
```
File.CreateDirectory() creates a folder. It returns true/false to indicate success or failure.  
If the sepcified folder does not have a parent folder, the parent folder will be created automatically.
