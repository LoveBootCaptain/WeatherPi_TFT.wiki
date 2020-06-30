## Hardware and wiring

> i wrote this app on a mac with PyCharm and tested it quite a while. since it uses only standard python3 modules and libraries 
it should work on nearly everything that can run python3 and pygame.

![PyCharm IDE by intelliJ jetbrains](https://user-images.githubusercontent.com/753562/85412428-d9e3cd00-b569-11ea-9917-32b360517446.jpg)

> this tutorial is basically for running it on a raspberry pi (zero, 1, 2, 3) and a TFT display which matches up 
with chips like the ones from adafruit. as long as it uses standard spi it should work with the new `dtoverlay`module
in the latest jessie versions of raspbian... i think there is no need for a custom kernel. it's just a little bit 
configuration.

> i tested it with following TFT's:
> * [TFT FeatherWing - 2.4" 320x240 Touchscreen For All Feathers](https://www.adafruit.com/products/3315)
> * [Adafruit 2.4" TFT LCD with Touchscreen Breakout w/MicroSD Socket - ILI9341](https://www.adafruit.com/product/2478)
> * adafruit TFT's with ili9341 driver
> * pimoroni hyperpixel4

> no configuration needed for:
> * official raspberry pi 7" display
> * any HDMI display
> * skip all the TFT setup parts

### wiring

![wiring](https://user-images.githubusercontent.com/753562/85412438-dc462700-b569-11ea-8a18-949523382be6.jpg)

* this should explain how to wire up your display

```
SDO (MISO) TFT Data Out SPI_MISO    = GPIO09
SDI (MOSI) TFT Data In  SPI_MOSI    = GPIO10
SCK TFT Clock           SPI_CLK     = GPIO11

CS TFT Chip Select      SPI_CE0_N   = GPIO08
D/C TFT Data / Command              = GPIO24

RESET Reset                         = GPIO23
 
GND Ground                          = GND
VCC 3V3 supply                      = +3V3 or 5V
```

* optional if you like to use the included PiButtons script
```
BUTTON 1    used for restart app    = GPIO19
BUTTON 2    used for shutdown pi    = GPIO26
```
* give you the option to put some function on a hardware button (like restart the WeatherPiTFT service, 
shutdown/reboot your Pi, change display brightness, etc.)
* feel free to add your own functions in `PiButtons.py`


## buy complete hardware kit

You can also buy a complete set and build it yourself from my friend Hartmut over at his shop
![AZ Touch PI0 Kit](https://hackster.imgix.net/uploads/attachments/1107444/az-touch_pi0_kit_PkTLQvy02c.jpg?auto=compress%2Cformat&w=740&h=555&fit=max)
 
> **[BUY HERE](https://www.hwhardsoft.de/english/projects/az-touch-pi0/)**