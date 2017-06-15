The `bibliopixel` command line program.
==================

The program `bibliopixel` is the command line front end to BiblioPixel, the LED
control system.

You can use `bibliopixel` to run demos or your own projects, to set and get
defaults for projects, or to discover hardware devices attached to your
computer.


Basic usage of `bibliopixel`.
----

The `bibliopixel` program is installed automatically when the BiblioPixel system is installed
and can be executed from the command line by typing `bibliopixel <command>`
and hitting return.

The possible commands at this writing are `all_pixel`, `devices`, `demo`,
`help`, and `run` and they fit into four categories:

* Project: `bibliopixel run` runs BiblioPixel projects.

* Demo: `bibliopixel demo` runs premade demos in your browser.

* Hardware: `bibliopixel all_pixel` and `bibliopixel devices` discover and list devices.

* Help: `bibliopixel help` gives detailed instructions for each command.


Project commands
----

For more information about projects, see [here](Projects.md).

There are two Project commands: `run` and `clear_cache`.

----

`bibliopixel run <project file>`

Runs a project found in a file.  You can use

* Files in to your current directory (e.g. `bibliopixel run flashy.json`)
* Files relative to your current directory (e.g. `bibliopixel run ../tricks/magic.json`)
* Absolute paths (e.g. `bibliopixel run /home/stuff/black.json`)
* User-relative paths (e.g. `bibliopixel run ~/my-lites.json`)
* Web paths (e.g. `bibliopixel run https://github.com/ManiacalLabs/BiblioPixel/blob/dev/test/project.json`)

---

`bibliopixel clear_cache`

Clears the gitty cache of Python projects downloaded from public git repositories.  See [[BiblioPixel Paths]] for more information on gitty.

---

Demo command
----

The BiblioPixel system comes with many demos.  All of these use the SimPixel
WebGL driver, which means that you can execute them on any computer, even if
you don't have any lighting hardware.

----


`bibliopixel demo`

Lists all the demos and runs a random one.

---

`bibliopixel demo list`

Lists all the demos.

---

`bibliopixel demo <demo name>`

Runs one of the BiblioPixel demos by name.

Example: `bibliopixel demo bloom`

---


Hardware commands
----

BiblioPixel's hardware commands allow you to discover and list Maniacal Lab's
AllPixel hardware interfaces, or generic serial port interfaces.

---

`bibliopixel all_pixel`

TBD

---

`bibliopixel devices`

TBD

---


Help command
----

The `bibliopixel` program comes with online help.

`bibliopixel help`

Prints general help for the `bibliopixel` program.

---

`bibliopixel help <command>`

Prints more specific help for one command.

Example: `bibliopixel help demo`

---

Command line flags for `bibliopixel`
---

Flags for all commands:

    -h, --help            show this help message and exit
    --loglevel {debug,info,warning,error,critical}
                          Set what level of events to log. Higher log
                          levels print less.
    --path PATH           A list of directories, separated by colons,
                          'which are added to the end of `sys.path`. You
                          can also use gitty-style paths which start with
                          `//git/` to dynamically load a library from a
                          public git repository. See
                          https://github.com/ManiacalLabs/BiblioPixel/wiki
                          /BiblioPixel-Paths for more information.

---

Flags for `run` and `demo` commands.

    -d DRIVER, --driver DRIVER
                          Default driver type if no driver is specified
    -l LED, --led LED     Default LED class if no LED is specified
    -t LEDTYPE, --ledtype LEDTYPE
                          Default LED type if no LED type is specified
    -a ANIMATION, --animation ANIMATION
                          Default animation type if no animation is
                          specified

---

Flags for the `run` command only.

    -j, --json            Enter JSON directly as a command line argument.

---

Flags for the `demo` command only.

    --width WIDTH         X dimension of display
    --height HEIGHT       Y dimension of display
    --depth DEPTH         Z dimension of display. Only used for Cube
                          demos.
    --simpixel SIMPIXEL   URL for SimPixel program.

---

Flags for the `all_pixel` and `devices` commands.

    --hardware-id HARDWARE_ID
                          USB Vendor ID : Product ID of device. Defaults
                          to VID:PID for AllPixel
    --baud BAUD           Serial baud rate.

