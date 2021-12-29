## Dr Oldies LED Extender

**This Extender is for 2-wire LEDS only. Leds with data and clock lines like the APA102**

<img src="https://github.com/Paul47/LEDMatrix_22/blob/main/wiki_images/image_7.png" width = "400" align = "RIGHT">

This Teensy shield comes in several configurations: 1) stackable and “rotatable” shield for Teensy 3.5 to 4.1 (4.0 or 4.1 recommended), and 2) stand-alone PCB for other processor boards. 
Each design above also has a: 3) 1-wire LED and 4) 2-wire LED pin configuration. 32 bit MCUs are recommended for non-shield versions. 8 bit MCUs don’t have the speed or memory for large LED matrix applications.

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
