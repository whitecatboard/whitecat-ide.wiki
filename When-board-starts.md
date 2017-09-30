This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [Hat block](https://github.com/whitecatboard/whitecat-ide/wiki/Hat-blocks) that is activated when the board is started. Any other hat blocks are not activated until this block ends, unless another block is activated explicitly by it.

Typically this block is used for:

* Initialize the global variables and data structures.
* Initialize the hardware.
* Synchronize the activation of the hat blocks. 

## Shape

![When board starts block](http://git.whitecatboard.org/when-board-starts.png)

## Example

In the following example GPIO14 is inited to low value when the board starts, and then generates a 10 microseconds pulse on GPIO14.

![Wait block example](http://git.whitecatboard.org/wait-example.png)