# PSNino

PSNino is a small PlayStation 1 modchip for Arduino boards with an ATmega328 and for the ATtiny25, 45 and 85. The whole program is one sketch, `PSNino.ino`.

After power-on the chip waits 1.2 seconds, pulls the gate line low and sends the region string on the data line. It repeats this for as long as the console runs. The LED lights up during each injection.

## Pins

| Signal | Arduino Uno | ATmega328 (DIP) | ATtiny25/45/85 |
|---|---|---|---|
| Data | 8 | 14 | 7 (PB2) |
| Gate | 9 | 15 | 3 (PB4) |
| LED | 13 | 19 | 6 (PB1) |

## Build

1. Open `PSNino.ino` in the Arduino IDE.
2. Uncomment one line under "Chip select": `ARDUINO_BOARD` or `ATTINY`. The sketch doesn't compile without it.
3. Pick the region in `injectSCEx()`. `SCEE` (Europe) is active. For `SCEA` (USA) or `SCEI` (Japan), comment out the `SCEE` line and uncomment the other one. The `SCEA` line ends with a label that needs `//` in front of it.
4. Select your board and upload the sketch.

This is version 0.1 from 2018. Special thanks to the ATTYnee and PSNee developers.

## Support

If you like what I do, you can buy me a coffee*:

<p align="center">
  <a href="https://ko-fi.com/knutwurst"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-on%20Ko--fi-00BFA5?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support me on Ko-fi" width="380"></a>
</p>

<sub>*Any amount helps, even a small one. Your support shows me that people use this project and motivates me to keep developing it.</sub>
