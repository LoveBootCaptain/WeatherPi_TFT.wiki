# Welcome to WeatherPi_TFT

WeatherPi_TFT is a weather display for a raspberry pi and and nearly every display you could connect to your Pi.

> written with love, pygame and python3.7

That actually means it supports HDMI, SPI, DPI, TFT, LCD or AOLED Displays as long as you can get your Pi's output through that display.

The latest stable Raspberry Pi OS (previously called Raspbian) from May 2020 contains all necessary python packages preinstalled as long as you choose to burn your SD card or USB boot devices as long as you choose "Raspberry Pi OS (32-bit) with desktop and recommended software" and not the stripped down or "lite" version. (maybe it works - but I never tested it with the lite image -> ToDo)

It was initially developed for adafruit's featherwing TFT ili9341 display.

**UPDATE**

WeatherPi_TFT now runs on every display size... from the smallest 128x128, 128x160, 240x320, 320x480, 480x640, 480x720, 
480x800 (pimoroni hyperpixel4 or official Raspberry Pi 7" Touchscreen Display), 720x720 (pimoroni hyperpixel4 square) 
and above. WeatherPiTFT will always be shown in portrait mode but it also works on a landscape configured display 
(but still in 3x4 centred on your display). The images have a size of 1000x1000px so it should work even on HD monitors
without lost of weather image quality.

**comes with 2 themes (default and darcula styled)**


<a href="https://user-images.githubusercontent.com/753562/85412434-db14fa00-b569-11ea-8078-49ec3ea7b1f9.png"><img src="https://user-images.githubusercontent.com/753562/85412434-db14fa00-b569-11ea-8078-49ec3ea7b1f9.png" alt="WeatherPi_TFT" width="40%" ></a>
<a href="https://user-images.githubusercontent.com/753562/85412436-dbad9080-b569-11ea-91e9-574c402e3982.png"><img src="https://user-images.githubusercontent.com/753562/85412436-dbad9080-b569-11ea-91e9-574c402e3982.png" alt="WeatherPi_TFT" width="40%" ></a>


Working on @pimoroni HyperPixel4 Display and a Raspberry Pi 3 B+

<a href="https://user-images.githubusercontent.com/753562/85412425-d9e3cd00-b569-11ea-9a87-57c09a9328d0.jpg"><img src="https://user-images.githubusercontent.com/753562/85412425-d9e3cd00-b569-11ea-9a87-57c09a9328d0.jpg" width="50%" ></a>

Working on @HWHardsoft AZ-Touch-Pi0-Weather with ili9341 Display and a Raspberry Pi Zero W

<a href="https://user-images.githubusercontent.com/753562/85412421-d8b2a000-b569-11ea-84a9-902f4a935fff.jpg"><img src="https://user-images.githubusercontent.com/753562/85412421-d8b2a000-b569-11ea-84a9-902f4a935fff.jpg" width="50%" ></a>

## so it all began
<a href="https://user-images.githubusercontent.com/753562/85412418-d81a0980-b569-11ea-91d5-67841ebd0532.jpg"><img src="https://user-images.githubusercontent.com/753562/85412418-d81a0980-b569-11ea-91d5-67841ebd0532.jpg" alt="Hardware" width="50%" ></a>

OLD Pics before AA

<a href="https://user-images.githubusercontent.com/753562/85412433-db14fa00-b569-11ea-96c8-77698f12156c.gif"><img src="https://user-images.githubusercontent.com/753562/85412433-db14fa00-b569-11ea-96c8-77698f12156c.gif" alt="Hardware" width="50%" ></a>

## weather icons in 1000x1000px
thx @erikflowers for his [awesome weather-icons](https://github.com/erikflowers/weather-icons)

>I colored them and put a little glitter on it :)

![Weather Icons](https://user-images.githubusercontent.com/753562/85412432-db14fa00-b569-11ea-9fa4-f240a9c1e220.gif)

## icons for moonphases
moon phase rendering: credits to @miyaichi for his [awesome fork](https://github.com/miyaichi/WeatherPi)

## developed with PyCharm
> i wrote this app on a mac with PyCharm and tested it quite a while. since it uses only standard python3 modules and libraries 
it should work on nearly everything that can run python3 and pygame.

![PyCharm IDE by intelliJ jetbrains](https://user-images.githubusercontent.com/753562/85412428-d9e3cd00-b569-11ea-9917-32b360517446.jpg)
![PyCharm IDE by intelliJ jetbrains](https://user-images.githubusercontent.com/753562/85412410-d5b7af80-b569-11ea-8b2f-d8ce94099785.jpg)