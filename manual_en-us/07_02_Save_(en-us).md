_This document has been translated from Japanese. Please check the [original document](07_02_Save) if something seems incorrect or outdated, and submit an issue if needed._

----

# Save
This is an object for saved data. You can save any content you want by writing it to "Save.Data". Saved data is stored in savedata.asv. It is recommended to exclude this file from network updates.

An internal event called OnAosoraDefaultSaveData occurs before the save data is loaded, so if the default save data is written to Save.Data at that time, it will be overwritten when the save data is loaded.

For now, Save is the only object that manages information to be saved in Aosora, so information that is not saved on the baseware side should be saved here.
```
function OnAosoraDefaultSaveData {
  Save.Data.UserName = "Big brother";
}
 
talk OnBoot {
  Hi! {Save.Data.UserName}!
}
```
You can save numbers, true, false, null, strings, associative arrays, and linear arrays. However, other objects (such as functions and built-in objects) cannot be saved and will be ignored even if stored in "Save.Data" during saving.
