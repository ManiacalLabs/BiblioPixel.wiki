**NOTE: Python 2.7.x is REQUIRED. BiblioPixel is NOT 3.x compatible!**


With either installation method, it is recommended (but not necessary) to use [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/) to isolate the installation.

## Easy Installation

The easiest way to acquire BiblioPixel is using [pip](http://pip.readthedocs.org/en/latest/installing.html). If you don't already have pip the easiest way is to download and run [get-pip.py](https://bootstrap.pypa.io/get-pip.py). Then install BiblioPixel as follows:

```
sudo pip install BiblioPixel
#sudo not needed on Windows
```

This will automatically install the entire package and make it available to import from anywhere in python. However, this will not get you any example or testing scripts. Download from [GitHub](https://github.com/ManiacalLabs/BiblioPixel/archive/master.zip) to obtain all the extras.

## Manual Installation

Download the source package from [GitHub](https://github.com/ManiacalLabs/BiblioPixel/archive/master.zip) and unzip the contents. Inside of the package directory run the command:

```
sudo python setup.py install
#sudo not needed on Windows
```

BiblioPixel should now be available to import in your python script.

The source package also includes the following example/test scripts in the root directory:

* matrix_setup.py - For the [[Display Setup]] process with a matrix display.
* strip_setup.py - For the [[Display Setup]] process with a strip display.
* network_receiver_example.py - Example network receiver.
* network_sender_example.py - Example network sender.
* matrix_animations.py - A selection of animations for matrix displays.
* strip_animations.py - A selection of animations for strip displays.
* DeviceIDManager.py - Script for viewing and setting the device ID on the [AllPixel](http://maniacallabs.com/AllPixel)

## Requirements

While not absolutely needed for all scenarios, the following packages may be required:

* pillow - Used for the [[image|Image Module]] and [[DriverImageSequence]] modules.
* py-spidev - Used for [[DriverSPIBase]], [[DriverLPD8806]], and [[DriverWS2801]]. Provides direct SPI port access on the Raspberry Pi, BeagleBone Black, and similar. Not absolutely required but increases performance. __*Will not install on Windows or Mac OS! There is no SPI port available on such systems.*__
* pyserial - Used for [[DriverSerial]] to access serial (COM) ports.

These packages can be installed via:

```
sudo pip install pillow
sudo pip install spidev
sudo pip install pyserial
#sudo not needed on Windows
```

Or, to install everything at once, from the BiblioPixel package directory run:

```
sudo pip install -r requirements.txt
#sudo not needed on Windows
```

**Note 1: Many Linux systems will already have pyserial installed! _But_ it is likely not the correct version. Upgrade to the latest version with:**

```python
sudo pip install pyserial --upgrade
```

**Note 2: It is always possible to install these modules either direct from source or with installer packages. If you already had any of these libraries installed with pip and then install via another method, or vice-versa, then both will be installed and python may not pick up the correct version. If upgrading the module, either uninstall the original first or use the same method used to install it in the first place. Modules that came with python can be considered to have been installed using pip.**

On Windows, pillow may require some advanced development tools to be installed. If you are having trouble installing, try these [pre-compiled binaries](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pillow).

If running the above command under Windows or Mac OS, the *spidev* installation *will* fail. This is okay, as there are no SPI ports on such systems anyways.

#### tkinter

[[DriverVisualizer]] requires [tkinter](https://wiki.python.org/moin/TkInter) which is pre-installed with python in most situations, but does not come pre-installed on some versions of Linux. If you see the error:

```
ImportError: No module named _tkinter, please install the python-tk package
```

install tkinter with the following command:

```
sudo apt-get install python-tk
```
