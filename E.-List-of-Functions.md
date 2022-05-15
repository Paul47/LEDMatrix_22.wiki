E. List of Functions

## List of Functions

**All Arrays are Public**

In LEDMatrix_22 the led array struct CRGB pleds[] should be used for addressing color memory. However, both the FastLED array cLED[] and the LEDMatrix strip array are pubic for advanced programming.

To set up pleds[] for access, add the following to your sketch:

```c
//pleds[] and leds.cLED[] are equivalent. Use whichever you prefer
cLEDMatrix leds;
CRGB* pleds = leds.cLED;   //pointer to your leds[] array to access directly
```

**NOTE: The LEDMatrix_22 “show” (example: leds.show();) function to display the led buffer MUST BE USED in place of FatLED.show() or NO LEDs may light up! The new show function controls Tile, Banks and Extender features.**

 ```c
 struct CRGB *cLED;         //LEDMatrix_22 moved to public from protected
 struct CRGB* e_LEDS;           //Bank output array. Sized to longest led strips

 cLEDMatrixBase();
virtual uint32_t mXY(uint16_t x, uint16_t y)=0;
void SetLEDSArray(struct CRGB *pLEDS);  // Only used with externally defined led arrays
struct CRGB *operator[](int n);
struct CRGB &operator()(int16_t x, int16_t y);
struct CRGB &operator()(int16_t i);
int Size()  { return(m_WH); }
int Width() { return(m_Width);  }
int Height()  { return(m_Height); }
void HorizontalMirror(bool FullHeight = true);
void VerticalMirror();
void QuadrantMirror();
void QuadrantRotateMirror();
void TriangleTopMirror(bool FullHeight = true);
void TriangleBottomMirror(bool FullHeight = true);
void QuadrantTopTriangleMirror();
void QuadrantBottomTriangleMirror();
void drawPixel(int16_t x, int16_t y, CRGB Col);
void drawLine(int16_t x0, int16_t y0, int16_t x1, int16_t y1, CRGB Col);
void drawRectangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1, CRGB Col);
void drawCircle(int16_t xc, int16_t yc, uint16_t r, CRGB Col);
void drawFilledRectangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1, CRGB Col);
void drawFilledCircle(int16_t xc, int16_t yc, uint16_t r, CRGB Col);
```
================LEDMatrix_22 additions ============================
```c
CRGB getPixel(int16_t x, int16_t y);
void fadeAll(uint16_t value);
void fillScreen(CRGB color);
void drawTriangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1, int16_t x2, int16_t y2, CRGB color);
void drawFastVLine(int16_t x, int16_t y, int16_t h, CRGB color);
void drawFastHLine(int16_t x, int16_t y, int16_t w, CRGB color);
void drawFilledTriangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1, int16_t x2, int16_t y2, CRGB color);
void drawCircleHelper(int16_t x0, int16_t y0, int16_t r, uint8_t cornername, CRGB color);
void drawFillCircleHelper(int16_t x0, int16_t y0, int16_t r, uint8_t cornername, int16_t delta, CRGB color);
void drawRoundRect(int16_t x, int16_t y, int16_t w, int16_t h, int16_t r, CRGB color);
void drawFillRoundRect(int16_t x, int16_t y, int16_t w, int16_t h, int16_t r, CRGB color);
void clear();
void showColor(CRGB color);
void setBrightness(uint8_t bght);
```
-----------------------text-----------------------------------------
```c
void setCursor(int16_t x, int16_t y);
void setTextColor(CRGB c);
void setTextColor(CRGB c, CRGB bg);
void setTextSize(uint8_t s);
void setTextWrap(boolean w);
void setRotation(uint8_t r);
void cp437(boolean x=true);
void setFont(const GFXfont *f = NULL);
int16_t getCursorX(void) const;      // get current cursor position (get rotation safe maximum values)
int16_t getCursorY(void) const;
uint8_t getRotation(void) const;
void getTextBounds(char *string, int16_t x, int16_t y, int16_t *x1, int16_t *y1, uint16_t *w, uint16_t *h);
void getTextBounds(const __FlashStringHelper *s, int16_t x, int16_t y, int16_t *x1, int16_t *y1, uint16_t *w, uint16_t *h);
void drawChar(int16_t x, int16_t y, unsigned char c, CRGB color, CRGB bg, uint8_t size);
void write(char);
void print(char text[]);
void invertDisplay();
void invertSquare(int16_t x0, int16_t y0, int16_t x1, int16_t y1);
```
-----------------------------bitmaps ----------------------------------
```c
void drawBitmap(int16_t x, int16_t y, const uint8_t * bitmapName, int16_t w, int16_t h, CRGB color);
void drawBitmap(int16_t x, int16_t y, const uint8_t * bitmapName, int16_t w, int16_t h, CRGB color, CRGB bg);
void drawBitmap(int16_t x, int16_t y, uint8_t* bitmapName, int16_t w, int16_t h, CRGB color);
void drawBitmap(int16_t x, int16_t y, uint8_t* bitmapName, int16_t w, int16_t h, CRGB color, CRGB bg);
void drawXBitmap(int16_t x, int16_t y, const uint8_t* bitmapName, int16_t w, int16_t h, CRGB color);
```
=======LEDMatrix_22 additions - 24 bit full color bitmaps ==============
```c
void _bitmapZigzag(int16_t x, int16_t y, uint8_t i,  uint8_t j, int16_t w, boolean zigzag, CRGB col); 
void drawBitmap24(int16_t x, int16_t y, const long* bitmapName, int16_t w, int16_t h, boolean progMem, boolean zigzag, CRGB bg); 
void drawBitmap24(int16_t x, int16_t y, const long* bitmapName, int16_t w, int16_t h, CRGB bg);
```
 ========LEDMatrix_22 additions - 24 bit full color sprites =============   
 ```c
void spriteInit(uint8_t spriteNum, int16_t w, int16_t h, const long* bitmapName, boolean progMem, boolean zigzag);
void drawSprite(uint8_t spriteNum, int16_t x, int16_t y, CRGB bg);
void eraseSprite(uint8_t spriteNum, int16_t x1, int16_t y1, CRGB bg);
```
======LEDMatrix_22 additions - 24 bit full color screen block save-restore ====== 
```c
boolean blockInit(uint8_t blockNum, uint8_t w, uint8_t h);
boolean blockStore(uint8_t blockNum, int16_t x1, int16_t y1);
void blockRestore(uint8_t blockNum, int16_t x1, int16_t y1);
void blockRestore(uint8_t blockNum);
void freeBlock(uint8_t blockNum);
```
==============LEDMatrix_22  BANKS & EXTENDER hardware ======================
```c
void show();
void show(uint8_t gBrightness);
void show(uint8_t Bank, uint8_t gBrightness);
void show(uint8_t Bank1, uint8_t Bank2, uint8_t gBrightness);
void show(uint8_t Bank1, uint8_t Bank2, uint8_t Bank3, uint8_t gBrightness);
void addleds();
void defineBanks();
```
