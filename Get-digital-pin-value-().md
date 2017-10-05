This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is an [Input / Output block](https://github.com/whitecatboard/whitecat-ide/wiki/Input---Output-blocks) and a [Reporter block](https://github.com/whitecatboard/whitecat-ide/wiki/Reporter-blocks) that reports the current logical value of a GPIO.

When this block is active the GPIO is configured as input with pull-up enabled.

## Shape

![](http://git.whitecatboard.org/shape_getdigitalpin_en.png)

## Example

In this example a led is turned off if a switch is pushed, and turned on if the switch is released.

Instructions:

* Connect a switch to GPIO25
* Connect a led to GPIO26

![](http://git.whitecatboard.org/example_f9c4a9fd-a9e5-11e7-862f-363031333461_en.png)

<a href="https://ide.whitecatboard.org/?file=f9c4a9fd-a9e5-11e7-862f-363031333461&laguagePreferences=en" target="_blank">Run</a> this example in The Whitecat IDE.