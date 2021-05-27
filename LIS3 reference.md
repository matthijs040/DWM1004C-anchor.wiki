The default manner of interfacing with the LIS3 accelerometer is through I2C. While the IC itself also supports SPI it is not connected through internally.

The L0 uC has its I2C1 interface wired to the LIS3. This means that its portA pins 9 and 10 are wired through. These pins need the alternate function 1 to work as SCL and SDA respectively.

With the clock select set to the APB (Advanced Periphrial Bus) clock