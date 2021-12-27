## Dr Oldies LED Extender

<img src="https://github.com/Paul47/LEDMatrix_21/blob/main/wiki_images/image_7.png" width = "400" align = "RIGHT">

This Teensy shield comes in several configurations: 1) stackable and “rotatable” shield for Teensy 3.5 to 4.1 (4.0 or 4.1 recommended), and 2) stand-alone PCB for other processor boards. 
Each design above also has a: 3) 1-wire LED and 4) 2-wire LED pin configuration. 32 bit MCUs are recommended for non-shield versions. * bit MCUs don’t have the speed or memory for large LED matrix applications.

**Stacking:**
Boards come with long-tale stacking header pins to pass-thru all pins including pins not used by The LED Extender.  

In setup() CALL leds.ExtInit() function to initialize the FastLED Banks controllers.
 ```c
leds.ExtInit(NUM_LEDS, NUM_BANKS, NUM_STRIPS, BRIGHTNESS);
```
<Figure 10 LED Extender Teensy Shield. The teensy can be mounted in two directions for two pin configurations.>

##### Configurations: for ordering:
- LED Extender for 1-wire LED strips
  - V1.0-Shield_1W - Shield for Teensy 3.5 – 4.1 (4.0 or 4.1 recommended)
  - V1.0-NON_1W - Non-shield version recommend for 32 bit MCUs

- LED Extender V1.0-2 for 2-wire wire LED strips
  - V1.0-Shield_2W - Shield for Teensy 3.5 – 4.1 (4.0 or 4.1 recommended)
  - V1.0-NON_2W - Non-shield version recommend for 32 bit MCUs

##### Array Memory Use
Instead of one large led array, to use strips and Banks we must use these Controllers - one per led strip BUT for my Banks, the "output" array is only part of the full led array. For a 1024 led array with 4 Banks, each is only 256 leds in 4 strips. Further, for 4 strips in each bank we now have 64 leds in each strip and 4 controllers as below.
Finally, each BANK is using the same 4 pins and the SAME 256 LED array. memcpy copies the 256 led portion of the fill array into this 256 led output array, once for each Bank.	

#### Section 3a: #define HAS_EXTENDER

If you are not using the LED Extender Shields, ignore this section and the header definitions. Set HAS_EXTENDER false, or use an example configuration_22.h without this section.


#### Section 3b: LED Extender pin definitions in the Extender section

The LED Shield can be connected to the Teensy (any 3.2 to 4.1) in two directions. If Teensy pins are needed for other operations or controls the Extender interferes with, hopefully, rotating the shield will free up the needed pins. 
Here is a list of the pin combinations. See the LED Extender Shield documentation for more details.

#### Understanding the configuration header sections in combination

When you add or remove the tiles/Blocks and the Extender functionality, the initialization calls for LEDMatrix/FastLED changes. To avoid compile errors, use the following comments.

```c
#define HAS_BLOCKS  false  
#define HAS_EXTENDER  false
```
| 	                       | 	Configuration_22.h settings	                                           |
| ---                      | ---                                                                       |
|                          |Simple led array with one continuous led strip.                            |
|                          |No tiling or Extender Bank routines available.	                           |
|                          | MATRIX_TILE_HEIGHT, MATRIX_TILE_WIDTH and related variables are not define|
|                          | 		                                                                   |
|**Initialize array with:**|                                                                           |
| 	                       |*cLEDMatrix<MATRIX_WIDTH_DIR, MATRIX_HEIGHT_DIR, MATRIX_TYPE> leds;*       |
| **Must comment out:**    |                                                                           |
| |*leds.ExtInit(NUM_LEDS, NUM_BANKS, NUM_STRIPS, BRIGHTNESS);*               |

```c
#define HAS_BLOCKS  true 
#define HAS_EXTENDER false
```
|                            |Configuration_22.h settings                                        |
| ---                        | ---                                                               |
|                            |Complex arrays with Blocks/tiling sub-configurations.              |
|                            |Array is made up of one continuous led strip.                      |
| 		                     |                                                                   |
|**Initialize array with:**	 |                                                                   |
|                            |*cLEDMatrix<MATRIX_TILE_WIDTH, MATRIX_TILE_HEIGHT, LEDS_IN_TILE,   MATRIX_TILE_H_DIR, MATRIX_TILE_V_DIR, TILES_IN_MATRIX> leds;*                                    |
|**Must comment out:**       |                                                                   |
|  	 | 	*leds.ExtInit(NUM_LEDS, NUM_BANKS, NUM_STRIPS, BRIGHTNESS);*	 |

```c
#define HAS_BLOCKS  false  
#define HAS_EXTENDER  true
```

| 	                          |Configuration_22.h settings                                                                         |
| ---                         | ---                                                                                                |
|                             |Simple led array without tiles and zigzaging.                                                       |
|                             |Led array can be cut into multiple led strips (maximum 16). Using the LED Extender to connect strips|
|                             |                                                                                                    |
|**Initialize array with:**   |                                                                                                    |
|                             |*cLEDMatrix<MATRIX_WIDTH_DIR, MATRIX_HEIGHT_DIR, MATRIX_TYPE> leds;*                                |
|**Add ExtInit() to setup():**|                                                                                                    |
|  |*leds.ExtInit(NUM_LEDS, NUM_BANKS, NUM_STRIPS, BRIGHTNESS);*                                        |

```c
#define HAS_BLOCKS  true
#define HAS_EXTENDER  true
```
| 		                      |Configuration_22.h setting                                                                           |
| ---                         | ---                                                                                                 |
|                             |Complex arrays with Blocks/tiling sub-configurations.                                                |
|                             |Led array can be cut into multiple led strips (maximum 16). Using the LED Extender to connect strips.|
|                             |                                                                                                     |
|**Initialize array with:**   |                                                                                                     |
|                             |cLEDMatrix<MATRIX_TILE_WIDTH, MATRIX_TILE_HEIGHT, LEDS_IN_TILE,  MATRIX_TILE_H_DIR, MATRIX_TILE_V_DIR, TILES_IN_MATRIX> leds;|
|**Add ExtInit() to setup():* |                                                                                                     |
|          |leds.ExtInit(NUM_LEDS, NUM_BANKS, NUM_STRIPS, BRIGHTNESS);                                           |

