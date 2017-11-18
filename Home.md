## Arduino Uno WiFi (Developer Edition)

Arduino Uno WiFi Developer Edition is an Arduino UNO R3 with ESP8266 integrated on the board. It was developed and manufactured by Arduino.org. ["Getting started"](https://www.arduino.cc/en/Guide/ArduinoUnoWiFi) tutorial is now on the arduino.cc site.

ESP8266 is a ‘WiFi chip’  often used in combination with Arduino microcontrollers. Arduino Uno WiFi Developer Edition connects ATmega328 microcontroller to ESP8266 using additional on board UART chip SC16IS750 ([here as module](http://sandboxelectronics.com/?product=sc16is750-i2cspi-to-uart-bridge-module)). This additional UART - Serial1 is connected to Atmega as I2C device.

[UnoWiFiDevEdSerial1 library](https://github.com/jandrassy/UnoWiFiDevEdSerial1) creates a Serial1 object with SC16IS750 on Arduino Uno WiFi Developer Edition. This Serial1 enables to communicate with the on-board ESP8266 over it's serial interface. The included tool EspProxy enables accessing the on-board ESP8266 over USB for 'flashing' tools, IDE sketch upload or Serial Monitor.