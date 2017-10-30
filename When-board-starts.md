This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [Hat block](https://github.com/whitecatboard/whitecat-ide/wiki/Hat-blocks) that is activated when the board is started. When the block is activated it execute it's [script](https://github.com/whitecatboard/whitecat-ide/wiki/Script). Any other hat blocks are not activated until this block ends.

Due to the fact that any other hat block are not activated until this block ends, it is not possible to use the ["Broadcast() and wait"](https://github.com/whitecatboard/whitecat-ide/wiki/Event:-Broadcast-()-and-wait) block within this block, or the program will enter in a dead lock.

Typically this block is used for:

* Initialize the global variables and data structures.
* Initialize the hardware.
* Synchronize the activation of other hat blocks. 

## Shape

![When board starts block](http://git.whitecatboard.org/shape_when_board_starts_en.png)

