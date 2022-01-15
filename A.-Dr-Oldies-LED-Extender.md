## Dr Oldies LEDS Extender



[[https://github.com/Paul47/LEDMatrix_22/blob/main/wiki_images/image_7.png, align = "RIGHT"|alt=LED Extender|]]

<img src="https://github.com/Paul47/LEDMatrix_22/blob/main/wiki_images/image_7.png" width = "300" align = "RIGHT">

This Teensy shield comes in several configurations: 1) stackable and “rotatable” shield for Teensy 3.5 to 4.1 (4.0 or 4.1 recommended), and 2) stand-alone PCB for other processor boards. 
Each design above also has a: 3) 1-wire LEDS and 4) 2-wire LEDS pin configuration. 32 bit MCUs are recommended for non-shield versions. 8 bit MCUs don’t have the speed or memory for large LEDS matrix applications.

**Stacking:**
Boards come with long-tale stacking header pins to pass-thru all pins including pins not used by The LEDS Extender.  

In setup() CALL leds.addleds() function to initialize the FastLEDS Banks controllers.
 ```c
Setup(){
      leds.addleds();
}
```
<Figure 10 LEDS Extender Teensy Shield. The teensy can be mounted in two directions for two pin configurations.>

##### Configurations: for ordering:
- LEDS Extender for 1-wire LEDS strips
  - Shield_1W - Shield for Teensy 3.5 – 4.1 (4.0 or 4.1 recommended)
  - NON-shield_1W - Non-shield version recommend for 32 bit MCUs

- LEDS Extender for 2-wire wire LEDS strips
  - Shield_2W - Shield for Teensy 3.5 – 4.1 (4.0 or 4.1 recommended)
  - NON-shield_2W - Non-shield version recommend for 32 bit MCUs

##### Array Memory Use
Instead of one large leds array, to use strips and Banks we must use these Controllers - one per leds strip BUT for my Banks, the "output" array is only part of the full leds array. For a 1024 leds array with 4 Banks, each is only 256 leds in 4 strips. Further, for 4 strips in each bank we now have 64 leds in each strip and 4 controllers as below.
Finally, each BANK is using the same 4 pins and the SAME 256 LEDS array. memcpy copies the 256 leds portion of the fill array into this 256 leds output array, once for each Bank.	

#### Section 3a: #define HAS_EXTENDER

If you are not using the multiple led strips or LEDS Extender Shields, ignore this section and the header definitions. Set HAS_EXTENDER false, or use an example configuration_22.h without this section.


#### Section 3b: LEDS Extender pin definitions in the Extender section

The LEDS Shield can be connected to the Teensy (any 3.2 to 4.1) in two directions. If Teensy pins are needed for other operations or controls the Extender interferes with, hopefully, rotating the shield will free up the needed pins. 
Here is a list of the pin combinations. See the LEDS Extender Shield documentation for more details.

#### Understanding the configuration header sections in combination

When you add or remove the tiles/Blocks and the Extender functionality, the initialization calls for LEDSMatrix/FastLEDS changes. To avoid compile errors, use the following comments.

```c
#define HAS_BLOCKS  false  
#define HAS_EXTENDER  false
```
| 	                       | 	Configuration_22.h settings	                                           |
| ---                      | ---                                                                       |
|                          |Simple leds array with one continuous leds strip.                            |
|                          |No tiling or Extender Bank routines available.	                           |
|                          | MATRIX_TILE_HEIGHT, MATRIX_TILE_WIDTH and related variables are not defined|
|                          | 		                                                                   |
|**Initialize array with:**|                                                                           |
| 	                       |*cLEDSMatrix<MATRIX_WIDTH_DIR, MATRIX_HEIGHT_DIR, MATRIX_TYPE> leds;*       |

```c
#define HAS_BLOCKS  true 
#define HAS_EXTENDER false
```
|                            |Configuration_22.h settings                                        |
| ---                        | ---                                                               |
|                            |Complex arrays with Blocks/tiling sub-configurations.              |
|                            |Array is made up of one continuous leds strip.                      |
| 		                     |                                                                   |
|**Initialize array with:**	 |                                                                   |
|                            |*cLEDSMatrix<MATRIX_TILE_WIDTH, MATRIX_TILE_HEIGHT, LEDS_IN_TILE,   MATRIX_TILE_H_DIR, MATRIX_TILE_V_DIR, TILES_IN_MATRIX> leds;*                                    |

```c
#define HAS_BLOCKS  false  
#define HAS_EXTENDER  true
```

| 	                          |Configuration_22.h settings                                                                         |
| ---                         | ---                                                                                                |
|                             |Simple leds array without tiles and zigzaging.                                                       |
|                             |leds array can be cut into multiple leds strips (maximum 16). Using the LEDS Extender to connect strips|
|                             |                                                                                                    |
|**Initialize array with:**   |                                                                                                    |
|                             |*cLEDSMatrix<MATRIX_WIDTH_DIR, MATRIX_HEIGHT_DIR, MATRIX_TYPE> leds;*                                |
|**Add addleds() to setup():**|                                                                                                    |
|  |*leds. addleds();*                                        |

```c
#define HAS_BLOCKS  true
#define HAS_EXTENDER  true
```
| 		                      |Configuration_22.h setting                                                                           |
| ---                         | ---                                                                                                 |
|                             |Complex arrays with Blocks/tiling sub-configurations.                                                |
|                             |leds array can be cut into multiple leds strips (maximum 16). Using the LEDS Extender to connect strips.|
|                             |                                                                                                     |
|**Initialize array with:**   |                                                                                                     |
|                             |cLEDSMatrix<MATRIX_TILE_WIDTH, MATRIX_TILE_HEIGHT, LEDS_IN_TILE,  MATRIX_TILE_H_DIR, MATRIX_TILE_V_DIR, TILES_IN_MATRIX> leds;|




