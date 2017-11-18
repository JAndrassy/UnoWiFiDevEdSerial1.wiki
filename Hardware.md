Arduino Uno WiFi Developer Edition connects ATmega328 microcontroller to ESP8266 using additional on board UART chip SC16IS750. This additional UART is connected to Atmega as I2C device.

## I2C a.k.a. Wire a.k.a. TWI

TWI uses pins A4 and A5. This pins can't be used for analog readings on Uno WiFi even if the TWI is disabled. The connection to SC16IS750 disturbs the ADC.

##SC16IS750

SC16IS750 ([here as module](http://sandboxelectronics.com/?product=sc16is750-i2cspi-to-uart-bridge-module)) is an I2C device on board of Uno WiFi with address set to 0xAA, which converts to I2C address 0x48. It's UART (serial) connection connects to RX/TX of the ESP8266. 

SC16IS750 has GPIO pins connected to prominent pins of the ESP8266:
* GPIO0 to CH_EN pin
* GPIO1 to RSTB pin
* GPIO2 to GPIO0

GPIO3 of the SC16IS750 is connected to a relay which can turn off power to ESP8266. 

## Straight serial connection

To write an Atmega program received over WiFi into Atmega, the ESP must be connected to Atmega’s serial pins. For this to work there is a direct serial to serial connection on Uno WiFi Developer Edition. The electronic switch which connects this serial to serial is controlled with pin 4 of the ESP8266.

Pin GPIO4 of the ESP8266 is on Uno WiFi Dev Ed connected to an electronic switch which opens the direct serial communication between ATmega328 and ESP8266. The pin 4 must be changed to LOW to activate the serial line. 

The same effect has a hardware patch - [connecting the point TP_GPIOESP to ground](doc/TP_GPIOESP_GND.jpg)

![schema](doc/straightserial.jpg)

The hardware activation of the direct connection can help with serial flashing of esp firmware of seemingly 'bricked' Uno WiFi.

