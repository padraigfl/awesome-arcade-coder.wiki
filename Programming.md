## Software only solution

If your objective is for the board to do something similar to its original intentions this is likely the most promising route. Via [LightyCoderDoodad](https://github.com/diggedypomme/LightyCoderDoodad/) it is possible to interface with the board directly via another device. So far work has focused on directly painting to the display and transmitting JS scripts to build out games.

If you wish to go beyond the scope of the original intentions of the board it is likely you will need to open it up and connect to a computer.

## Connecting to a computer

The board does not seem to have any data connections on the USB port so it must be programmed via the UART connections. 

The board also does not contain the circuitry to automatically go into programming mode. This can be done manually by shorting the GPIO0 pin (located at the bottom of the left edge) to ground. This only needs to be done for a short time while the board is turned on.

Looking at the back of the board, there are 6 pads at the bottom-left of the board. The pins seem to be unconnected other than TX, RX and ground. TX and RX are the labelled pads - pad 2 and 3 respectively. The final pad is ground.

Hook up a USB to UART adapter to the pins for programming.

### Programming Reset Hack

To aid with programming, you can create jumpers from the GPIO0 and EN pads (located at the bottom of the left edge) to any of the unused pads.

<img src="https://github.com/user-attachments/assets/b5929268-770f-43e6-926e-8a6e8ae2b07e" width="300" alt="Serial Hack" />

If using PlatformIO, you can set the option `upload_resetmethod = ck`. On your UART adapter, connect **RTS** to **EN** on the board and **DTR** to **GPIO0**. When uploading, PlatformIO will now automatically put the board into programming mode, and reset it afterwards.

_You may need to add the options `monitor_dtr = 0` and `monitor_rts = 0` so that you can use the serial monitor without it putting the board into programming mode?_

## Arduino IDE

The library at https://github.com/padraigfl/twsu-arcade-coder-esp32/tree/master/src is usable within Arduino IDE using the generic ESP32 Dev Module board. The library relies on several Arduino library commands and therefore cannot currently be used with ESP-IDF

## Circuit Python

> [!NOTE]
> The CircuitPython build used here is generic for the same chip as used in the Arcade Coder. There won't be any nice features or libraries that you may get with other boards.
>
> The ESP32 does not have support for the CIRCUITPY drive, so you will need to program using the REPL with a UART adapter, or with the web-based code editor.

1. Download the BIN file for the [ESP32-DevKitC-V4-WROOM-32E](https://circuitpython.org/board/espressif_esp32_devkitc_v4_wroom_32e/) CircuitPython board.
1. Connect a UART to USB adapter to your board ([see here](../connection)). You will need to put the board into programming mode before continuing by shorting GPIO0 to ground when turning on the board for a short while.
1. Find your UART adapter's serial port this will be `COM...` on Windows and `/dev/tty.usb...` on Linux/macOS.
1. Install [esptool](https://github.com/espressif/esptool)
1. Erase the board's flash using the following command:
   ```bash
   esptool.py -p [PORT] erase_flash
   ```
1. Flash the CircuitPython firmware:
   ```bash
   esptool.py -p [PORT] write_flash -z 0x0 adafruit-circuitpython-espressif_esp32_devkitc_v4_wroom_32e-en_GB-9.2.6.bin
   ```

[This guide](https://learn.adafruit.com/welcome-to-circuitpython/overview) is a good overview to getting started.

Use [this guide](https://learn.adafruit.com/getting-started-with-web-workflow-using-the-code-editor/overview) for setting up the web-based code editor, allowing wireless programming over Wi-Fi.

## Rust

@jake-walker has written a highly performant Rust library for the board at https://github.com/jake-walker/rs-arcade-coder This is the best reference point if you are wishing to adapt an existing library for another language.
