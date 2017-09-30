This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [Control block](https://github.com/whitecatboard/whitecat-ide/wiki/Control-blocks) that interrupts the execution of the current [script](https://github.com/whitecatboard/whitecat-ide/wiki/Script) for an amount of time.

The amount of time can be expressed in microseconds, milliseconds, and seconds.

## Shape

![Forever block](http://git.whitecatboard.org/wait.png)

## Example

In the following example GPIO14 is inited to low value when the board starts, and then generates a 10 microseconds pulse on GPIO14.

![Wait block example](http://git.whitecatboard.org/wait-example.png)