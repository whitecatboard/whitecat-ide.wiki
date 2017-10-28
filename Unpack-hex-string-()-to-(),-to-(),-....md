This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) decodes a hexadecimal string (encoded by the ["Pack hex string with (), with(), ..."](https://github.com/whitecatboard/whitecat-ide/wiki/Pack-hex-string-with-(),-with(),-...) block), to a serie of specified values.

A hexadecimal string is a representation of a serie of bytes in text format, in which every byte is converted to it's hexadecimal representation in text. For example, the integer value 127 are represented by the "7F" string.

The encoded string contain the information about the data type of each packed value and it's value.

## Shape

![](http://git.whitecatboard.org/shape_text_unpack_en.png)

## Example

In this example the values 10.2 and 25.3 are packed and then unpacked.

![](http://git.whitecatboard.org/example_f696d2bd-bc1d-11e7-862f-363031333461_en.png)

[Run](https://ide.whitecatboard.org/?file=f696d2bd-bc1d-11e7-862f-363031333461) this example in The Whitecat IDE.