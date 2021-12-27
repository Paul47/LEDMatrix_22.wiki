# LEDMatrix_2021 Manual

## Overview

The LEDMatrix_21 library is a **medium weight**, two-dimensional graphics library for LED matricies/arrays using FastLED. This is an update and enhancement of previous LEDMatrix libraries. In addition to drawing shapes, and text, this library expands image and animation handling to 24 bit color. Larger displays can be formed using tiles of LED strip/panels - to build one big matrix. New and enhanced feature include:

- 2-wire LEDs: APA102, Adafruit's DotStar, SK9822, HD1701, LPD8806, SM16716, WS2801.
- 1-wire Neomatrix LED strips and arrays (WS2812, etc.). 
- 24 bit color image and basic sprite display (no edge detection).
- Block save/restore to restore backgrounds.
- Transparent sprite drawing. (No boundary detection)
- Text, image, and sprite rotation in 90 deg increments.
- Option to read a XYTable_LookUp.h to replace slower, complex coordinate calculations. 
- An Arduino sketch utility to create the lookup table is included.
  - The lookup table option allows for irregularly shaped LED physical layouts. 
- A report generator to comfirm proper LED array mapping configuration.
- Method names now use Adafruit_GFX naming (for similar methods).

<img src="https://github.com/Paul47/LEDMatrix_21/blob/main/wiki_images/image_1.png" width="500">

- Along with a soon-to-be-release *Dr Oldies LED Extender shields*, 1-wire and 2-wire LED strips can be wired in multiple Banks to reduce LED strip length. The extender: 
  - Eliminates LED "sparkle" and flashing (a frustrating problem with 2-wire LED types) by reducing the number of LEDS needed in series.
  - With proper power supplies, and wiring, the Extender can support up to at least 256 LEDs per strip. That's 64,000 LEDs! A 32 bit MCU such as the Teensy 4.0/4.1 is required.
  - Multiplexes controller wiring, reducing pin count 1-wire or 2-wire LED strips. Up to 16 LED strips/panels with only 8 wires! (4 for 2 DATA + 2 CLOCK pins, and up to 4 more "enable" pins to switch between Banks of LED strips.
  - Voltage step up from 3.3v to 5v.
  - Isolates the MCU from the LED wiring. 

### Examples

**There are numerous examples in the examples folder. 

