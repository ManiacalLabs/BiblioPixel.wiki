# class _bibliopixel.drivers.SPI.SPI_

SPI() is for controlling anything that can utilize the SPI interface available on devices like the Raspberry Pi. See [[SPI Setup]] for more details on connecting SPI hardware.

**Note:** SPI devices typically require root access in order to write to the SPI port. Any scripts using this class should be run with _sudo_.

Unlike the SPI drivers in BiblioPixel 2, there is a single SPI driver for all LED types.

#### `\_\_init\_\_
(ledtype, num, dev='/dev/spidev0.0', interface='FILE', spi_speed=1, c_order = ChannelOrder.RGB, gamma=gamma.DEFAULT)`

- **ledtype** - Type of LEDs connected. See [LED Types](Serial#led-types).
- **num** - Number of pixels to be controlled.
- **dev** - The SPI device path to use. See [[SPI Setup]] for more details.
- **interface** - SPI interface handler to use. See [SPI Interfaces](#spi-interfaces) below for more details.
- **spi_speed** - The SPI speed, in MHz, to use when communicating with the strip. WS2801 requires 1Mhz and WS2812X requires 3.2MHz, do not change for these types.
- **c_order** - Optional: Channel order used by the attached display. Can be any of the six options in the ChannelOrder class. See [[Channel Order|Display-Setup#channel-order]] for more details.
- **gamma** - Optional: Set [[Gamma Correction]] for the output. The correct default gamma will automatically be chosen for each LED type if this value is not passed. Only use to override.


### Communicating with SPI

There are three different ways that BiblioPixel can communicate with SPI.

- **FILE** - This is the default interface: it accesses the SPI port as a Unix-style file. This mechanism requires no external dependencies, so it's suitable for any machine, and it's the fastest - but you cannot set the SPI speed, and you cannot control either WS281X or WS2801 strips.

- **PERIPHERY** - Uses the [python-periphery](https://github.com/vsergeev/python-periphery) pure python library to access the SPI port via low level system calls. This interface has greater support for non-Pi devices like the BeagleBone or Orange Pi.

- **PYDEV** - Uses the [python-spidev](https://pypi.python.org/pypi/spidev) library to access the SPI port. This is the official Raspberry Pi driver but is now old and not recommended unless you can't use any of the others.

### Notes

FILE seems to be the fastest because there's only 1 syscall per message, and that is written into a file without extra function calls.

All three interfaces drivers use the *nix interface for spi: /dev/spidevX.Y, so they send data at exactly the same speed (which may changed by the speed of the bus).

WS281X: There's a limit [what is that limit?] to the number of LEDs on this strip in all these 3 implementations: it is a result of the spi abuse [what is that?]. 

Currently no workaround exist for that and the PIWS281x driver should be recommended on RPis [link to where to get that driver?  Is there such a driver for non-RPs?]

WS2801: only works at 1MHz SPI speed.