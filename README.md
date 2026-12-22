# Rocket Motor Test Stand (V1)

Arduino code for a static test stand that measures the thrust of model rocket motors. Pressing the button starts a 5 second countdown, fires the igniter through a relay, and logs time and thrust to a CSV file on an SD card.

Full write-up: [dskelley.com/rocketteststand-v1.html](https://www.dskelley.com/rocketteststand-v1.html)

**Status:** this stand was destroyed in a test, along with its SD card. [Version 2](https://www.dskelley.com/rocketteststand-v2.html) is in progress.

## Parts
- [Arduino Nano](https://www.amazon.com/gp/product/B0713XK923)
- [SD card reader](https://www.amazon.com/gp/product/B07BJ2P6X6)
- [Load cell and HX711 amplifier](https://www.amazon.com/gp/product/B075B68PML) (I used a 10 kg cell)
- [Relay](https://www.amazon.com/gp/product/B06XHJ2PBJ)
- Push button and RGB LED

## Wiring
| Part | Arduino pin |
|---|---|
| HX711 DT / SCK | 2 / 3 |
| SD card CS | 4 |
| SD card MOSI / MISO / CLK | 11 / 12 / 13 |
| Launch button | 5 |
| Igniter relay | 6 |
| RGB LED red / green / blue | 7 / 8 / 9 |

## Setup
1. Install the included `HX711.zip` library in the Arduino IDE.
2. Set `calibration_factor` for your own load cell. Readings are in grams.
3. Set the HX711 to 80 samples per second. Most boards ship at 10, which is too slow for a short burn.

## License
The sketch is free to use, change and share for non-commercial purposes: [PolyForm Noncommercial 1.0.0](LICENSE.md).

`HX711.zip` is [bogde's HX711 library](https://github.com/bogde/HX711), not my work. This copy is under GPL-2.0, and its license is inside the zip.
