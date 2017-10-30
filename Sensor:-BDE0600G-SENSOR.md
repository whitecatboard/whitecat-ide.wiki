[Back to sensor blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks)

# Sensor information

BDE0600G is an analog current output temperature sensor.


| What         |                 | Comments                    |
|--------------|-----------------|-----------------------------|
| Interface    | ADC             |                             |
| Read () from sensor     | temperature     | celsius degrees             |
| Set () with value () for sensor   | calibration     | Calibration data +/- ºC     |
| [Datasheet](http://www.farnell.com/datasheets/1448193.pdf) | | |

The programmer can use the calibration property to correct sensor readings that may be influenced by the location of the sensor, such as when the sensor is mounted into a box.

[Back to sensor blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks)