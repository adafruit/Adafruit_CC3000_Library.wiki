# File: Adafruit_CC3000.h

This file contains the main material of the library, such as the Adafruit Client<sup>[link needed]</sup>, as well as general purpose methods needed for a functional WiFi shield.

## Constructor Summary

> **`Adafruit_CC3000`**`(uint8_t csPin, uint8_t irqPin, uint8_t vbatPin, uint8_t spispeed = SPI_CLOCK_DIVIDER, Print* cc3kPrinter = CC3K_DEFAULT_PRINTER)` <br>Creates a new instance of the shield using the given pin values.


## Class Summary

> `class `**<a href="Adafruit_CC3000_Client.h">`Adafruit_CC3000_Client`</a>**<sup>[link needed]</sup> <br>Class used to serve as a web client for the Arduino, able to make HTTP requests or POST requests.


## Function Summary

> `bool `**`begin`**`(uint8_t patchReq = 0, bool useSmartConfigData = false, const char *_deviceName = NULL)` <br>This function is used to initialize the board and should be called before any other functions or operations are executed. If the board is present and was successfully initialized, then this function will return true. If not, it will return a value equating to false.

> `bool `**`checkConnected`**`(void)` <br>Returns the state of the connection to a wireless Internet network. True, if a connection has been established. Otherwise, false.



