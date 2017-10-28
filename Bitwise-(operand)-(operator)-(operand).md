This [block](https://github.com/whitecatboard/whitecat-ide/wiki/Block) is a [Bitwise block](https://github.com/whitecatboard/whitecat-ide/wiki/Bitwise-blocks) and a [Reporter block](https://github.com/whitecatboard/whitecat-ide/wiki/Reporter-blocks) that reports the evaluation of the specified binary operator in the specified operands.

This block can take the following operands:

  * &: Binary AND Operator copies a bit to the result if it exists in both operands.
  * |: Binary OR Operator copies a bit if it exists in either operand.
  * \>\>: Binary Right Shift Operator. The left operands value is moved right by the number of bits specified by the right operand.
  * <<: Binary Left Shift Operator. The left operands value is moved left by the number of bits specified by the right operand.

## Shape

![](http://git.whitecatboard.org/shape_bitwise_op_en.png)