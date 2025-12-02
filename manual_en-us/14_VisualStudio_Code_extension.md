_This document has been translated from Japanese. Please check the [original document](14_VisualStudio_Code拡張) if something seems incorrect or outdated, and submit an issue if needed._

----

# VisualStudio Code extension
I have also released an extension for VisualStudio Code (vscode). Please check it out.    
Download "vscode-extension.vsix" from the release, click "..." at the top of the "Extensions" sidebar in vscode, and install it using "Install from VSIX".  
For now, it is not yet available on vscode's marketplace, but it may be soon.

What it can do:
* Syntax highlighting (color coding)
* Error detection in the editor
* Send talks to ghosts
* Debugging
  * With the ghost folder open in vscode, press F5 on the edit screen of the .as file, and select Aosora Debugger to start it.

## About versions
As a general rule, please use the same version of the vscode extension and aosora.dll.  
The vscode extension has an equivalent aosora.dll built in, which is used for some functions. This is to match the behavior.  

The language specifications have solidified to a certain extent, so it should work even if the versions differ slightly. But if it doesn't work, try matching the versions.

## Syntax highlighting
Aosora keywords are color-coded for easy viewing. 
No special settings are required.

## Error detection in the editor
Syntax errors in aosora can be checked in vscode without starting the ghost.  
Errors are indicated with red wavy lines.

If Aosora finds an error in a file, file analysis cannot continue past that point, so only the first error per file will be displayed.  
Therefore, it is more efficient to correct errors on the spot when they appear.

Note that only syntax errors can be handled, and runtime errors are not known until execution. Just because there are no errors shown here does not mean that running the ghost will not cause errors.

## Send talks to ghosts
If a function or talk is defined at the file scope, "Send to Ghost" will be displayed.  
You can click to send a talk.  

It will also appear in the right click menu.

It is run with no arguments and the result is sent to the ghost.  
The mechanism is the same as "Satorite" in Satori.


## Debugging
You can debug Aosora scripts in vscode.  
vscode has many features, so I'll skip the details...

* With the ghost's folder open in vscode's explorer view
* Without SSP running
* In the .as file editing window

Press F5 and select "Aosora Debugger" from the list that appears to launch the ghost.
Clicking to the left of a line number in the .as file will place a red "breakpoint". When processing reaches that point, it will pause the processing there, allowing you to inspect the internal state.  
(If paused, press F5 to resume.)

If the ghost is not placed in SSP's default ghost folder, or if aosora.dll is not placed directly under ghost/master, you will need to specify the location of SSP in the asproj file.