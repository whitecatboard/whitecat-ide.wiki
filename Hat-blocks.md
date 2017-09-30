A Hat Block, is a [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) that is designed to start a [script](https://github.com/whitecatboard/whitecat-ide/wiki/Script) in parallel, so more than one Hat block can be active at the same time.

Each Hat block has a different method to get active. For example:

* Active when the board starts
* Active when a message is received
* Active at regular time intervals

## Shape

Hat blocks are shaped so no blocks can go on top or bottom of them. This is the general shape for a Hat block:

![Hat block](http://git.whitecatboard.org/hat-block.png)

## List of Hat blocks

   * [When board starts](https://github.com/whitecatboard/whitecat-ide/wiki/When-board-starts)
   * [Forever](https://github.com/whitecatboard/whitecat-ide/wiki/Forever)
   * [Every () (unit)](https://github.com/whitecatboard/whitecat-ide/wiki/Every-()-(unit))
   * [When I receive ()](https://github.com/whitecatboard/whitecat-ide/wiki/When-I-receive-())

## Example

The following example turns on a led when the board starts.

![Can't connect to agent](http://git.whitecatboard.org/hat-block-example.png)