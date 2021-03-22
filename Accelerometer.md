The ADXL345 is a tiny 3-axis accelerometer with a resolution of 13-bit. It measures the static acceleration of gravity. Also the activity and inactivity sensing detect the presence or lack of motion and if the acceleration on any axis exceeds some level.


if we look at the sensor, we can see several pins, in order they are:

* GND ground pin
* VCC common collector supply voltage
* CS chip select
* INT1 first interrupt output
* INT2 second interrupt output
* SDO serial data output (SPI 4-Wire)
* SDA serial data (I2C)
* SCL serial communications clock

you can check the technical sheet [here](https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL345.pdf)

The ground pin be always connected to circuit board ground. VCC is the power input of a device. It may be positive or negative with respect to GND.

The ADXL345 supports interrupts on the two interrupt pins. You can connect these to input pins, and use setWatch() to react to them.

I2C is a synchronous,  half-duplex, serial communication bus. It is widely used for attaching lower-speed peripheral to microcontrollers in short-distance, intra-board communication. The I2C bus consists of two lines: serial data line (SDA) and serial clock (SCL). The clock line determines how fast data can be exchanged and it usually operates at a frequency of 100 KHz (standard mode) or 400 KHz (fast mode).

This protocol uses a master slave model where the master is the device that starts and drives the communication with a slave device. A master device can communicate with a specific slave device by first broadcasting its address to the bus. This address can be 7 bits or 10 bits long.

We should connect to the sp32 in this way

* GND pin of ADXL345 to one of the GND pin on the ESP32 development board
* VCC pin of ADXL345 to one of the 3v3 pin on the ESP32 development board
* SDA pin of ADXL345 to GPIO21 on the ESP32 development board
* SCL pin of ADXL345 to GPIO22 pin on the ESP32 development board