## Requirements
* A Text Editor (Notepad, Notepad++, VSCode, etc...)
* An archiving/archive extracting program (7zip, winrar, WinZip, etc...)

## Folder Structure
When creating your XML file, it must be nested at the path:

`[mod folder]/DreamProjects/skse/plugins/FISS/idrinth_dream_framework/(YourModName)`

In order to create this path, navigate to your **mods** folder and follow the steps below:

* create a new folder named "DreamProjects"
* create a folder inside that folder called "skse"
* create a folder inside that folder called "plugins"
* create a folder inside that folder called "FISS"
* create a folder inside that folder called "idrinth_dream_framework"
* create a folder inside that folder with the name of your mod, here "IdrinthsExampleDreams"

## Create Your Dream
1. Open your text editor
1. Write the following code ﻿`<fiss><Header><Version>1.2</Version><ModName></ModName></Header><Data><text></text></Data></fiss>`
1. Enter your mod name between ***<ModName>*** and ***</ModName>*** and make sure it has no linebreaks, greater-than or smaller-than characters
1. Enter your dream's text between <text> and </text> and make sure it has no linebreaks, smaller than or greater than characters
1. Save the file as "IdrinthsExampleDreams001.xml" in the folder you created above, here "DreamProjects/skse/plugins/FISS/idrinth_dream_framework/IdrinthsExampleDreams"

## Create an uploadable package(7zip)

1. Right-click the folder "skse" in "DreamProjects"
1. Choose "add to archive"
1. pick *7z* in archive format
1. Give the archive the Mod's name, so in our example, "IdrinthsExampleDreams.7z"
1. wait for it to process
1. Mod has been created