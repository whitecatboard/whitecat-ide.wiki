# Sensor information

This sensor is intended for get the geographic coordinates received from UART NMEA 0183 compatible GPS sensors. A NMEA 0183 parser is included in the sensor driver that listens for GPGGA NMEA sentence.

| What         |             | Comments                   |
|--------------|-------------|----------------------------|
| Category   | Gepgraphi position         | NMEA 0183 UART             |
| Sensor | GPS |||
| Interface    | UART         |                            |
| Read () from sensot     | lon         | longitude (degrees)        |
|              | lat         | latitude (degrees)         |
|              | sats        | number of satellites       |
| Properties   | none        |                            |