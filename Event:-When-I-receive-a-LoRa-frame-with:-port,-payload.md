This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [LoRa block](https://github.com/whitecatboard/whitecat-ide/wiki/LoRa-blocks) and an [Event block](https://github.com/whitecatboard/whitecat-ide/wiki/Event-blocks) that is activated when a LoRa frame is received. When the block is activated its [script](https://github.com/whitecatboard/whitecat-ide/wiki/Script) is executed. Before using this block you must [configure LoRa](https://github.com/whitecatboard/whitecat-ide/wiki/LoRa-configuration).

Remember that due to the LoRa specs the reception windows are created after a transmission.

When this block is activated 2 [Reporter blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Reporter-blocks) are available to obtain the port where the frame is received and the payload. To create this blocks, right-click over the shape and select one of the Created options in the contextual menu:

![](http://git.whitecatboard.org/lora_menu_en.png)

The payload is a hexadecimal string. A hexadecimal string is a representation of a serie of bytes in text format, in which every byte is converted to it's hexadecimal representation in text. For example, the integer value 127 are represented by the "7F" string.

To minimize the time on air, the block converts the hexadecimal string to a byte representation and transmit this bytes.

To avoid working with bytes from blocks, we provide the ["Unpack hex string () to (), to (), ..." block](https://github.com/whitecatboard/whitecat-ide/wiki/Unpack-hex-string-()-to-(),-to-(),-...) which decodes a hexadecimal string coded using the same encoding mechanism used by the ["Pack hex string with (), with(), ..."](https://github.com/whitecatboard/whitecat-ide/wiki/Pack-hex-string-with-(),-with(),-...) block.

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