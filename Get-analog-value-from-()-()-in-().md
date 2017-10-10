This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is an [Input / Output block](https://github.com/whitecatboard/whitecat-ide/wiki/Input---Output-blocks) and a [Reporter block](https://github.com/whitecatboard/whitecat-ide/wiki/Reporter-blocks) that reports the current analog value from an external ADC. The analog value can be obtained in millivolts, or in raw value.

## Shape

![](http://git.whitecatboard.org/shape_getexternalanalogchannel_en.png)

## Example

In this example a potentiometer is attached to an external ADC channel, and every 0.5 seconds the analog value is read and displayed on the console in millivolts and in raw value. The internal ADC module (12 bits of resolution) is used, so the raw value goes from 0 to 4095.

Move the potentiometer clockwise or counterclockwise and see the changes.

Instructions:

* Connect an external ADS1115 ADC
* Connect a potentiometer to ADS1115 channel 0

![](http://git.whitecatboard.org/example_d6126d55-ae15-11e7-862f-363031333461_en.png)

[Run](https://ide.whitecatboard.org/?file=d6126d55-ae15-11e7-862f-363031333461) this example in The Whitecat IDE.