C. Using const variables instead of #defines

### Using constant variables instead of #defines

##### #define compiler errors
Previous LEDMatrix versions and FastLED used (required) #defined constants like #define NUM_LEDS to configure the led matrix panel. In LEDMatrix_22 the configuration definitions for HAS_BLOCKS and HAS_EXTENDER are optional. In fact, they may not even be defined if these sections of the configuration_22.h file are deleted. This can cause compiler errors. For example when MATRIX_TILE_HEIGHT is not defined because HAS_BLOCKS is false.

##### Side stepping this issue

Using constant variables (see the table below) instead of #defines eliminates complier errors if defines are not instantiated (for example when MATRIX_TILE_HEIGHT is not defined because HAS_BLOCKS is false).  LEDMatrix_22 declares a set of constant variable with similar names. These default to zero if their corresponding HAS_BLOCKS and/or HAS_EXTENDER are not defined or set to false.

For example: If HAS_BLOCKS is not defined or HAS_BLOCKS = false, MATRIX_TILE_HEIGHT is not defined and will cause a compiler error in present ANYWHERE in your sketch. In this case use leds.tileHeight in your code instead of MATRIX_TILE_HEIGHT. ”c.” is the class name you used to configure the library. In the examples this is leds. So the variable is leds.tileHeight. The variable leds.tileHeight = 0 by default if Blocks are not Enabled. No complier errors will occur and loops over leds.tileHeight rather than MATRIX_TILE_HEIGHT are skipped. 

You can test for these cases and handle the condition as needed.

##### FastLED #defined constants – more flexible programming

FastLED requires most matrix parameters to be #defined rather than declared. This is primarily for speed.
This can make programming more complicated when you want to use these parameters in you code.
LEDMatrix_22 creates GLOBAL CONSTANT VARIABLES for each of these matrix defines. With the popularity of 32 bit 
MCUs like Teensy, using constant variables are not as critical to speed loss as 8 bit MCUs like Arduino UNO. 
While you cannot change the values of these constants, I recommend your use these rather than the defined tokens unless speed is an issue. Here are the constant variable alias for each defined one. 


List of all definitions describing the matrix panel

**USING VARIABLES INSTEAD OF DEFINITIONS DURING CODING REMOVES undefined ERRORS and confusing #if....#endif brackets**

"c." is the user defined class such as "leds."

|     Variable        | #defines      |      Settings 
| --- | --- | --- |
| **Matrix Panel**    | 
| c.matrixWidth       | MATRIX_WIDTH  | former LEDMatrix use negative value for rev 
| c.matriHeight       | MATRIX_HEIGHT | former LEDMatrix use negative value for rev 
| c.matrixType        | MATRIX_TYPE   | HORIZONTAL_MATRIX, VERTICAL_MATRIX, 
|                     |               | HORIZONTAL_ZIGZAG_MATRIX, VERTICAL_ZIGZAG_M 
|                     |               | **what direction does the FIRST row of leds flow? 
| c.ledsHrorizDir      | LEDS_HORIZ_DIR     | LEFT_2_RIGHT, RIGHT_2_LEFT 
| c.ledsVertDir        | LEDS_VERT_DIR      | BOTTOM.UP, TOP_DOWN 
|                     |               
| **TilesBlocks**     |               
| c.tileWidth         | MATRIX_TILE_WIDTH   | width of EACH MATRIX "cell" (not total across the entire panel 
| c.tileHeight        | MATRIX_TILE_HEIGHT  | height of each matrix "cell" 
| c.tilesPerRow       | MATRIX_TILE_H       | number of matrices arranged horizontally 
| c.tilesPerCol       | MATRIX_TILE_V       | number of matrices arranged vertically 
| c.tileledsFlow      | LEDS_IN_TILE        | HORIZONTAL_MATRIX, VERTICAL_MATRIX, 
|                     |                     | HORIZONTAL_ZIGZAG_MATRIX, VERTICAL_ZIGZAG_MATRIX 
| c.tileFlow          | TILES_IN_MATRIX     | HORIZONTAL_BLOCKS, VERTICAL_BLOCKS, 
|                     |                     | HORIZONTAL_ZIGZAG_BLOCKS, VERTICAL_ZIGZAG_BLOCKS 
| c.tileledsHorizDir   | LEDS_HORIZ_DIR      | LEFT_2_RIGHT, RIGHT_2_LEFT
| c.tileledsVertDir    | LEDS_VERT_DIR       | BOTTOM_UP, TOP_DOWN 
|                     |                     |  
| **Extender**        |                     |  
| c.numBanks          | NUM_BANKS           | 1 to 4 extender "banks" 
| c.stripsPerBank     | STRIPS_PER_BANK     | 1 or more but 4 strips per Bank is the most 
| c.ledsPerBank       | LEDS_PER_BANK       | equally split the total number of leds across 
| c.ledsPerStrip      | LEDS_PER_STRIP      | number of leds in each continuous string 

