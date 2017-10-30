A script is a collection or stack of [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) that all interlock with one another.

Only scripts that begins with a [Hat block](https://github.com/whitecatboard/whitecat-ide/wiki/Hat-blocks) are executed at some time.

In the following example when the board is started an script is executed:

![](http://git.whitecatboard.org/example_9edc2c20-bdbf-11e7-862f-363031333461_en.png)

The above script prints to the screen:

Hello World

Hi

Hi

[Run](https://ide.whitecatboard.org/?file=9edc2c20-bdbf-11e7-862f-363031333461) this example in The Whitecat IDE.

Scripts that not begins with a hat block are considered as a test scripts and are ever executed. This is a common practice in block programming and is used to record that at some point the programmer tested a script. The equivalence in classic programming is to comment a part of code.

In the following example when the board is started an script is executed:

![](http://git.whitecatboard.org/example_8f054ebb-bdc0-11e7-862f-363031333461_en.png)

The above script prints to the screen:

Hello World

Hi

Hi

Note that "This is never printed" is not printed to the screen, because the script not begins with a hat block.

[Run](https://ide.whitecatboard.org/?file=8f054ebb-bdc0-11e7-862f-363031333461) this example in The Whitecat IDE.