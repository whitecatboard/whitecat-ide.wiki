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

# Supported sensors

  | Category                 | Sensor                                                             |
  |--------------------------|--------------------------------------------------------------------|
  | Air Quality  |[SDS011](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-SDS011-NOVA-PM-SENSOR) |
  | Distance     |[2Y0A21](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-2Y0A21-SENSOR)<br/>[PING))) 28015 ultrasonic sensor](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-PING-28015-ultrasonic-sensor)<br/>[US015 ultrasonic sensor](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-US015-ultrasonic-sensor)|
  | Geographic position | [GPS](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-GPS-SENSOR) |
  | Humidity | [BME280](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-BME280-SENSOR)<br/>[DHT11](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-DHT11-SENSOR)<br/>[DHT22](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-DHT22-SENSOR)<br/>[DHT23](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-DH23-SENSOR) |
  | Illuminance | [BH1620FVC](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-BH1620FVC-SENSOR)<br/>[BH1721FVC](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-BH1721FVC-SENSOR)<br/>[LDR](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-LDR-SENSOR)|
  | Magnetic field | [AH49E](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-AH49E-LINEAR-HALL-EFFECT-SENSOR)|
  | Potentiometers | [Linear potentiometer](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-LINEAR-POT-SENSOR)|
  | Presence | [AM412](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-AM412-PIR-SENSOR)|
  | Pressure | [BME280](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-BME280-SENSOR)|
  | Rotation | [Relative rotary encoder](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-Relative-Rotary-Encoder-SENSOR)|
  | Switches | [4x4 key matrix](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-KEY-MATRIX-4x4)<br/>[2 POSITION TOGGLE SWITCH](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-2-POSITION-TOGGLE-SWITCH)<br/>[3 POSITION TOGGLE SWITCH](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-3-POSITION-TOGGLE-SWITCH)<br/>[ANALOG JOYSTICK](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-ANALOG-JOYSTICK-SENSOR)<br/>[HALL EFECT](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-HALL-EFFECT-SWITCH-SENSOR)<br/>[PUSH SWITCH](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-PUSH-SWITCH-SENSOR)<br/>[TILT SWITCH](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-TILT-SWITCH)|
  | Temperature | [BDE0600G](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-BDE0600G-SENSOR)<br/>[BME280](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-BME280-SENSOR)<br/>[DHT11](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-DHT11-SENSOR)<br/>[DHT22](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-DHT22-SENSOR)<br/>[DHT23](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-DH23-SENSOR)<br/>[DS1820](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-DS1820-SENSOR)<br/>[10K THERMISTOR](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-10K-THERMISTOR-SENSOR)<br/>[TMP36](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-TMP36-SENSOR)
  | UV | [GUVA-S12SD](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-GUVA-S12SD-SENSOR)<br/>[ML8511](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor:-ML8511-SENSOR)|