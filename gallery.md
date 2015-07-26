# SSD1331

![pic/ssd1331_uno.jpg](pic/ssd1331_uno.jpg)

Added to version 1.3: Support for SSD1331 OLEDS. Usually OLEDs with this controller are very small. The Ucglib logo does not fully fit on this 96x64 display. The picture shows the [WaveShare 96x64 OLED](http://www.wvshare.com/product/0.95inch-RGB-OLED-A.htm)

# ILI9163

![pic/ili9163_due.jpg](pic/ili9163_due.jpg)

A 128x128 TFT with ILI9163 controller connected to Arduino Due:
```
Ucglib_ILI9163_18x128x128_SWSPI ucg(/*sclk=*/ 7, /*data=*/ 6, /*cd=*/ 5 , /*cs=*/ 3, /*reset=*/ 4);
```
