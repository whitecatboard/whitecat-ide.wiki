This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [LoRa block](https://github.com/whitecatboard/whitecat-ide/wiki/LoRa-blocks) that transmit a LoRa frame to the network. The frame is sent to an specified port and payload. Before using this block you must [configure LoRa](https://github.com/whitecatboard/whitecat-ide/wiki/LoRa-configuration).

The payload must be an hexadecimal string. Use the ["Pack hex string with (), with(), ..." block](https://github.com/whitecatboard/whitecat-ide/wiki/Pack-hex-string-with-(),-with(),-...) to pack a serie of values and use it as the payload.

## Shape

![](http://git.whitecatboard.org/shape_lora_tx_en.png)