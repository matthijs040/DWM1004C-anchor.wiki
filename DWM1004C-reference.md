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

Looking at the datasheet-given pinout for the DW1000 IC and a photo of the PCB we can definitively determine how the SPI is wired internally:

![DW1004C-below-shield](./imgs/below_shield.png)
In the above picture three distinct traces are visible running from the DW-IC in the centre to the STM32 on the left. Two in a pair at the top and one along the bottom.

![DW1000-IC-pinout](./imgs/DW1000_ic_pinout.png)

Using the reference mark shown in the silkscreen along the bottom left we can see that the pinout should be rotated 90* counterclockwise. 
This would make the top 2 pins SPI-MOSI and MISO from top to bottom.
The bottom directly connected pin is an interrupt/GPIO pin unrelated to SPI.
The clock pin does not seem to be connected.

When looking at configurations in Qorvo's example project for this hardware we can see that SPI pins are assigned to PA5, PA6 and PA7 in order of: SCK, MISO and MOSI respectively. 

This works with the alternate function mappings given in the l0 datasheet and the physical traces observed on the PCB.

I am still uncertain about the wiring and function of the chip select pin. It could be however that this pin is unused and a three wire system is used.

## SPI communication:

The DW1000 user manual specifies the data structures through which SPI is communicated. There is first a header that specifies a read|write request and register to read|write to.
This is then followed by a transaction block that contains the data. 

![SPI-comm-sequence](./imgs/spi_communication_sequence.png)

Note that in case of a write request no acknowledge seems to come from the client device.

![SPI-comm_header](./imgs/spi_communication_header.png)

The pull down of SPI-Clock-Select makes the DWM start listening for SPI headers. The simplest example of a communication sequence is shown below:

![SPI-communication example](./imgs/spi_communication_example_simple.png)

The only operation done by the SPI server device is a pulldown of the SPI-CS pin and 'transmission of a zero initialized byte'. Which can be done by a pulldown of the MOSI line.

## Configuration:

By default (just enabling the periphrials and their requisite clocks) The frequency value returned by the openCM API was 2097000, or 2.097 MHz. This might contain an upper or lower bound of error of the clock-rate as it is not quite a clean value.

By default (without re-routing clock signals for periphrials through software) this system clock is used for both SPI and I2c.