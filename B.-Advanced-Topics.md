### Advanced Topics

Access Directly to the m_LED[] array in the FastLED library
One great feature of FastLED is that you have direct access to m_LED[] array of the pixels. However, all LEDMatrix libraries make this array private – so no access.
This library makes m_LED[] public (but it’s still in the class cLEDMatrixBase), so the call must be as follows:
```C
leds.m_LED[n] = CRGB::Red; //where n is the index into the LED strip.
or
leds.m_LED[leds.mXY(x,y)] = CRGB::Red;
```

#### Memory mapping in LEDMatrix_22

Below is a figure showing how the arrays are laid out. Leds[] is the CRGB (color) sized array that contains the entire LED matrix panel array. It is a 1-dimenion array, that is access through LEDMatrix functions in x,y coordinates. LEDMatrix’s leds[] array and FastLED’s m_led[] are equivalent. These are created in the cMatrixController() call in your sketch.

For multiplexing/banking, a new array, e_led[] is created in the EXTInit() function call in setup(). This creates an array the size of the length of the longest LED strip times the number of strips in a bank. So, up to for additional FastLED controllers are created. LEDMatrix maps array segments of leds[] into e_leds[] at each call to the show function.

**NOTE: The ExtInit() call REPLACES the FastLED.addLeds call. 
All initialization is performed by ExtInit()**
```c
leds.ExtInit(NUM_LEDS, NUM_BANKS, NUM_STRIPS, BRIGHTNESS);      // init params for Extender functions
```
Here is how the Extender Banking is segmented from the full LED matrix array:


<Figure 9 Array memory Schema (mapping)>


