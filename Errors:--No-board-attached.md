# No board attached

![No board attached](http://git.whitecatboard.org/board-not-attached.png)

If this error is shown it indicates that The Whitecat Create Agent failed to detect the board. In this case check the following:

* Check if you have installed the [prerequisites](https://github.com/whitecatboard/whitecat-ide/wiki/Prerequisites) needed. Take special attention if your computer needs to install drivers for your board USB2SERIAL adapter.
* Wait 10 seconds. When you plug an USB device, your computer's operating system can take a while for detect the device and start the drivers.
* The board is really connected to your computer through an USB cord. Check connections on both sides.
* The USB cord is in good condition.
* Restart the Whitecat Create Agent. Search for the Whitecat's icon in the systray an click Restart option.

   | Ubuntu | Mac OS | Windows |
   |--------|--------|---------|
   | ![](http://git.whitecatboard.org/linux-install-5.png) | ![](http://git.whitecatboard.org/osx-install-9.png) | ![](http://git.whitecatboard.org/win-install-5.png) |

* If your board mounts an FTDI USB2SERIAL adapter, restart the computer and try again. There are issues related to FTDI drivers.