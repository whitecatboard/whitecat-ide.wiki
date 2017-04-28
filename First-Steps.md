## Prerequisites

1. Please note you need probably to download and install drivers for your board's USB-TO-SERIAL adapter for Windows and Mac OSX versions. The GNU/Linux version usually doesn't need any drivers. This drivers are required for connect to your board through a serial port connection.

   | Board              |
   |--------------------|
   | [WHITECAT ESP32 N1](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)  | 
   | [ESP32 CORE](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)  | 
   | [ESP32 THING](http://www.ftdichip.com/Drivers/VCP.htm)  | 

1. Install nwb, following [this instructions](https://www.npmjs.com/package/nwb)

## How to set up

1. Clone The Whitecat IDE repository:

   ```lua
   git clone --recursive https://github.com/whitecatboard/whitecat-ide
   ```

1. Go to whitecat-ide folder, and run

   ```lua
   cd whitecat-ide
   nwb nwbuild -v nwbuild -v 0.14.4-sdk -r ./src
   ```

## Plug your board

Plug your board through an USB cord to a free USB port on your desktop, and wait for board detection. Once detected the board's tab is updated with your board information:

![](http://whitecatboard.org/git/app-connected.png)