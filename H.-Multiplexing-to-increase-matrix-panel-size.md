## Multiplexing to increase matrix panel size

Several parameters limit the length of a 2-wire led strip, and thus the size of your matrix before sparkling and random pixilation occur. These include:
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

### Fast_LED multiple "controllers"

With FastLED you can break long strips into a number of shorter strips by creating multiple "controllers."
[More details here](https://github.com/FastLED/FastLED/wiki/Multiple-Controller-Examples)

### LEDMatrix_22 multiple "controllers"

LEDMatrix_22 combines one of these FastLED multiple controller schema with a hardware "Extender" board to expand the number of led strips with a minimum of MCU pins. This section explains the implementation. In the figure below, look at Bank 0. Using 1 to 4 FastLED controllers, we can send data and clock signals to to up to 4 corresponding led strips. This uses 2 data and 2 clock pins rather than 4 pairs (saving 4 pins). Without getting into the details yet, LEDMatrix_22 multiplexes the data and clock lines to that only one pair if data/clock pins synchronize with 1 led strip at a time.

This is a reduction of 8 pins to 4 pins.

Adding a 2-input AND gate chip, to the extender board allows multiple boards to be "stacked," into multiple Banks. This is done by utilizing the chip's enable pin to enable on Bank at a time.  So with 2 data, 2 clock, and any number of enable pins, led strips can be broken down into shorter lengths - reducing or eliminating led breakdown.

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
<img src="https://github.com/Paul47/LEDMatrix_21/blob/main/wiki_images/image_5.png" width = "800" align = "CENTER">



I.	Example Configurations and Sketches

## Examples

In the examples folder there are 3 types of examples
•	example XYTable_LookUp files
•	XYTable_LookUp16x16
•	XYTable_LookUp32x32
•	example_configuration files
•	1x144 led strip
•	8x8_LED_zigzag_Panel
•	16x16_2x2 tiles_zigzag_NO_extender
•	32x32_4x4_tiles_zigzag_4x4_extender
•	32x32_4x4_tiles_zigzag_NO_extender
•	examples (Sketches)
•	bitmaps_and_sprite_tests
•	bitmap_test
•	bitmap24_test
•	block_copy
•	sprites_test
•	Cylon_22
•	Cylon_strip
•	Extender test examples
•	flowingRainbow_22
•	fontTest
•	introduction
•	LEDMatrix_22
•	stepThruBasicFunctions
•	Table_Mark_Estes_LEDMatrix_22
•	test_configuration_1st
•	testBrightness2Failure
fontTest.ino
//fontTest.ino will run on any size panel

You can use Adafruit_GFX default and custom fonts with LEDMatrix_22. You can dowbload these fonts with the Adafruit library or ither web sites.

Using custom fonts can be confusing. This example shows how to include and use these fonts. One point to note is that AF default fonts x,y is in the upper left of the character. Custom foints x,y is in the lower left. Wrapping does not appear to work with all custom fonts.


    cFTest();   //This test creates a structure array to load an use multiple custom fonts.

    //fontTest(TomThumb, text);     //simple font test with a small font
    //textTest();                   //These two use the default font
    //printTest();

Introduction.ino
RUN LEDMatrix_22.ino 1ST TO TEST YOUR LED MATRIX PANEL HARDWARE AND SOFTWARE CONFIGURATION

This sketch introduces you to the numberous functions of this library. Here are the demo functions. These should work regardless of the size of your panel, but some may look odd if the panel is smaller than 16x16.
For 24 bit bitmapping and sprites see the sketches specific to those library functions. Don't try these until you have the basics down.


    Scottish_Flag
    canvasTest
    textTest
    invertTest
    printTest
    StepThru
    Cylon
    flowingRainbow

LEDMatrix_22.ino
Menu driven mapping tests for LEDMatrix_22 library

This sketch allows you to test the mapping of your matrix panel. These menu functions are available through the serial terminal. The general report is printed first so you can review your settings.

If your setting do not include tiling or the extender hardware, these choices will be disabled.

MOST PROBLEMS ARE CAUSED BY IMPROPER SETTINGS OF THE MATRIX PANEL, TILES/BLOCKS. OR EXTENER SETTINGS

Note: TT_numbers_Progmem.h is a small “Tom Thumb” character set file with only numbers to display 

MENU tiling and bank sequences.
    *Sketch functionality*
    Locate and exercise your matrix panel, Extender Banks and Strips.
    This is an interactive menu on serial monitor to select functions:
        If no blocks, menu stops after 'd' 
        If no Extender, menu stops after 'e' 
    
    a. We will report your configuration.
    b. Draw triangles in starting corner and each corner of matrix
    IF HAS_BLOCKS
    c.    Draw arrows in starting corners and centers of tiles
    d.    Light up each block/tile AND print the number of the Block in sequence
    IF HAS_EXTENDER
    e.    Light up each Bank and number in sequence
    f.    Light up each strips
    g. Display this MENU

testBrightness2Failure

APA102, DotStar and similar leds, are sensitive to receving data and passing it along a long strip of leds. The maximum limit is a combination of Brightness, speed (spi_Mhz) and frames per second (fps) for the best balance. Use this sketch to find that balance.

Count the number of brightness levels until your matrix panel leds breakup.
Adjust the speed (Mhz) and frames per second (fps) for the best balance.

Table_Mark_Estes_22
Mark Estes' Table code modified (yet again) to work with the LEDMatrix_22 library.
Steps through 113 patterns, and modifies the patterns on following passes.
With this library should be scalable to any size LED matrix panel.
However, not all patterns will be centered in both x and y for non-square panels.

Mods for LEDMatrix_22
Edited the short list to run through more interesting patterns.
Just a few global changes needed for example change class to leds.
Fixed bugs in #8 and #9 that caused lockup

Table.h
Split out variable and functions definitions to this header for clarity


Pattern control
Via the Arduino serial port, turn off line endings, and use 'n' and 'p' to change patterns 
or send '80' to jump to pattern 80 directly.

Table_Mark_Estes (previous version from marc merlin)
Mark Estes' Table code modified to work with just a matrix

Define BESTPATTERNS (Table.h)
Lets you see some of my favorite patterns given that the whole list is otherwise 113 patterns long :)

Video examples (from marc merlin)
* 64x64 with audio: https://photos.app.goo.gl/qLS14Ad6UzCng3Q23
* More 64x64 with audio: https://photos.app.goo.gl/syEPi7O97hgsWKb53
* My 32x24 panel compilation of my favorites patterns: https://www.youtube.com/watch?v=SSllLL5SGCg

Below is a demo of that code running on top of SmartMatrix::GFX:
![image](https://user-images.githubusercontent.com/1369412/54888844-266bc480-4e5e-11e9-904e-75f417a7d9d2.png 

