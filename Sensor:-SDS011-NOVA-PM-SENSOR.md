![](http://git.whitecatboard.org/sds011.png)

[Back to sensor blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks)

# Sensor information

The SDS011 using principle of laser scattering, can get the particle concentration between 0.3 to 10μm in the air. It with digital output and built-in fan is stable and reliable.

**Characteristics:**

* Accurate and reliable: laser detection, stable, good consistency.
* Quick response: response time is less than 10 seconds when the scene changes.
* High resolution: resolution of 0.3μg/m3.

**Scope of application:**

Detector of PM2.5. Purifier.

**Working principle:**

Using laser scattering principle. Light scattering can be induced when particles go through the detecting area. The scattered light is transformed into electrical signals and these signals will be amplified and processed. The number and diameter of particles can be obtained by analysis because the signal waveform has certain relations with the particles diameter.

**Power supply:**

* Power Voltage：4.7~5.3V
* Power supply：>1W
* Supply voltage ripple：<20mV

| What         |             | Comments                                 |
|--------------|-------------|------------------------------------------|
| Interface    | UART        |                                          |
| Read () from sensor     | PM2.5       | particles per million <= 2.5 micrometers<br/>(micro-grams / m3) |
|              | PM10        | particles per million <= 10 micrometers<br/>(micro-grams / m3)  |
| [Datasheet](http://breathe.indiaspend.org/wp-content/uploads/2015/11/nova_laser_sensor.pdf)    |             |                            |

[Back to sensor blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks)