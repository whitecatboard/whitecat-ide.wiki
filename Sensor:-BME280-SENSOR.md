![](http://git.whitecatboard.org/bme280.jpg)

[Back to sensor blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks)

# Sensor information

| What         | Description | Comments                   |
|--------------|-------------|----------------------------|
| Interface    | I2C         |                            |
| Read () from sensor     | temperature | celsius degrees            |
|              | humidity    | % relative humidity        |
|              | pressure    | hPa                        |
| Set () with value () for sensor   | mode        | sensor mode (r/w)<br>0=sleep, 1=forced, 2=normal          |
|              | standbytime | standby time in msecs (r/w)|
| [Datasheet](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BME280_DS001-11.pdf)    |             |                           |

[Back to sensor blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks)