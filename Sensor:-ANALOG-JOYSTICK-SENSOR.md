# Sensor information

| What         |                 | Comments                   |
|--------------|-----------------|----------------------------|
| Category   | Switches | ![](http://git.whitecatboard.org/joystick.png)|
| Sensor | Analog Joystick | |
| Interface    | 2 ADC<br/>1 GPIO           | ADC 1: X attached at<br/>ADC 2: Y attached at<br/>GPIO : SW attached at |
| Read () from sensor     | x               | -1: left movement<br/>0: no movement<br/>1: right movement         |
|              | y               | -1: up movement<br/>0: no movement<br/>1: down movement         |
|              | sw              | 0: switch released<br/>1: switch pressed        |
| When () changes from sensor   | x             |   |
| | y |
| | sw |

# Notes

* Hardware pull-ups are not required for switch.