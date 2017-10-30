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

  | Category                 | Sensor                                                             |
  |--------------------------|--------------------------------------------------------------------|
  | Air Quality  |[SDS011](wiki/Sensor:-SDS011-NOVA-PM-SENSOR) |
  | Distance     |[2Y0A21](wiki/Sensor:-2Y0A21-SENSOR)<br/>[PING))) 28015 ultrasonic sensor](wiki/Sensor:-PING-28015-ultrasonic-sensor)<br/>[US015 ultrasonic sensor](wiki/Sensor:-US015-ultrasonic-sensor)|
  | Geographic position | [GPS](wiki/Sensor:-GPS-SENSOR) |
  | Humidity | [BME280](wiki/Sensor:-BME280-SENSOR)<br/>[DHT11](wiki/Sensor:-DHT11-SENSOR)<br/>[DHT22](wiki/Sensor:-DHT22-SENSOR)<br/>[DHT23](wiki/Sensor:-DH23-SENSOR) |
  | Illuminance | [BH1620FVC](wiki/Sensor:-BH1620FVC-SENSOR)<br/>[BH1721FVC](wiki/Sensor:-BH1721FVC-SENSOR)<br/>[LDR](wiki/Sensor:-LDR-SENSOR)|
  | Magnetic field | [AH49E](wiki/Sensor:-AH49E-LINEAR-HALL-EFFECT-SENSOR)|
  | Potentiometers | [Linear potentiometer](wiki/Sensor:-LINEAR-POT-SENSOR)|
  | Presence | [AM412](wiki/Sensor:-AM412-PIR-SENSOR)|
  | Pressure | [BME280](wiki/Sensor:-BME280-SENSOR)|
  | Rotation | [Relative rotary encoder](wiki/Sensor:-Relative-Rotary-Encoder-SENSOR)|
  | Switches | [4x4 key matrix](wiki/Sensor:-KEY-MATRIX-4x4)<br/>[2 POSITION TOGGLE SWITCH](wiki/Sensor:-2-POSITION-TOGGLE-SWITCH)<br/>[3 POSITION TOGGLE SWITCH](wiki/Sensor:-3-POSITION-TOGGLE-SWITCH)<br/>[ANALOG JOYSTICK](wiki/Sensor:-ANALOG-JOYSTICK-SENSOR)<br/>[HALL EFECT](wiki/Sensor:-HALL-EFFECT-SWITCH-SENSOR)<br/>[PUSH SWITCH](wiki/Sensor:-PUSH-SWITCH-SENSOR)<br/>[TILT SWITCH](wiki/Sensor:-TILT-SWITCH)|
  | Temperature | [BDE0600G](wiki/Sensor:-BDE0600G-SENSOR)<br/>[BME280](wiki/Sensor:-BME280-SENSOR)<br/>[DHT11](wiki/Sensor:-DHT11-SENSOR)<br/>[DHT22](wiki/Sensor:-DHT22-SENSOR)<br/>[DHT23](wiki/Sensor:-DH23-SENSOR)<br/>[DS1820](wiki/Sensor:-DS1820-SENSOR)<br/>[10K THERMISTOR](wiki/Sensor:-10K-THERMISTOR-SENSOR)<br/>[TMP36](wiki/Sensor:-TMP36-SENSOR)
  | UV | [GUVA-S12SD](wiki/Sensor:-GUVA-S12SD-SENSOR)<br/>[ML8511](wiki/Sensor:-ML8511-SENSOR)|