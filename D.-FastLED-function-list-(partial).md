D. FastLED function list (partial)

### FastLED function list (partial)

These FastLED are relevant to the LEDMatrix_22 library and can add additional les control to your sketches. 


| 	FastLED.h 	 | 		 |
| --- | --- |
| 	void setBrightness(uint8_t scale) 	 | 	 Set the global brightness scaling  @param scale a 0-255 value for how much to scale all leds before writing them out	 |
| 	 uint8_t getBrightness() 	 | 	 Get the current global brightness setting  @returns the current global brightness value	 |
| 	inline void setMaxPowerInVoltsAndMilliamps(uint8_t volts, uint32_t milliamps) 	 | 	 Set the maximum power to be used, given in volts and milliamps.  @param volts - how many volts the leds are being driven at (usually 5)  @param milliamps - the maximum milliamps of power draw you want	 |
| 	 inline void setMaxPowerInMilliWatts(uint32_t milliwatts) 	 | 	 Set the maximum power to be used, given in milliwatts  @param milliwatts - the max power draw desired, in milliwatts	 |
| 	void show(uint8_t scale);	 | 	 Update all our controllers with the current led colors, using the passed in brightness  @param scale temporarily override the scale	 |
| 	 void show() { show(m_Scale); }	 | 	 Update all our controllers with the current led colors  	 |
| 	void clear(bool writeData = false);	 | 	 clear the leds, wiping the local array of data, optionally black out the leds as well  @param writeData whether or not to write out to the leds as well	 |
| 	 void clearData();	 | 	 clear out the local data array	 |
| 	void showColor(const struct CRGB & color, uint8_t scale);	 | 	 Set all leds on all controllers to the given color/scale  @param color what color to set the leds to  @param scale what brightness scale to show at	 |
| 	void showColor(const struct CRGB & color) 	 | 	 Set all leds on all controllers to the given color  @param color what color to set the leds to	 |
| 	 void delay(unsigned long ms);	 | 	 Delay for the given number of milliseconds. Provided to allow the library to be used on platforms  that don't have a delay function (to allow code to be more portable). Note: this will call show  constantly to drive the dithering engine (and will call show at least once).  @param ms the number of milliseconds to pause for	 |
| 	 void setTemperature(const struct CRGB & temp);	 | 	 Set a global color temperature. Sets the color temperature for all added led stripss, overriding whatever  previous color temperature those controllers may have had  @param temp A CRGB structure describing the color temperature	 |
| 	void setCorrection(const struct CRGB & correction);	 | 	 Set a global color correction. Sets the color correction for all added led stripss, overriding whatever previous color correction those controllers may have had.  @param correction A CRGB structure describing the color correction.  	 |
| 	 void setDither(uint8_t ditherMode = BINARY_DITHER);	 | 	 Set the dithering mode. Sets the dithering mode for all added led stripss, overriding whatever previous dithering option those controllers may have had.  @param ditherMode - what type of dithering to use, either BINARY_DITHER or DISABLE_DITHER	 |
| 	void setMaxRefreshRate(uint16_t refresh, bool constrain=false);	 | 	 Set the maximum refresh rate. This is global for all leds. Attempts to call show faster than this rate will simply wait. Note that the refresh rate defaults to the slowest refresh rate of all the leds added through addleds. If you wish to set/override this rate, be sure to call setMaxRefreshRate _after_ adding all of your leds.  @param refresh - maximum refresh rate in hz  @param constrain - constrain refresh rate to the slowest speed yet set	 |
| 	 void countFPS(int nFrames=25);	 | 	 Get the number of frames/second being written out  @returns the most recently computed FPS value	 |
| 	uint16_t getFPS() 	 | 	 Get how many controllers have been registered  @returns the number of controllers (strips) that have been added with addleds	 |
| 	int count();	 | 	 Get a reference to a registered controller  @returns a reference to the Nth controller	 |
| 	CLEDSController & operator[](int x);	 | 	 Get the number of leds in the first controller  @returns the number of leds in the first controller	 |
| 	int size() 	 | 	 Get a pointer to led data for the first controller  @returns pointer to the CRGB buffer for the first controller	 |
| 	 CRGB *leds() 	 | 		 |
| 	Controller.h	 | 		 |
| 	 CLEDSController() : m_Data(NULL), m_ColorCorrection(UncorrectedColor), m_ColorTemperature(UncorrectedTemperature), m_DitherMode(BINARY_DITHER), m_nleds(0) 	 | 	 create an leds controller object, add it to the chain of controllers	 |
| 	virtual void init() = 0;	 | 	initialize the led controller	 |
| 	virtual void clearleds(int nleds) 	 | 	Clear out/zero out the given number of leds.	 |
| 	void show(const struct CRGB *data, int nleds, uint8_t brightness) 	 | 	 show function w/integer brightness, will scale for color correction and temperature	 |
| 	 void showColor(const struct CRGB &data, int nleds, uint8_t brightness) 	 | 	 show function w/integer brightness, will scale for color correction and temperature	 |
| 	 void showleds(uint8_t brightness=255	 | 	 show function using the "attached to this controller" leds data  	 |
| 	 void showColor(const struct CRGB & data, uint8_t brightness=255) 	 | 	 show the given color on the led strips	 |
| 	static CLEDSController *head() { return m_pHead; }	 | 	 get the first led controller in the chain of controllers	 |
| 	CLEDSController *next() { return m_pNext; }	 | 	 get the next controller in the chain after this one. will return NULL at the end of the chain	 |
| 	 CLEDSController & setleds(CRGB *data, int nleds) 	 | 	 set the default array of leds to be used by this controller	 |
| 	 void clearledsData() 	 | 	 zero out the led data managed by this controller	 |
| 	virtual int size() { return m_nleds; }	 | 	 How many leds does this controller manage?	 |
| 	CRGB* leds() { return m_Data; }	 | 	 Pointer to the CRGB array for this controller	 |
| 	CRGB &operator[](int x) { return m_Data[x]; }	 | 	 Reference to the n'th item in the controller	 |

