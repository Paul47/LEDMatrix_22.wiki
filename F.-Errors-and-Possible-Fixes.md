F. Errors and Possible Fixes

### Errors and Possible Fixes

##### NO DISPLAY when calling FastLED.show()
ALL calls to *FastLED.show()* MUST BE CHANGED TO the LEDMATRIX_22 function. For example: *leds.show()* since LEDMATRIX_22 handles all matrix permutations.

##### NO BRIGHTNESS CHANGE when calling FastLED.setBrightness(brightness)
ALL calls to *FastLED.setBrightness()* MUST BE CHANGED TO the LEDMATRIX_22 function. For example: *leds.setBrightness()* since LEDMATRIX_22 uses FastLED controllers. The controllers require a current brightness value when accessed.

##### Sparkles and pattern breakup (Dotstar and APA102)
Data transmission for 2-wire leds fail if strips are “too long.” Depending on your setup, this may be after 255, 144, or only 50 leds. Possible solutions:

**First – Be sure your GROUND is connected to the MCU, led strips, and the power supply solidly!**

- Try splitting you your data line and strip into 1 to 4 segments and using Banking.
- For long strings or large arrays, the best solution is to use my LED Extender shields to break down the array into multiple sets. 
- Use heavier data/clock wires (many Dupont jumpers wires are only 26 awg.)
- Use heavier power lines and “inject” addition power along the strips. 
Dimming at far end of strip
- Use heavier power lines and “inject” addition power along the strips. 

##### Redefined PROGMEM Error
 
This occurs as more fonts or bitmaps are included into LEDMatrix_21. For example glcdfont.c does this.
```c
#ifdef __AVR__
 #include <avr/io.h>
 #include <avr/pgmspace.h>
#elif defined(ESP8266)
 #include <pgmspace.h>
#else
    #ifdef PROGMEM              //remove redefinition warning
        #undef PROGMEM
    #endif
 #define PROGMEM
#endif
```
##### Report_Generator compile errors
 
This .cpp may cause compile errors in Visual Studio or VS Code when a new sln or proj is created. Simply REMOVE the .cpp from the editor's file explorer list (without deleting). It's in Source Files.

##### No leds light up!?!

First check that you are using the LEDMatrix_22 .show() function (example: leds.show();) in place of FastLED.show();. The new show() function handles tiling and the Extender Shield.

## Crashes - Handling Out of Bounds Index and Coordinates

### MCU crashes, (the THUNK from your speakers), or repeated reboots of your MCU is most likely caused by:

Setting out of bounds x or y coordinates
Calculating invalid indexes with mXY(x, y) 

### Good Practices to address the led array

LEDMatrix_22 handles all mapping of your led array such as tiles, zigzaging, and rotations.

	1. Never circumvent the library functions by adding color data directly from the leds[] array.
	2. Use LEDMAtrix_22's draw functions like drawPixel(), drawLine() and so on.
	3. To address the led array directly, use mXY().
	
### How LEDMatrix_22 Handles  Out of Bounds Errors

When LEDMatrix_22 creates your cLEDMatrix leds; array for NUM_LEDS, it actually creates the array of size CRGB NUM_LEDS+1. 

	1. Any out of bounds index is directed to leds[NUM_LEDS + 1] to avoid C code memory crashes.
	2. The boolean flag inBounds = true for valid  in-bounds addresses.
	3. The boolean flag inBounds = false for out of bounds array addresses 
	
### Example:
```c
cLEDMatrix leds;             //creates an array of NUM_LEDS (actually NUM_LEDS + 1)
CRGB* pleds = leds.cLED;   //pointer to your leds[] array to access directly
.
.
.
pleds[leds.mXY(sin8(x + _scale / 2), sin8(y + _scale / 2)] = color;
If ( ! inBounds) Serial.Print "x,y out of bounds error");
```
Alternately:
```c
Index = leds.mXY(sin8(x + _scale / 2), sin8(y + _scale / 2);
If (leds.inBounds){
	pleds[index] = color;
}
else{
	Serial.print ("debug: xy out of bounds error");
}
```