[Back to sensor blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks)

# Sensor information

This sensor is intended for get the geographic coordinates received from UART NMEA 0183 compatible GPS sensors. A NMEA 0183 parser is included in the sensor driver that listens for GPGGA NMEA sentence.

| What         |             | Comments                   |
|--------------|-------------|----------------------------|
| Interface    | UART         |                            |
| Read () from sensor     | lon         | longitude (degrees)        |
|              | lat         | latitude (degrees)         |
|              | sats        | number of satellites       |

[Back to sensor blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks)