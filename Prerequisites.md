# Prerequisites

1. Please note you need probably to download and install drivers for your board's USB-TO-SERIAL adapter for Windows and Mac OSX versions. The GNU/Linux version usually doesn't need any drivers. This drivers are required to connect to your board through a serial port connection.

   | Board              |
   |--------------------|
   | [WHITECAT ESP32 N1](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)  | 
   | [ESP32 CORE](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)  | 
   | [ESP32 THING](http://www.ftdichip.com/Drivers/VCP.htm)  | 

1. For Linux, the currently logged user should have read and write access the sUSB-TO-SERIAL device. On most Linux distributions, this is done by adding the user to dialout group with the following command:

   ```lua
   $ sudo usermod -a -G dialout $USER
   ```
      
1. Install the Lua RTOS firmware on your board. Follow [this instructions](https://github.com/whitecatboard/Lua-RTOS-ESP32/blob/master/README.md#how-to-get-lua-rtos-firmware) for it.

1. Install The Whitecat Create Agent. Follow [this instructions](https://github.com/whitecatboard/whitecat-create-agent/wiki#how-to-install) for it.

1. Make sure that The Whitecat Create Agent is running. Remember that in Ubuntu you must to start the agent manually after it's installation.