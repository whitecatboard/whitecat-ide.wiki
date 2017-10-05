This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is an [Input / Output block](https://github.com/whitecatboard/whitecat-ide/wiki/Input---Output-blocks) that invert the current logical value of a GPIO to its inverse value, this is Low if current value is High and High if current value is Low.

When this block is active the GPIO is configured as output.

## Shape

![](http://git.whitecatboard.org/shape_invertdigitalpin_en.png)

## Example

In this example GPIO26 is inverted every 50 milliseconds. Try to connect a led to GPIO26, and led blinks every 50 milliseconds.

![](http://git.whitecatboard.org/example_da285c81-a9e0-11e7-862f-363031333461_en.png)