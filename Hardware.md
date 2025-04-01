TODO:
- circuit diagrams
- details on specifics for optimisations (e.g. brightness control, how many buttons can be pressed at once)
- a full breakdown of the input tracking process
- how to connect to a computer (see [this page](https://github.com/padraigfl/awesome-arcade-coder/wiki/Programming#programming-reset-hack) for some details currently)

## Features

- 144 RGB individually addressable LEDs
- 144 membrane buttons
- Accelerometer
- ESP32 microcontroller (capable of bluetooth and wifi)
- 1 digital button
- 2 rear status LEDs
- LiPo battery (charged via USB-C port)

## Components

- 1x ESP32-WROOM-32D
- 9x 74HC595 Shift Registers: for controlling LEDs
- 1x ICN2012 (similar to 74LS138) for multiplexing LED channels and processing membrane button inputs
- 1x SC7A20 Accelerometer

## Button/LED groupings

Only 24 buttons / RGB LEDs can be controlled at a time, via multiplexing across 6 channels we are able to track the full range of buttons and LEDs.
The groupings of both are the same and consist of `0+n` -> `0+n+12` and `60+n` -> `60+n+12` where n is one of `[0, 12, 24, 36, 48, 60]`

TODO: add visual explanation

## ESP32 Pinout

| GPIO | Component / Function                       |
|------|--------------------------------------------|
| 0 | exposed, required for bootloader mode |
| 1 | UART TX |
| 2    | Home button                   |
| 3 | UART RX |
| 4    | HC595 OE                                   |
| 5    | HC595 Data                               |
| 16   | HC595 Latch                              |
| 17   | HC595 Clock                              |
| 18   | ICN2012 A1                               |
| 19   | ICN2012 A0                               |
| 21   | ICN2012 A2                               |
| 22   | LED1                              |
| 23   | LED2                              |
| 25 | Unknown (possibly battery) |
| 26   | SC7A20: SDA     |
| 27   | SC7A20: SCL                               |
| 32   | Analog button data for rows 6 and 12 |
| 33   | Analog button data for rows 5 and 11                    |
| 34   | Analog button data for rows 4 and 10                    |
| 35   | Analog button data for rows 3 and 9                     |
| 36   | Analog button data for rows 2 and 8                     |
| 39   | Analog button data for rows 1 and 7                     |

## LED rendering

LED data is passed in in batches of 9 bytes at a time for each multiplexed channel. This data is sent in the following format

```
G11, G10, G09, G08, G07, G06, G05, G04,
R11, R10, R09, R08, R07, R06, R05, R04,
B11, B10, B09, B08, B07, B06, B05, B04,
G03, G02, G01, G00, G15, G14, G13, G11,
R03, R02, R01, R00, R15, R14, R13, R11,
B03, B02, B01, B00, B15, B14, B13, B11,
G23, G22, G21, G20, G19, G18, G17, G16
R23, R22, R21, R20, R19, R18, R17, R16
B23, B22, B21, B20, B19, B18, B17, B16
```

Brightness would be handled via PWM

## Button input handling

Button inputs are logged via the 6 input pins and some kind of circuit logic.
Via the 6 input pins it's possible to derive how many buttons in a group are pressed; combining this with a scan of a row with a single red pixel it's possible to spot pressed buttons via a deviation in the voltage logic. This was figured out somewhat flukily but can be seen in action via the `isButtonPressed` function [here](https://github.com/padraigfl/twsu-arcade-coder-esp32/blob/8c61137303c8fc7d3fa759624aabda9a7d6cbe24/src/TWSUArcadeCoder.cpp#L250).

## Accelerometer

The accelerometer uses a 2 pin I2C interface and can be seen implemented [here](https://github.com/ItsJustAGitHubMichealWhosGonnaSeeIt5Ppl/ArcadeCoder-Python/blob/main/accelerometer.py)