# LEDSMatrix_22 Manual
## Overview

*If you just want to jump directly into LEDMatrix_22 set up for your LED project, go to Section “5. Set up using configuration_22.h”*

The LEDSMatrix_22 library is a **medium weight**, two-dimensional graphics library for LEDS matrices/arrays using FastLEDS. This is an update and enhancement of previous LEDSMatrix libraries. In addition to drawing shapes, and text, this library expands image and animation handling to 24 bit color. Larger displays can be formed using tiles of LEDS strip/panels - to build one big matrix. New and enhanced feature include:

- 2-wire leds: APA102, Adafruit's DotStar, SK9822, HD1701, LPD8806, SM16716, WS2801.
- 1-wire Neomatrix LEDS strips and arrays (WS2812, etc.). 
- 24 bit color image and basic sprite display (no edge detection).
- Block save/restore to restore backgrounds.
- Transparent sprite drawing. (No boundary detection)
- Text, image, and sprite rotation in 90 deg increments.
- Option to read a XYTable_LookUp.h to replace slower, complex coordinate calculations. 
- An Arduino sketch utility to create the lookup table is included.
  - The lookup table option allows for irregularly shaped LEDS physical layouts. 
- A report generator to confirm proper LEDS array mapping configuration.
- Method names now use Adafruit_GFX naming (for similar methods).
<img src="https://github.com/Paul47/LEDMatrix_22/blob/main/wiki_images/image_7.png" width = "400" align = "RIGHT">

<img src="https://github.com/Paul47/LEDSMatrix_21/blob/main/wiki_images/image_0.png">

*Dr Oldies LEDS Extender shields*,
- Along with a soon-to-be-release *Dr Oldies LEDS Extender shields*, 1-wire and 2-wire LEDS strips can be wired in multiple Banks to reduce LEDS strip length. The extender: 
  - Eliminates LEDS "sparkle" and flashing (a frustrating problem with 2-wire LEDS types) by reducing the number of LEDS needed in series.
  - With proper power supplies, and wiring, the Extender can support up to at least 256 leds per strip. That's 64,000 leds! A 32 bit MCU such as the Teensy 4.0/4.1 is required.
  - Multiplexes controller wiring, reducing pin count 1-wire or 2-wire LEDS strips. Up to 16 LEDS strips/panels with only 8 wires! (4 for 2 DATA + 2 CLOCK pins, and up to 4 more "enable" pins to switch between Banks of LEDS strips.
  - Voltage step up from 3.3v to 5v.
  - Isolates the MCU from the LEDS wiring. 

### Examples

**There are numerous examples in the examples folder. 
