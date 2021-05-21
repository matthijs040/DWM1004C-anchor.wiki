# DWM reference

The DWM chip is a multi-chip PCB. Containing an UWB modem, stm32-L0 uC and accelerometer IC.
This page will go over how to wire it and the internal connections it has between the uC and its periphrials.

## outside wiring

For quickly testing the board I wired it as shown in a reference design from the datasheet:
![Pinout](./imgs/pinout.png)
Note that when uploading using OpenOCD connecting nRST is not required. This was handy in my case since the RST pin of my USB-programmer was not inverted.

## internal connections

beneath the RF shield are internal connections that wire the accelerometer and UWB modem to the uC.

The only out-of-the-box wired connection is the i2c connection to the LIS3DH accelerometer. The SPI link has to be wired through externally. (?)

![Pinout](./imgs/pin_functions.png)

The datasheet has the following notes with this pin configuration:
* The accelerometer I2C read address is 0x33.
* The STM MCU PB1 controls the reset pin of the DW1000.
* DW1000’s GPIOs 5,6 control the DW1000 SPI mode configuration. Within the DWM1004C module, those GPIOs
are unconnected and will be internally pulled down in the DW1000 IC. Consequently, the DW1000 SPI block will
be set to mode 0. For more details, please refer to DW1000 data sheet.