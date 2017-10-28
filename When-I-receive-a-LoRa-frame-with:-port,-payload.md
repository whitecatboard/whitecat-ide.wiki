This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [LoRa block](https://github.com/whitecatboard/whitecat-ide/wiki/LoRa-blocks) and an [Event block](https://github.com/whitecatboard/whitecat-ide/wiki/Event-blocks) that is activated when a LoRa frame is received. Before using this block you must [configure LoRa](https://github.com/whitecatboard/whitecat-ide/wiki/LoRa-configuration).

Remember that due to the LoRa specs the reception windows are created after a transmission.

When this block is activated 2 [Reporter blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Reporter-blocks) are available to obtain the port where the frame is received and the payload. To create this blocks, right-click over the shape and select one of the Created options in the contextual menu:

![](http://git.whitecatboard.org/lora_menu_en.png)

The payload is an hexadecimal string. Use the ["Pack hex string with (), with(), ..." block](https://github.com/whitecatboard/whitecat-ide/wiki/Pack-hex-string-with-(),-with(),-...) to pack a serie of values and use it as the payload.

## Shape

![](http://git.whitecatboard.org/shape_when_i_receive_a_lora_frame_en.png)

## Example

This examples waits for a LoRa frame. When the frame is received:

* Payload is unpacked. In this case, we assume that the cloud app, send us the action to execute in the first packed value in the payload, so we unpack to the action variable.
* If action equals to 1 a led is turn on.
* If action equals to 2 a led is turn off.

Take note that we must to transmit a LoRa frame to enable the receive window. In this case we send an empty payload.

![](http://git.whitecatboard.org/example_401fcf20-bc29-11e7-862f-363031333461_en.png)

[Run](https://ide.whitecatboard.org/?file=401fcf20-bc29-11e7-862f-363031333461) this example in The Whitecat IDE.