This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [Control block](https://github.com/whitecatboard/whitecat-ide/wiki/Control-blocks) that execute a [script](https://github.com/whitecatboard/whitecat-ide/wiki/Script) that can potentially trigger an exception (try part), handle the exceptions without stop the program (catch part), and continue with the normal execution of the program regardless of whether an exception has occurred (finally part).

The exceptions are handled in the catch part using the ["When error () is catched do ()"](https://github.com/whitecatboard/whitecat-ide/wiki/Control:-When-error-()-is-catched-do-()) which can execute a [script](https://github.com/whitecatboard/whitecat-ide/wiki/Script) or another depending on the exception.

## Shape

![](http://git.whitecatboard.org/shape_exception_try_en.png)

## Example

In this example a transmission to the LoRa network is protected by a try block. The transmission fails because a network connection is not stablished.

* Connect a potentiometer to GPIO32

![](http://git.whitecatboard.org/example_b538dcce-bca2-11e7-862f-363031333461_en.png)

[Run](https://ide.whitecatboard.org/?file=b538dcce-bca2-11e7-862f-363031333461) this example in The Whitecat IDE.