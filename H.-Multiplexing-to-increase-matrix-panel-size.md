H. Multiplexing to increase matrix panel size

## Multiplexing to increase matrix panel size

Several parameters limit the length of a 2-wire led strips, and thus the size of your matrix before sparkling and random pixilation occur. These include:
- Length of the strip (obviously)
- Quality of the leds
- voltage drop along the 5 volt wires
  - wires too thin
  - power supply too small
  - one of more poor connections
- low voltage of the data and clock lines 
- Data transfer speed
- fps (frames per second) refresh rate
- led brightness

### Fast_LEDS multiple "controllers"

With FastLED you can break long strips into a number of shorter strips by creating multiple "controllers."
[More details here](https://github.com/FastLED/FastLED/wiki/Multiple-Controller-Examples)

### LEDMatrix_22 multiple "controllers"

LEDMatrix_22 combines one of these FastLED a 4 controller schema to address up to 4 data lines through "Banking." With a hardware "Extender" board to expand the number of led strips with a minimum of MCU pins you can address up to 16 data lines. This section explains the implementation. In the figure below, look at Bank 0. Using 1 to 4 FastLED controllers, we can send data and clock signals to to up to 4 corresponding led strips. This uses 2 data and 2 clock pins rather than 4 pairs (saving 4 pins). Without getting into the details yet, LEDMatrix_22 multiplexes the data and clock lines to that only one pair if data/clock pins synchronize with 1 led strips at a time.

This is a reduction of 8 pins to 4 pins.

Adding a 2-input AND gate chip, to the Extender board allows multiple boards to be "stacked," into multiple Banks. This is done by utilizing the chip's enable pin to enable on Bank at a time.  So with 2 data, 2 clock, and any number of enable pins, led strips can be broken down into shorter lengths - reducing or eliminating led breakdown.

Number of MCU pins versus strips supported using the Extender

| # data pins|# clock pins|# enable pins|led strips|pins saved |
| --- | --- | --- | --- | --- |
| 2 | 2| 0 | 4 strips | 4 |
| 2 | 2| 2 | 8 strips | 10 |
| 2 | 2| 3 | 12 strips |17 |
| 2 | 2| 4 | 16 strips |28 |
 
See the Section Dr Oldies LED Extender for more details.
|  | 
| --- |

<img src="https://github.com/Paul47/LEDMatrix_22/blob/main/wiki_images/image_3.png" width = "800" align = "CENTER">

