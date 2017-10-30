![](http://git.whitecatboard.org/key_matrix_4_4.png)

[Back to sensor blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks)

# Sensor information

| What         |                | Comments                   |
|--------------|----------------|----------------------------|
| Interface    | 8 GPIO         | GPIO 1: L1<br/>GPIO 2: L2<br/>GPIO 3: L3<br/>GPIO 4: L4<br/>GPIO 5: H1<br/>GPIO 6: H2<br/>GPIO 7: H3<br/>GPIO 8: H4<br/><br/>Lx: columns<br/>Hx: rows |
| Read () from sensor     | key1<br/>key2<br/>key3<br/>key4<br/>key5<br/>key6<br/>key7<br/>key8<br/>key9<br/>key10<br/>key11<br/>key12<br/>key13<br/>key14<br/>key15<br/>key16<br/>             | 1 = key down<br/>0 = key up|
| Set () with value for sensor  | repeat           | 1 = enable repeat function, 0 = disable.<br/>When enabled this sensor fires a callback when<br/>you press and hold a key on the key matrix.                            |
|              | repeat delay     | When you press and hold a key on the key matrix,<br>the sensor fires a callback. The pause between pressing<br>the key and when it starts repeating is the repeat<br>delay, expressed in msecs.<br/><br/>Default value is 1500 msecs.
|              | repeat rate      | After you press and hold down a key on the key matrix,<br>the key starts repeating once the repeat<br>delay expires. The speed at which it<br>repeats is the repeat rate, expressed<br> in msecs.<br/><br/>Default value is 500 msecs.
| Callbacks?   | yes            | |


# Notes

* This sensor requires 8 GPIO. We recommend to use an external GPIO with pull-ups like the PCA9505 chip.
* This sensor performs a scan on the entire key matrix every 1 msec. You can find the operating principle in [this article](http://pcbheaven.com/wikipages/How_Key_Matrices_Works/).
* Hardware pull-ups are not required.
* Many cheap key matrix don't include diodes for each key, so you may experiment ghosting and masking problems if you use these key matrix.
* You can use key matrix with diodes with this sensor.

[Back to sensor blocks](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks)