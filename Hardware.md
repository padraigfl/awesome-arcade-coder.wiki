TODO:
- circuit diagrams: you can find KiCad sketches available at https://github.com/ColdFerrin/twsu-arcade-coder-pcb
- details on specifics for optimisations (e.g. brightness control, how many buttons can be pressed at once)
- a full breakdown of the input tracking process: @jake-walker has some great work done on this for single button input tracking at https://jake-walker.github.io/rs-arcade-coder/hardware/buttons/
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

Here is a rough approximation of the board layout following a format of ChannelNum_RGBNum (e.g. 2_13 will refer to the 2nd LED/button on the second row of the 3rd channel):

<table role="table" style="text-align: center;">
<tbody>
<tr>
<td rowspan="12">O</td>
<td>0_00</td>
<td>0_01</td>
<td>0_02</td>
<td>0_03</td>
<td>0_04</td>
<td>0_05</td>
<td>0_06</td>
<td>0_07</td>
<td>0_08</td>
<td>0_09</td>
<td>0_10</td>
<td>0_11</td>
<td rowspan="12">X</td>
</tr>
<tr>
<td>1_00</td>
<td>1_01</td>
<td>1_02</td>
<td>1_03</td>
<td>1_04</td>
<td>1_05</td>
<td>1_06</td>
<td>1_07</td>
<td>1_08</td>
<td>1_09</td>
<td>1_10</td>
<td>1_11</td>
</tr>
<tr>
<td>2_00</td>
<td>2_01</td>
<td>2_02</td>
<td>2_03</td>
<td>2_04</td>
<td>2_05</td>
<td>2_06</td>
<td>2_07</td>
<td>2_08</td>
<td>2_09</td>
<td>2_10</td>
<td>2_11</td>
</tr>
<tr>
<td>3_00</td>
<td>3_01</td>
<td>3_02</td>
<td>3_03</td>
<td>3_04</td>
<td>3_05</td>
<td>3_06</td>
<td>3_07</td>
<td>3_08</td>
<td>3_09</td>
<td>3_10</td>
<td>3_11</td>
</tr>
<tr>
<td>4_00</td>
<td>4_01</td>
<td>4_02</td>
<td>4_03</td>
<td>4_04</td>
<td>4_05</td>
<td>4_06</td>
<td>4_07</td>
<td>4_08</td>
<td>4_09</td>
<td>4_10</td>
<td>4_11</td>
</tr>
<tr>
<td>5_00</td>
<td>5_01</td>
<td>5_02</td>
<td>5_03</td>
<td>5_04</td>
<td>5_05</td>
<td>5_06</td>
<td>5_07</td>
<td>5_08</td>
<td>5_09</td>
<td>5_10</td>
<td>5_11</td>
</tr>
<tr>
<td>0_12</td>
<td>0_13</td>
<td>0_14</td>
<td>0_15</td>
<td>0_16</td>
<td>0_17</td>
<td>0_18</td>
<td>0_19</td>
<td>0_20</td>
<td>0_21</td>
<td>0_22</td>
<td>0_23</td>
</tr>
<tr>
<td>1_12</td>
<td>1_13</td>
<td>1_14</td>
<td>1_15</td>
<td>1_16</td>
<td>1_17</td>
<td>1_18</td>
<td>1_19</td>
<td>1_20</td>
<td>1_21</td>
<td>1_22</td>
<td>1_23</td>
</tr>
<tr>
<td>2_12</td>
<td>2_13</td>
<td>2_14</td>
<td>2_15</td>
<td>2_16</td>
<td>2_17</td>
<td>2_18</td>
<td>2_19</td>
<td>2_20</td>
<td>2_21</td>
<td>2_22</td>
<td>2_23</td>
</tr>
<tr>
<td>3_12</td>
<td>3_13</td>
<td>3_14</td>
<td>3_15</td>
<td>3_16</td>
<td>3_17</td>
<td>3_18</td>
<td>3_19</td>
<td>3_20</td>
<td>3_21</td>
<td>3_22</td>
<td>3_23</td>
</tr>
<tr>
<td>4_12</td>
<td>4_13</td>
<td>4_14</td>
<td>4_15</td>
<td>4_16</td>
<td>4_17</td>
<td>4_18</td>
<td>4_19</td>
<td>4_20</td>
<td>4_21</td>
<td>4_22</td>
<td>4_23</td>
</tr>
<tr>
<td>5_12</td>
<td>5_13</td>
<td>5_14</td>
<td>5_15</td>
<td>5_16</td>
<td>5_17</td>
<td>5_18</td>
<td>5_19</td>
<td>5_20</td>
<td>5_21</td>
<td>5_22</td>
<td>5_23</td>
</tr>
<tr>
<td colspan="6"></td>
<td colspan="2">Home Button</td>
<td colspan="6"></td>
</tr>
</tbody>
</table>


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

LED data is passed in in batches of 9 bytes at a time for each multiplexed channel. The data is passed into the daisy chained shift registers in the following format:

