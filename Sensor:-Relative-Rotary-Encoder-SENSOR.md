# Sensor information

| What         |                 | Comments                   |
|--------------|-----------------|----------------------------|
| Category   | Rotation | ![](http://git.whitecatboard.org/encoder.png)|
| Sensor | Relative rotary encoder | |
| Interface    | 3 GPIO          | GPIO 1: A signal<br/>GPIO 2: B signal<br/>GPIO 3: SW signal (switch)|
| Read () from sensor     | dir             | -1: counter clockwise<br/>0: no movement<br/>1: clockwise|
|              | val             | encoder value              |
|              | sw              | 0: switch released<br/>1: switch pressed|

This sensor requires debouncing by hardware.