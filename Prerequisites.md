1. Please note you need probably to download and install drivers for your board's USB-TO-SERIAL adapter for Windows and Mac OSX versions. The GNU/Linux version usually doesn't need any drivers. This drivers are required for connect to your board through a serial port connection.

   | Board              |
   |--------------------|
   | [WHITECAT ESP32 N1](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)  | 
   | [ESP32 CORE](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)  | 
   | [ESP32 THING](http://www.ftdichip.com/Drivers/VCP.htm)  | 

1. Install the Lua RTOS firmware on your board. Follow [this instructions](https://github.com/whitecatboard/Lua-RTOS-ESP32/blob/master/README.md) for it.

1. Install The Whitecat Create Agent. The Whitecat Create Agent is a small piece of software that runs on your computer, and allows the communication beetween a Lua RTOS device and The Whitecat IDE. This is needed because the IDE must perform many operations that needs to use your computer hardware, and the IDE is on the cloud!. The communication beetween the agent and the IDE is made using websockets.

   * First download the installation program for your platform:

      | Platform |
      |----------|
      | [Windows](https://whitecatboard.org/downloads/agent/windows.zip) |
      | [Mac OS](https://whitecatboard.org/downloads/agent/osx.zip) |
      | [Linux](https://whitecatboard.org/downloads/agent/linux.zip) |

   * Ucompress the zip file, run the installer, and follow the installer's instructions.

      **Note:** installer is not signed. You will probably receive a security notification when you run the installer. Please indicate that you want to run the program to continue with the installation. In next releases the installer will be signed.

1. Run The Whitecat Create Agent. You need to run The Whitecat Create Agent if you want to work with your board from the IDE.

   Go to the installation folder and run the create agent manually, that will be appear in your system tray.

   ![](http://git.whitecatboard.org/create-agent-1.png)

   **Note:** we are working to make the agent a system service and prevent it from having to be manually started.

---
The Whitecat IDE is free for you, but funds are required for make it possible. Feel free to donate as little or as much as you wish. Every donation is very much appreciated.

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=M8BG7JGEPZUP6)