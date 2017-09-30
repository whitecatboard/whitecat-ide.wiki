This block is an [Event block](https://github.com/whitecatboard/whitecat-ide/wiki/Event-blocks) and a [Hat block](https://github.com/whitecatboard/whitecat-ide/wiki/Hat-blocks) that is active when the specified [event](https://github.com/whitecatboard/whitecat-ide/wiki/Event) is [broadcasted](https://github.com/whitecatboard/whitecat-ide/wiki/Broadcast).

## Shape

![Forever block](http://git.whitecatboard.org/when-i-receive.png)

## Example

In the following example:

* The top When I receive () block waits for a broadcast on the "alarm on" event. When the event is broadcasted a buzzer is activated.

* The bottom When I receive () block waits for a broadcast on the "alarm off" event. When the event is broadcasted a buzzer is deactivated.

![Forever block](http://git.whitecatboard.org/when-i-receive-example.png)