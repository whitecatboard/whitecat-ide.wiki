This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [LoRa block](https://github.com/whitecatboard/whitecat-ide/wiki/LoRa-blocks) and an [Event block](https://github.com/whitecatboard/whitecat-ide/wiki/Event-blocks) that is activated when a LoRa frame is received. Before using this block you must [configure LoRa](https://github.com/whitecatboard/whitecat-ide/wiki/LoRa-configuration).

Remember that due to the LoRa specs the reception windows are created after a transmission.

When this block is activated 2 [Reporter blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Reporter-blocks) are available to obtain the port where the frame is received and the payload. To create this blocks, right-click over the shape and select one of the Created options in the contextual menu:

![](http://git.whitecatboard.org/lora_menu_en.png)

## Shape

![](http://git.whitecatboard.org/shape_when_i_receive_a_lora_frame_en.png)