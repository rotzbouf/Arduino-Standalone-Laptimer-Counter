# Arduino-Standalone-Laptimer-Counter

[![CI](https://github.com/rotzbouf/Arduino-Standalone-Laptimer-Counter/actions/workflows/ci.yml/badge.svg)](https://github.com/rotzbouf/Arduino-Standalone-Laptimer-Counter/actions/workflows/ci.yml)

Arduino Standalone Laptimer/Counter

Parts  List:
  
  - 1x Arduino Mega
  - 1x LCD 20x4
  - 6x LED (red/yellow/green)
  - 6x Resistor 220 Ohm
  - 2x Resistor 47 Ohm
  - 2x Resistor 10k Ohm
  - 1x Potentiometer 10k Ohm
  - 2x Fork Light Sensor TCST 2103
  - 2x Pushbuttons
  
Current Features:
 - Starting Lights with random timer
 - Early Start Detection
 - Laptime / Bestlap per Slot shown on LCD
 - Track Record saved on EEPROM
 - Pushbuttons for "Start Race" and "Clear EEPROM"
 - LCD Display to show Lapcount / Laptime / Bestlap
 
## Wiring

The wiring schematic is also in the repo:

![Wiring schematic](schematic.png)

## Build & Upload

With the Arduino IDE: open `Slotcar_StartLight.ino`, install the *LiquidCrystal* library, select **Arduino Mega** and upload.

With [arduino-cli](https://arduino.github.io/arduino-cli/) (same steps as the CI):

```sh
arduino-cli core install arduino:avr
arduino-cli lib install LiquidCrystal
mkdir -p build/Slotcar_StartLight && cp Slotcar_StartLight.ino build/Slotcar_StartLight/
arduino-cli compile --fqbn arduino:avr:mega build/Slotcar_StartLight
arduino-cli upload  --fqbn arduino:avr:mega -p <PORT> build/Slotcar_StartLight
```
