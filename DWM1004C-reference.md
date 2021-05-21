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

## SPI configuration:

The 1004C datasheet makes reference to the pins 5 and 6 that define the SPI mode.
The DWM1000 datasheet clarifies with the following 'mode table'.

![SPI-modes](./imgs/spi_modes.png)

The user manual reafferims this and mentions the option of writing these modes in OTP-memory. (paragraph 2.2.1.1)

To this time i have not yet found the data wires that the DWM uses to communicate between itself and the uC. I assume that these are wired to the SPI capable pins of the uC.

## SPI communication:

The DW1000 user manual specifies the data structures through which SPI is communicated. There is first a header that specifies a read|write request and register to read|write to.
This is then followed by a transaction block that contains the data. 

![SPI-modes](./imgs/spi_communication_sequence.png)

Note that in case of a write request no acknowledge seems to come from the client device.

![SPI-modes](./imgs/spi_communication_header.png)

The pull down of SPI-Clock-Select makes the DWM start listening for SPI headers. The simplest example of a communication sequence is shown below:

![SPI-communication example](./imgs/spi_communication_example_simple.png)

The only operation done by the SPI server device is a pulldown of the SPI-CS pin and 'transmission of a zero initialized byte'. Which can be done by a pulldown of the MOSI line.

## Configuration: