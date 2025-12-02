_This document has been translated from Japanese. Please check the [original document](09_蒼空の起動終了処理) if something seems incorrect or outdated, and submit an issue if needed._

----

# Aosora startup and shutdown procedure
This is an explanation of the behavior for when the ghost starts up and is loaded, and when it shuts down and the SHIORI is unloaded.

## Startup process
Aosora first loads ghost.asproj to collect the list of script files and configuration information.  
Next, if debug.asproj is available, it is regarded as a continuation of ghost.asproj and loaded in the same way.

If the script loads without error, the event OnAosoraDefaultSaveData is raised internally. At this time the default save data can be written to "Save.Data".

Next, the saved data is read from savedata.asv and overwrites "Save.Data".  
The event OnAosoraLoad is raised internally after loading saved data. It is recommended that the initial configuration of Aosora be done at this time.

If an error occurs during loading, no save data is loaded. The error will be reported to the baseware and an error message will be displayed by the ghost.

## Shutdown process
When Aosora is unloaded, the event `OnAosoraUnload` is now raised just before the save data is saved.  
This is useful for performing processing when exiting.  

However, be cautious about structures where variables are stored elsewhere and then save into `Save.Data` within `OnAosoraUnload`.  
If an error occurs here, the ghost will terminate immediately. This means `OnAosoraUnload` processing may end prematurely while writing save data, potentially leaving the data in an incomplete state unintentionally.
It is more reliable to frequently update `Save.Data` when necessary while the ghost is running.