# class _bibliopixel.drivers.SPI.SPI_

SPI() is for controlling anything that can utilize the SPI interface available on devices like the Raspberry Pi. See [[SPI Setup]] for more details on connecting SPI hardware.

**Note:** SPI devices typically require root access in order to write to the SPI port. Any scripts using this class should be run with _sudo_.

Unlike the SPI drivers in BiblioPixel 2, there is a single SPI driver for all LED types.

#### \_\_init\_\_
(ledtype, num, dev='/dev/spidev0.0', interface='FILE', spi_speed=1, c_order = ChannelOrder.RGB, gamma=gamma.DEFAULT)

- **ledtype** - Type of LEDs connected. Valid options are APA102, LPD8806, WS2801, and WS281X (experimental). You can either pass a string or the bibliopixel.drivers.SPI.SPI_LEDTYPE enum.
- **num** - Number of pixels to be controlled.
- **dev** - The SPI device path to use. See [[SPI Setup]] for more details.
- **interface** - SPI interface handler to use. See [SPI Interfaces](#spi-interfaces) below for more details.
- **spi_speed** - The SPI speed, in MHz, to use when communicating with the strip. WS2801 requires 1Mhz and WS2812X requires 3.2MHz, do not change for these types.
- **c_order** - Optional: Channel order used by the attached display. Can be any of the six options in the ChannelOrder class. See [[Channel Order|Display-Setup#channel-order]] for more details.
- **gamma** - Optional: Set [[Gamma Correction]] for the output. The correct default gamma will automatically be chosen for each LED type if this value is not passed. Only use to override.


### SPI Interfaces

There are 3 different interfaces to SPI devices available:

- **FILE** - This default interface just accesses the SPI port as a file. It is the slowest but requires no extra dependencies and works for a low number of pixels with all but the WS281X.

- **PYDEV** - Uses the [python-spidev](https://pypi.python.org/pypi/spidev) library to access the SPI port. It works very well on the Raspberry Pi and is the recommended interface.

- **PERIPHERY** - Uses the [python-periphery](https://github.com/vsergeev/python-periphery) pure python library to access the SPI port via low level system calls. This interface has greater support for non-Pi devices like the BeagleBone or Orange Pi.
