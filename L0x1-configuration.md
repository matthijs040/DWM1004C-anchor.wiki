# Configuring the l0x1

The Uc in the DWM1004 is the L0x. It has SPI and I2c for communication with the DW1000 and LIS3 IC's respectively.
To enable this communication it first requires some internal configuration.

## configuration of the periphrial clocks with LibOpenCM3
Using the RCC-API of libopencm the clocks can be configured. A common interface of functions and types is shared accross the STM32 family, with specifics being guarded between the various generations and tiers of uC.



For the L0x1 specifically: 3 main clock signals exist from which to derive frequencies for periphrials:
* MSI, or the *Medium Speed Oscillator*: which is the initial clock from which both the system clock and periphrials are derived. It being to only clock that is enabled in the RCC_CR register. (The MSION and MSI_RDY bits set in the reset value)
<details>
    <summary> RCC_CR register</summary>
![SPI-communication example](./imgs/L0_RCC_CR.png)
</details>
