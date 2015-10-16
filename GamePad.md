# Class BaseGamePad

GamePad classes are supported by [[BaseGameAnim|Animations#basegameanim]] to allow handling interactive input into the animation. [SerialGamePad|#class-serialgamepad] and [WinGamePadEmu|#class-wingamepademu] are provided in BiblioPixel but custom drivers can be written by inheriting from BaseGamePad located in bibliopixel.gamepad

#### \_\_init\_\_

Must be overridden by inheriting class.

#### getKeys

Must be overridden by inheriting class and return a dictionary of key states, see below. Automatically called by [[BaseGameAnim.handleKeys()|Animations#basegameanim]]

```python
#example return value
{
    "A": True,
    "B": False,
    "START": False,
    "SELECT": False,
    "LEFT": True,
    "RIGHT": True,
    "UP": True,
    "DOWN": True,
}
```

Using the above dictionary return value method is intended to ensure that game animations can handle the output of any input device once it is properly wrapped in a BaseGamePad inheriting driver class.

#### close

Override if special handling needs to be done when finished with the class instance. All BaseGamePad inheriting classes support the python "with" construct and this will automatically be called when leaving the scope.

# Class WinGamePadEmu

Located at bibliopixel.win_gamepad_emu, this GamePad driver is mainly intended for testing by globally hooking into the system keyboard events, since BiblioPixel does not have a window to handle input. [Python for Windows Extensions](http://sourceforge.net/projects/pywin32/) must be installed for this to function.

#### \_\_init\_\_
(btn_map)

- **btn_map** - A dictionary mapping keyboard keys to output names. If an entry is just a single string value it will try to map to a keyboard
By default, this uses the arrow keys for D-Pad input and Enter="START", SpaceBar="SELECT", A="A", S="B", Z="X", and X="Y" as shown below:

```python
{
    "UP": win32con.VK_UP,
    "DOWN": win32con.VK_DOWN,
    "LEFT": win32con.VK_LEFT,
    "RIGHT": win32con.VK_RIGHT,
    "SELECT": win32con.VK_SPACE,
    "START": win32con.VK_RETURN,
    "A": "A",
    "B": "S",
    "X": "Z",
    "Y": "X"
}
```

Available win32con values can be viewed [here](https://github.com/wuub/SublimePTY/blob/master/console/win32_keymap.py). Character keys can be specified simply by a string of that character.
