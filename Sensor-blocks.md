Sensor blocks are [blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Block) designed to work with sensors. Before using a sensor block you must [create the sensor](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-creation) first. Once the sensor are created a set of blocks appears in the toolbox to work with certain sensor features:

* The reading of a magnitude measured by a sensor is performed by a [Reporter block](https://github.com/whitecatboard/whitecat-ide/wiki/Reporter-blocks). This block reports the value of a certain magnitude measured by the sensor, and in the sensor documentation is noted as "Read () from sensor".

   A shape example of a "Read () from sensor" block:

   ![](http://git.whitecatboard.org/shape_sensor_read_en.png)

* Execute a [script](https://github.com/whitecatboard/whitecat-ide/wiki/Script) when a magnitude measured by a sensor changes. This is done by an [Event block](https://github.com/whitecatboard/whitecat-ide/wiki/Event-blocks), and in the sensor documentation this block is noted as "When () changes from sensor".

   A shape example of a "When () changes from sensor" block:

   ![](http://git.whitecatboard.org/shape_sensor_when_en.png)


* Some sensors can be configured. For example, you can configure the resistance values used by the voltage divider of a LDR sensor. The configuration values are set by blocks noted as "Set () with value () for sensor" in the documentation.

   A shape example of a "Set () with value () for sensor" block:

   ![](http://git.whitecatboard.org/shape_sensor_set_en.png)
