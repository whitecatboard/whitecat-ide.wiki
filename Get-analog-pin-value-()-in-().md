This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is an [Input / Output block](https://github.com/whitecatboard/whitecat-ide/wiki/Input---Output-blocks) and a [Reporter block](https://github.com/whitecatboard/whitecat-ide/wiki/Reporter-blocks) that reports the current analog value of a GPIO. The analog value can be obtained in millivolts, or in raw value.

When this block is active the GPIO is configured as an analog input.

## Shape

![](http://git.whitecatboard.org/shape_getanalogpin_en.png)

## Example

In this example a potentiometer is attached to an analog pin and every 0.5 seconds the analog value is read and displayed on the console in millivolts and in raw value. The internal ADC module (12 bits of resolution) is used, so the raw value goes from 0 to 4095.

Move the potentiometer clockwise or counterclockwise and see the changes.

Instructions:

* Connect a potentiometer to GPIO32

![](http://git.whitecatboard.org/example_sc87ac2fc-ae13-11e7-862f-363031333461_en.png)

[Run](https://ide.whitecatboard.org/?file=c87ac2fc-ae13-11e7-862f-363031333461) this example in The Whitecat IDE.