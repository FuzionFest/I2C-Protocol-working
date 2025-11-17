# I2C Protocol working with 7 segment display
```
#include <Wire.h>
#include <Adafruit_LEDBackpack.h>
#include <Adafruit_GFX.h>

Adafruit_7segment display = Adafruit_7segment();

void setup() {
  Wire.begin();
  display.begin(0x70); // Default I2C address
}

void loop() {
  for (int i = 0; i <= 9999; i++) {
    display.print(i);
    display.writeDisplay();
    delay(500);
  }
}
```
