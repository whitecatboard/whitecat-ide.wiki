This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [LoRa block](https://github.com/whitecatboard/whitecat-ide/wiki/LoRa-blocks) that transmit a LoRa frame to the network. The frame is sent to an specified port and payload. Before using this block you must [configure LoRa](https://github.com/whitecatboard/whitecat-ide/wiki/LoRa-configuration).

The payload is a hexadecimal string. A hexadecimal string is a representation of a serie of bytes in text format, in which every byte is converted to it's hexadecimal representation in text. For example, the integer value 127 are represented by the "7F" string.

To minimize the time on air, the block converts the hexadecimal string to a byte representation and transmit this bytes.

To avoid working with bytes from blocks, we provide the, the the ["Pack hex string with (), with(), ..." block](https://github.com/whitecatboard/whitecat-ide/wiki/Pack-hex-string-with-(),-with(),-...) which encodes a series of values into a hexadecimal string.

## Shape

![](http://git.whitecatboard.org/shape_lora_tx_en.png)

## Example

In this example the ambient temperature from a DHT11 sensor is transmitted to the LoRa network.

![](http://git.whitecatboard.org/example_1e879425-bc24-11e7-862f-363031333461_en.png)

[Run](https://ide.whitecatboard.org/?file=1e879425-bc24-11e7-862f-363031333461) this example in The Whitecat IDE.