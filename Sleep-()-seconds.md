This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [Control block](https://github.com/whitecatboard/whitecat-ide/wiki/Control-blocks) that puts the CPU into the sleep mode for a specified number of seconds.

When the CPU is in the sleep mode, the majority of the CPU resources are power-off, including the RAM memory, the peripherals, etc. Only a few resources remain active, such as the RTC memory. When the CPU exits from the sleep mode, the CPU is restarted.

## Shape

![Forever block](http://git.whitecatboard.org/sleep.png)

## Example

In the following example a LoRa WAN frame is send, and then puts the CPU in the sleep mode for 60 seconds.

![Wait block example](http://git.whitecatboard.org/sleep-example.png)