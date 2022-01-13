### Errors and Possible Fixes

##### Sparkles and pattern breakup (Dotstar and APA102)
Data transmission for 2-wire leds fails if strips are “too long.” Depending on your setup, this may be after 255, 144, or only 50 leds. Possible solutions:

**First – Be sure your GROUND is connected to the MCU, LEDS strips, and the power supply solidly!**

- The best solution is to use my LEDS Extender shields to break down the array into multiple sets. 
- Use heavier data/clock wires (many Dupont jumpers wires are only 26 awg.)
- Use heavier power lines and “inject” addition power along the strips. 
Dimming at far end of strip
- Use heavier power lines and “inject” addition power along the strips. 

##### Redefined PROGMEM Error
 
This occurs as more fonts or bitmaps are included into LEDSMatrix_21. For example glcdfont.c does this.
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
?