<table>
  <tr>
    <td>$\color{green}{\text{G11}}$</td>
    <td>$\color{green}{\text{G10}}$</td>
    <td>$\color{green}{\text{G09}}$</td>
    <td>$\color{green}{\text{G08}}$</td>
    <td>$\color{green}{\text{G07}}$</td>
    <td>$\color{green}{\text{G06}}$</td>
    <td>$\color{green}{\text{G05}}$</td>
    <td>$\color{green}{\text{G04}}$</td>
  </tr>
  <tr>
    <td>$\color{red}{\text{R11}}$</td>
    <td>$\color{red}{\text{R10}}$</td>
    <td>$\color{red}{\text{R09}}$</td>
    <td>$\color{red}{\text{R08}}$</td>
    <td>$\color{red}{\text{R07}}$</td>
    <td>$\color{red}{\text{R06}}$</td>
    <td>$\color{red}{\text{R05}}$</td>
    <td>$\color{red}{\text{R04}}$</td>
  </tr>
  <tr>
    <td>$\color{blue}{\text{B11}}$</td>
    <td>$\color{blue}{\text{B10}}$</td>
    <td>$\color{blue}{\text{B09}}$</td>
    <td>$\color{blue}{\text{B08}}$</td>
    <td>$\color{blue}{\text{B07}}$</td>
    <td>$\color{blue}{\text{B06}}$</td>
    <td>$\color{blue}{\text{B05}}$</td>
    <td>$\color{blue}{\text{B04}}$</td>
  </tr>
  <tr>
    <td>$\color{green}{\text{G03}}$</td>
    <td>$\color{green}{\text{G02}}$</td>
    <td>$\color{green}{\text{G01}}$</td>
    <td>$\color{green}{\text{G00}}$</td>
    <td>$\color{green}{\text{G15}}$</td>
    <td>$\color{green}{\text{G14}}$</td>
    <td>$\color{green}{\text{G13}}$</td>
    <td>$\color{green}{\text{G11}}$</td>
  </tr>
  <tr>
    <td>$\color{red}{\text{R03}}$</td>
    <td>$\color{red}{\text{R02}}$</td>
    <td>$\color{red}{\text{R01}}$</td>
    <td>$\color{red}{\text{R00}}$</td>
    <td>$\color{red}{\text{R15}}$</td>
    <td>$\color{red}{\text{R14}}$</td>
    <td>$\color{red}{\text{R13}}$</td>
    <td>$\color{red}{\text{R11}}$</td>
  </tr>
  <tr>
    <td>$\color{blue}{\text{B03}}$</td>
    <td>$\color{blue}{\text{B02}}$</td>
    <td>$\color{blue}{\text{B01}}$</td>
    <td>$\color{blue}{\text{B00}}$</td>
    <td>$\color{blue}{\text{B15}}$</td>
    <td>$\color{blue}{\text{B14}}$</td>
    <td>$\color{blue}{\text{B13}}$</td>
    <td>$\color{blue}{\text{B11}}$</td>
  </tr>
  <tr>
    <td>$\color{green}{\text{G23}}$</td>
    <td>$\color{green}{\text{G22}}$</td>
    <td>$\color{green}{\text{G21}}$</td>
    <td>$\color{green}{\text{G20}}$</td>
    <td>$\color{green}{\text{G19}}$</td>
    <td>$\color{green}{\text{G18}}$</td>
    <td>$\color{green}{\text{G17}}$</td>
    <td>$\color{green}{\text{G16}}$</td>
  </tr>
  <tr>
    <td>$\color{red}{\text{R23}}$</td>
    <td>$\color{red}{\text{R22}}$</td>
    <td>$\color{red}{\text{R21}}$</td>
    <td>$\color{red}{\text{R20}}$</td>
    <td>$\color{red}{\text{R19}}$</td>
    <td>$\color{red}{\text{R18}}$</td>
    <td>$\color{red}{\text{R17}}$</td>
    <td>$\color{red}{\text{R16}}$</td>
  </tr>
  <tr>
    <td>$\color{blue}{\text{B23}}$</td>
    <td>$\color{blue}{\text{B22}}$</td>
    <td>$\color{blue}{\text{B21}}$</td>
    <td>$\color{blue}{\text{B20}}$</td>
    <td>$\color{blue}{\text{B19}}$</td>
    <td>$\color{blue}{\text{B18}}$</td>
    <td>$\color{blue}{\text{B17}}$</td>
    <td>$\color{blue}{\text{B16}}$</td>
  </tr>
</table>

Brightness would be handled via PWM

## Button input handling

Button inputs are logged via the 6 input pins and some kind of circuit logic.
Via the 6 input pins it's possible to derive how many buttons in a group are pressed; combining this with a scan of a row with a single red pixel it's possible to spot pressed buttons via a deviation in the voltage logic. This was figured out somewhat flukily but can be seen in action via the `isButtonPressed` function [here](https://github.com/padraigfl/twsu-arcade-coder-esp32/blob/8c61137303c8fc7d3fa759624aabda9a7d6cbe24/src/TWSUArcadeCoder.cpp#L250).

## Accelerometer

The accelerometer uses a 2 pin I2C interface and can be seen implemented [here](https://github.com/ItsJustAGitHubMichealWhosGonnaSeeIt5Ppl/ArcadeCoder-Python/blob/main/accelerometer.py)