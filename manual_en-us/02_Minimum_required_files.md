_This document has been translated from Japanese. Please check the [original document](02_最低限必要なファイル) if something seems incorrect or outdated, and submit an issue if needed._

----

# Minimum required files

These are the files and settings required to start Aosora.  
Please place these under ghost/master. In addition, prepare descript.txt for the ghost, as with other SHIORI systems.

## aosora.dll

This is the main SHIORI file.  
It serves the same purpose as files like satori.dll. After placing the dll, configure it to be used as the SHIORI in the ghost's descript.txt.

It is recommended that you download the latest version from the GitHub Release page.

## ghost.asproj

This is the configuration file for Aosora. Place it in the same folder as aosora.dll with this filename.  
Write relative paths to the script files to load, one per line, along with any other settings.

Example of loading main.as:  
```aosora:ghost.asproj
main.as
```

Please note that scripts not written here will not be loaded, even if the script files exist in ghost/master.  
If you update ghost.asproj via network update to change the files used, you can prevent scripts from being loaded into the ghost without deleting them using delete.txt on the baseware side.

When using the scripts in this document, write the name of any desired script file in ghost.asproj as shown below, then write the document's contents into that script file and start the ghost.

If a debug.asproj file exists for writing debug settings, it will also be loaded.  
For for information, please see "[[Project file settings|10_Project_file_settings]]".

## Script file
This file is where ghost processing and dialogue content is written. In other SHIORI implementations, it may be called a dictionary file.

The file extension does not matter as long as it is specified in ghost.asproj, but it is recommended to use the *.as format to allow editor extensions.  
The character encoding must be UTF-8.

Examples of what can be written in Aosora are introduced in each chapter.

Example description:
```aosora:main.as
talk OnBoot {
    \s[0]Hello!
}
```
If you write this, the ghost will speak when OnBoot occurs (at startup).