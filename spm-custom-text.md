# How to add custom text to Super Paper Mario

## Prerequisites
For this tutorial, you will need to install and set up [Dolphin Emulator](https://dolphin-emu.org/),* a text editor such as [Notepad++](https://notepad-plus-plus.org/) or Luma48's SPM-specific text editor called [Flint](https://github.com/Luma48/Flint), and a Super Paper Mario ROM file. You can either dump a legally-obtained game from a real Wii using a [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel) app, or you can find a ROM online.

\*FOR WII NERDS: Yes, you *can* use original hardware and Wiimm's ISO Tools directly, but it's much simpler to just do everything through Dolphin, so I will be using it in this tutorial.

## First, extract your ROM's files.
In Dolphin Emulator, right-click on Super Paper Mario and select "Properties". In the Properties menu, go to the "Filesystem" section. 
Right-click on "Disk", click "Extract Entire Disk", and choose a folder to save the files in. 

## Next, set up Dolphin to use that extracted ROM.
To be able to test your changes in-game, you need to let Dolphin know that you want to use this editable copy of the game.** In Dolphin, click the "Config" button at the top of the screen and go to the "Paths" tab.

Maka sure "Search Subfolders" is enabled, then click "Add" in the bottom right and select the extracted folder. A new Super Paper Mario should appear in your Dolphin games list. To check which is which, right-click one, choose "Properties", and look at the file name. You want the one with the name "main.dol".

**Again, yes there are other ways to make it work (e.g. repacking with WIT), this is just the simplest method for the sake of the tutorial.

## Finally, find the files you want to look at.
Inside the folder you extracted, go to DATA/files/msg. There you should see one or multiple language folders with 10 text files inside each. global.txt controls text that can happen anywhere, machi.txt controls text in Flipside and Flipside, and stg1.txt through stg8.txt control the text in Worlds 1 through 8. 

## You can now experiment with Super Paper Mario's text files!
Be careful not to delete the null characters in the files (usually represented by an empty box or the word "NULL"), because removing any of them causes all the in-game text from that file to not work correctly. If you don't see the null characters, you may need a different text editor.

The [TTYD Modding Documentation](https://docs.google.com/document/d/1y6c46fNJ6jesd9as-yB2K4eGmk-WATaGxFX6Os4NweM/view?tab=t.0#heading=h.78d1degdws4s)'s section on text formatting mostly works for SPM, although some things don't translate exactly. To test the formatting, you can use the [Flint](https://github.com/Luma48/Flint) tool I mentioned earlier, or just test the changes in-game each time you make changes by launching the "main.dol" version of the game. Note that the changes will only load when you close and reopen the game. 
