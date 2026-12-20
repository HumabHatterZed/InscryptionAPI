# Environment Setup

To begin, we need to get some initial setup for the JSONLoader environment out of the way.
The sections on this page, shown under `IN THIS ARTICLE` on the right hand side of the screen, will focuse on how to set up JSONLoader's environment.
Why?
We want to reduce the frictions you may run into when working with JSONLoader before you run into them yourself.
If you already have the environment you will be using setup, than feel free to skip ahead to the next article.

## What Do I Need?

First off you will need a text editor program of some variety.
A basic notepad app can do the trick.
However, if you want an easy-to use program with some more oomph and support for JSON and CSV files, we recommend grabbing either [Visual Studio Code](https://code.visualstudio.com/download) or [Visual Studio Code Insiders](https://code.visualstudio.com/insiders).
There are also a plethora of other text editors that could work too, such as [Notepad++](https://notepad-plus-plus.org/downloads/), or [Atom](https://atom-editor.cc/).

Once you've got the given editor you want to use installed, proceed to the next section.

## File Explorer Setup for Windows

If you're not a `Windows` user, skip this section.
Otherwise, follow closely as we want to ensure that the file extensions of the files you're making are correct.
The following steps will help you to enable File Explorer to show extensions of your files.

1. First things first, you'll want to open your File Explorer.
You can do this by pressing the `Windows` key, than searching for `File Explorer`, and lastly pressing `Open`.

2. Below the `Navbar` at the top of the window, press the button that looks like `...` or `three dots vertically centered and in a row`.

3. After having pressed the button, click on `Options` from the popup menu.

4. Once you're in the menu, three tabs will be present at the top of the pop up.
You will want to press the one labeled `View`.

5. Under `Advanced Settings` toggle the following setting off: `Hide extensions for known file types`; and toggle this setting on: `Show hidden files, folders, and drives`.
This one is less needed, but it may come in handy when looking for your `AppData` folder if it ever becomes needed.

6. Now press `Apply to Folders` followed by `OK`.

With that, we are now set to proceed to the next section!
If you ever find yourself unable to view your file extensions, just follow the above steps to fix it.

___

## Fetching the Relevant Paths

Next up we'll want to grab a few paths to use as a quick reference.
If you ever need them you can also come back here for where they are as well.
Namely, we'll need to navigate to your game or profile's `plugins` folder a lot during development of your JSON/CSV Packs.

### Manual Installations

If you're modding the game manually, first off refer to [Playing With Mods](../../playing/index.md) for how to set up the basics.

1. Navigate to Inscryption's local install folder:
    * For XBOX Gamepass, the path is roughly `C:\XboxGames\Inscryption\Content`; the drive may differ based on where you installed it to.
    * For Steam, navigate to where Steam is installed, than follow this path: `\steamapps\common\Inscryption`.
2. The `plugins` folder can be found in the `BepInEx` folder.
3. Now store the full path to this folder somewhere you can easily reference.

### Mod Manager Installations

For mod managers, we'll need to navigate through the UI of the mod manager to find the folder we'll need.
Specific instructions on how to locate this for each mod manager can be found below.

#### R2ModMan and Thunderstore Mod Manager

For R2ModMan and Thunderstore Mod Manager, the process is as follows:

1. Navigate to `Settings`. 
2. Under `Settings`, find `Directories` in the table of contents, than click it.
3. Find `Profile Folder`, then press `Browse`. File Explorer (or an equivalent) should now be open.
4. The `plugins` folder can be found in the `BepInEx` folder.
5. Now store the full path to this folder somewhere you can easily reference.

#### Gale Mod Manager

For Gale the process is as follows:

1. Click `File` in the `Navbar`, then click on `Open Profile Folder`. File Explorer (or an equivalent) should be open.
2. The `plugins` folder can be found in the `BepInEx` folder.
3. Now store the full path to this folder somewhere you can easily reference.

___

Alright, now that we have the environment setup, press `Next` to proceed into the [Basics of JSON](json_basics.md).