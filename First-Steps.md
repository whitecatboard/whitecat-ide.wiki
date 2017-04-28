## Prerequisites

Please note you need probably to download and install drivers for your board's USB-TO-SERIAL adapter for Windows and Mac OSX versions. The GNU/Linux version usually doesn't need any drivers. This drivers are required for connect to your board through a serial port connection.

   | Board              |
   |--------------------|
   | [WHITECAT ESP32 N1](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)  | 
   | [ESP32 CORE](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)  | 
   | [ESP32 THING](http://www.ftdichip.com/Drivers/VCP.htm)  | 

## How to set up

The Blockly Environment precompiled binaries are not included in this repository because it contains lots of binaries, which would increase its size way too much.

You can download the precompiled binaries following one of this links:

* [Mac OSX] (http://whitecatboard.org/blockly/Whitecat-osx-x64.zip)
* [Windows] (http://whitecatboard.org/blockly/Whitecat-win-x64.zip)

Once downloaded, unzip, and follow this instructions:

* Mac OSX:
   
   * Open the folder Whitecat-osx-x64.
   * Move Whitecat into Application.
   * Go to Applications and double click on the Whitecat icon:

* Linux:

   * Open the folder Whitecat-linux-x64.
   * Double click on the Whitecat icon.

* Windows:

   * Open the folder Whitecat-win-x64.
   * Double click on the Whitecat icon.
    
Once you double click on the Whitecat icon the main window is showed:

![](http://whitecatboard.org/git/app.png)

Now the environment is waiting for a Whitecat board.

## Plug your board

Plug your board through an USB cord to a free USB port on your desktop, and wait for board detection. Once detected the board's tab is updated with your board information:

![](http://whitecatboard.org/git/app-connected.png)