# IMU basics: read WHO_AM_I over SPI

Reads the identity register of an external SPI IMU once at start-up and prints it with `printf` over SWO.
The register address, 0x75, is the WHO_AM_I register of the InvenSense MPU-6500 / MPU-9250 family.

| | |
|---|---|
| Board | STM32F407G-DISC1 (STM32F407VG), 168 MHz |
| IMU bus | SPI2 master, mode 3 (CPOL high, CPHA second edge), 656 kbit/s |
| Pins | PB13 SCK, PC2 MISO, PB15 MOSI, PC1 chip select (GPIO) |
| Output | `printf` through ITM port 0 (SWO) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

- `main()` pulls PC1 low, sends `0x80 | 0x75` (bit 7 set means read), reads one byte and releases PC1.
- `printf("data 0x%x \n", data)` prints the byte. `_write()` is redirected to `ITM_SendChar()`, so the text
  goes out on the SWO pin instead of a UART.
- The main loop then counts `my_data` from 0 to 998 every 10 ms, a variable to watch in the debugger.

The project was generated from the board template, so it also initialises board peripherals it does not use
(the audio codec, the on-board accelerometer and the USB host port).

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Wire the IMU to the SPI2 pins above, then build and start a debug session.
3. In the debug configuration, enable Serial Wire Viewer with a core clock of 168 MHz, and open the
   SWV ITM Data Console on port 0 to see the printed register value.
