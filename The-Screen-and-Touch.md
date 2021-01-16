## Screen

ESP32 TouchDown uses an ILI9488 480*320 TFT screen. It is set up in 4-wire SPI mode. The ILI9488 is not connected to MISO (meaning you can't read from the screen) so the only pins that are used for SPI are:

* GPIO15 -> TFT_CS
* GPIO18 -> SPI Clock
* GPIO23 -> SDI (MOSI)

Furthermore the screen needs two more pins:

* GPIO2 -> DC_RS
* GPIO4 -> TFT_RESET

TFT_RESET is pretty self-explanatory. DC_RS is the Data/Command pin of the screen. Before sending something over SPI we need to tell the screen what we are sending. Data or a command. This is should be done by the library you use, but it might help to know what it is for. 

Speaking of libraries. For the display I like to use [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) by Bodmer. This is a well maintained and easy to use library. The only thing to keep in mind is that you have to change the `User_Setup.h` file to match that of your screen. An example configuration is included in this repository.

## Touch

The Touch Controller used is an FT6236. The FT6236 uses I2C and has address 0x38. The I2C pins on the ESP32 TouchDown are:

* GPIO21 -> I2C data
* GPIO22 -> I2C clock

The FT6236 also has an interrupt pin that can be used:

* GPIO27 -> IRQ

To make it easy to interface with it, I have created a library for it: [FT6236](https://github.com/DustinWatts/FT6236). Examples of how to use the library are included in the `Examples` folder. I've included comments in each example that hopefully show you how you can easily use the library.
