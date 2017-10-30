Sensors must be created before using any [Sensor block](https://github.com/whitecatboard/whitecat-ide/wiki/Sensor-blocks). In the creation process you must provide the sensor type, it's name in the workspace, and how it is connected to your board.

The sensor creation is done pressing the Create new sensor button in the Sensors category:

<kbd>![](http://git.whitecatboard.org/new_sensor_setup_button_en.png)</kbd>

You will see the following window to create the sensor:

Now select the category:

<kbd>![](http://git.whitecatboard.org/new_sensor_step1_en.png)</kbd>

Once the category is selected select the sensor, which are filtered according to the selected category:

<kbd>![](http://git.whitecatboard.org/new_sensor_step2_en.png)</kbd>

Now, you must inform about the sensor name in the workspace and how the sensor is connected to your board. This depends on the sensor hardware interface. 

For an ADC sensor, you must select the ADC unit and the ADC channel or the GPIO at which the sensor is attached:

<kbd>![](http://git.whitecatboard.org/new_sensor_adc_en.png)</kbd>

For an I2C sensor, you must select the I2C unit at which the sensor is attached:

<kbd>![](http://git.whitecatboard.org/new_sensor_i2c_en.png)</kbd>

For a GPIO sensor, you must select the GPIO at which the sensor is attached:

<kbd>![](http://git.whitecatboard.org/new_sensor_gpio_en.png)</kbd>

For a 1-WIRE sensor, you must GPIO at which the sensor is attached and the sensor identifier on the 1-WIRE bus:

<kbd>![](http://git.whitecatboard.org/new_sensor_1_wire_en.png)</kbd>

For an UART sensor, you must select the UART unit at which the sensor is attached:

<kbd>![](http://git.whitecatboard.org/new_sensor_uart_en.png)</kbd>

Enter the data required to create the sensor and press the Create button to create the sensor.

Once the sensor is created new blocks to work with the created sensor appears in the toolbox:

<kbd>![](http://git.whitecatboard.org/new_sensor_step3_en.png)</kbd>

Now work as usual to work with the sensor blocks.