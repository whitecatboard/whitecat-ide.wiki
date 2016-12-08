In this tab you can view information about your board and interact with the board.

![](http://whitecatboard.org/git/app-connected.png)

You can find this sections:

* File System: allows you to navigate into the board's file system.
* Status: shows important board's information such as the installed firmware, model of the CPU, etc ... You can check for firmware updates too from this section.
* Console: this section is a VT100 terminal emulator that allows you to see your board's console and send commands to the console.

## Navigating through the File System

At the initial state, File System's section show the contents of the File System's root, wich is the content of the file system that resides on the flash memory. The SD card is mounted in the "sd" folder.

![](http://whitecatboard.org/git/filesystem.png)

You can expand any folder for view it's content doing a "click" on it with your mouse. For example, if you want to show the SD card contents, do a click on the "sd" folder:

![](http://whitecatboard.org/git/filesystem-folder.png)

You can open files from this section doing a click on the file. Currently only xml and lua files can be opened here.

In the future all action over the file system will be allowed: create folder, rename folders and files, move files, etc ...

## Board status and firmware upgrade

In this section you can view your board's status and upgrade your board's firmware if your board has support for this:

![](http://whitecatboard.org/git/board-status.png)

For check for firmware upgrades click on the "Check form firmware updates" button. If your desktop is connected to the Internet the environment will check if a new firmware is available for your board.

If a new firmware it's available this dialog will appear:

![](http://whitecatboard.org/git/new-firmware.png)

If you want to install the firmware press the "Yes, install now" button. A progress of the firmware's upgrade is show on the screen:

![](http://whitecatboard.org/git/upgrading.png)

Once upgraded this dialog is showed, board reboots, and contents of board's tab us updated:

![](http://whitecatboard.org/git/upgraded.png)

## Console

This section provides a VT100 terminal emulator that allows you to see your board's console output and send commands to the console.

![](http://whitecatboard.org/git/console.png)

The whitecat board runs over Lua RTOS, so you can type any lua command and view the result on the console:

![](http://whitecatboard.org/git/console-example.png)