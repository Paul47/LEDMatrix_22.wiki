B. Advanced Topics

### Advanced Topics

Access Directly to the m_LEDS[] array in the FastLED library
One great feature of FastLED is that you have direct access to m_LEDS[] array of the pixels. However, all LEDMatrix libraries make this array private – so no access.
This library makes m_LEDS[] public (but it’s still in the class cLEDMatrixBase), so the call must be as follows:
```C
leds.m_LEDS[n] = CRGB::Red; //where n is the index into the led strips.
or
leds.m_LEDS[leds.mXY(x,y)] = CRGB::Red;
```

#### Memory mapping in LEDMatrix_22

Below is a figure showing how the arrays are laid out. leds[] is the CRGB (color) sized array that contains the entire led matrix panel array. It is a 1-dimenion array, that is access through LEDMatrix functions in x,y coordinates. LEDMatrix’s leds[] array and FastLED’s m_leds[] are equivalent. These are created in the cMatrixController() call in your sketch.

For multiplexing/banking, a new array, e_leds[] is created in the .addleds(function call in setup(). This creates an array the size of the length of the longest led strips times the number of strips in a bank. So, up to for additional FastLED controllers are created. LEDMatrix maps array segments of leds[] into e_leds[] at each call to the show function.

**NOTE: The addleds() call REPLACES the FastLED.addleds call. 
All initialization is performed by addleds()**
```c
leds. addleds();      // init params for Extender functions
```
Here is how the Extender Banking is segmented from the full led matrix array:

<img src="https://github.com/Paul47/LEDMatrix_22/blob/main/wiki_images/image_6.png" width = "700">

<Figure 9 Array memory Schema (mapping)>

