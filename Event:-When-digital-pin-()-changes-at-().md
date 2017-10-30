This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is an [Input / Output block](https://github.com/whitecatboard/whitecat-ide/wiki/Input---Output-blocks) and an [Event block](https://github.com/whitecatboard/whitecat-ide/wiki/Event-blocks) that is activated when the logical level of a specified pin changes. When the block is activated its [script](https://github.com/whitecatboard/whitecat-ide/wiki/Script) is executed. The change condition can be either:

* Positive edge: this is a low to high transition.
* Negative edge: this is a high to low transition.
* Low level: this is when level is low.
* High level: this is when level is high.
* Any edge: this is a low to high transition, or a high to low transition.

## Shape

![](http://git.whitecatboard.org/shape_when_digital_pin_en.png)

## Example

In this example a switch and a led are attached to 2 GPIO. When the switch is pushed the led is turned on, and when the switch is released the led is turned off.

In this example it is assumed that the switch is pulled-up by hardware, so when the switch is pressed the logic level of the GPIO is "low" and when is released is "high".

Instructions:

* Connect a switch to GPIO25.
* Connect a led to GPIO 25.

![](http://git.whitecatboard.org/example_14a25120-ae19-11e7-862f-363031333461_en.png)

[Run](https://ide.whitecatboard.org/?file=14a25120-ae19-11e7-862f-363031333461) this example in The Whitecat IDE.